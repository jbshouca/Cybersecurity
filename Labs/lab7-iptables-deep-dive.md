# Lab 7: iptables Deep Dive + Remote Logging

## Objective

Master iptables from the ground up: the tables/chains/targets model, building a default-deny firewall that allows only SSH, logging every denied packet, and NAT — both masquerading and source rewriting so traffic between subnets appears to originate from the gateway's own address. Finish by shipping firewall logs off-box with `rsyslog` for centralized monitoring.

This lab builds the mental model first, then drills the four checklist items:
1. Block all traffic except SSH
2. Redirect traffic between subnets while making it appear to come from the destination subnet (NAT)
3. Log any traffic the firewall denies
4. Configure remote logging with rsyslog

## Skills Practiced

- The iptables architecture: tables, chains, rule evaluation order, targets
- Default-deny firewall design (allow-list, not block-list)
- Stateful filtering with conntrack (ESTABLISHED/RELATED)
- Logging denied packets and reading the logs
- NAT: MASQUERADE vs SNAT vs DNAT, and when each applies
- IP forwarding between interfaces/subnets
- Persisting rules across reboots
- Centralized logging with rsyslog (client and server)

## Prerequisites

Primary firewall box is **CentOS (192.168.244.131 / 172.16.0.1)** — it sits between the 192.168.244.0/24 and 172.16.0.0/24 subnets, so it's the natural router/firewall. **Ubuntu (172.16.0.2)** is the internal host, **Kali (192.168.244.129)** is the external client, and CentOS also acts as the rsyslog server with Ubuntu as a client.

```bash
# On CentOS — stop firewalld (it conflicts with raw iptables) and install iptables tooling
sudo systemctl stop firewalld
sudo systemctl disable firewalld
sudo dnf install -y iptables-services rsyslog

# Confirm both interfaces exist (replace names with your actual ones)
ip -brief addr
#   ens192  192.168.244.131/24   (external / DMZ side)
#   ens224  172.16.0.1/24        (internal side)
```

> **Snapshot CentOS, Ubuntu, and Kali clean before starting.** You will set default policies to DROP; a mistake can lock you out of SSH. If that happens, revert the snapshot or use the VM console (not SSH) to run `iptables -F` and `iptables -P INPUT ACCEPT`.

---

## Part 1: The iptables Mental Model

Everything in iptables is: **a packet traverses chains; each chain is an ordered list of rules; the first matching rule's target decides the packet's fate.**

### Tables — what kind of processing

```
filter   The default table. ACCEPT/DROP/REJECT decisions. "Should this packet pass?"
nat      Address translation. Rewrites source or destination IP/port.
mangle   Specialized packet header modification (TOS, TTL, marking).
raw      Connection tracking exemptions (rarely needed).
```

### Chains — where in the packet's journey

```
filter table:
  INPUT     Packets destined FOR this machine (someone connecting to us)
  OUTPUT    Packets originating FROM this machine (us connecting out)
  FORWARD   Packets ROUTED THROUGH this machine (we're a router between them)

nat table:
  PREROUTING   Alter packets as they arrive, BEFORE routing decision (DNAT lives here)
  POSTROUTING  Alter packets as they leave, AFTER routing decision (SNAT/MASQUERADE here)
```

### The flow of a packet through a router/firewall

```
                    ┌─────────────┐
   packet in  ───►  │ PREROUTING  │  (nat: DNAT — change destination)
                    └──────┬──────┘
                           │  routing decision: for me, or through me?
              ┌────────────┴────────────┐
              ▼ (for me)                 ▼ (through me)
        ┌──────────┐              ┌──────────┐
        │  INPUT   │              │ FORWARD  │  (filter: allow/deny routed traffic)
        └────┬─────┘              └────┬─────┘
             ▼                         │
      local process                    │
             │                         │
        ┌────▼─────┐                    │
        │  OUTPUT  │                    │
        └────┬─────┘                    │
             └──────────┬───────────────┘
                        ▼
                 ┌─────────────┐
                 │ POSTROUTING │  (nat: SNAT/MASQUERADE — change source)
                 └──────┬──────┘
                        ▼
                   packet out
```

### Targets — what to do with a matching packet

```
ACCEPT      Let it through.
DROP        Discard silently (sender sees a timeout — stealthy).
REJECT      Discard with an error reply (sender gets "connection refused" — faster fail).
LOG         Write a kernel log line, then CONTINUE to the next rule (not terminal!).
MASQUERADE  (nat) Rewrite source to the outgoing interface's IP (dynamic).
SNAT        (nat) Rewrite source to a specific IP (static).
DNAT        (nat) Rewrite destination (port forwarding / redirection).
```

### Rule evaluation — order matters

```
Rules in a chain are checked TOP to BOTTOM.
The FIRST rule that matches decides the fate (except LOG, which continues).
If no rule matches, the chain's default POLICY applies.

→ Specific ACCEPT rules must come BEFORE a broad DROP.
→ A LOG rule must come BEFORE the DROP it describes (LOG continues; DROP is terminal).
```

### Core command syntax

```bash
iptables -A CHAIN ...        # Append a rule to the end of a chain
iptables -I CHAIN 1 ...      # Insert a rule at position 1 (top)
iptables -D CHAIN ...        # Delete a matching rule
iptables -P CHAIN TARGET     # set the default POLICY for a built-in chain
iptables -L -n -v            # List rules (numeric, verbose/counters)
iptables -L -n -v --line-numbers   # with rule numbers (for -D by number)
iptables -F                  # Flush (delete all rules in) a chain or all chains
iptables -t nat -L -n -v     # List the nat table

# Common match options:
#   -p tcp/udp/icmp      protocol
#   --dport N            destination port
#   --sport N            source port
#   -s CIDR              source address
#   -d CIDR              destination address
#   -i IFACE             input interface
#   -o IFACE             output interface
#   -m conntrack --ctstate ESTABLISHED,RELATED   stateful match
#   -m multiport --dports 22,80,443              multiple ports
```

---

## Part 2: Checklist Item 1 — Block All Except SSH

The correct way to build a firewall is **allow-list**: default-deny everything, then explicitly permit what you need. Build the INPUT chain rules first, THEN change the policy to DROP (so you don't lock yourself out mid-build).

```bash
# 1. Start clean
sudo iptables -F
sudo iptables -X                 # delete any custom chains

# 2. Always allow loopback — the machine must talk to itself
sudo iptables -A INPUT -i lo -j ACCEPT

# 3. Allow responses to connections WE initiated (stateful) — this is essential,
#    otherwise your own outbound SSH/DNS/updates break under a default-deny policy
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 4. Allow NEW inbound SSH (the one service we permit)
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT

# 5. (Optional) allow ICMP ping — handy in a lab, drop it for stealth in prod
sudo iptables -A INPUT -p icmp -j ACCEPT

# 6. NOW set the default policy to DROP — everything not matched above is denied
sudo iptables -P INPUT DROP

# Lock down OUTPUT/FORWARD too if this is a pure endpoint (not for the router part)
sudo iptables -P OUTPUT ACCEPT       # allow our own outbound (keep updates working)
sudo iptables -P FORWARD DROP        # we'll open FORWARD selectively in Part 4
```

### Why each rule exists

```
Loopback ACCEPT         Many services (DNS resolver, local sockets) use 127.0.0.1.
                        Dropping lo breaks the machine subtly.
ESTABLISHED,RELATED     A firewall that only allows NEW inbound SSH would block the
                        RETURN packets of your own apt update, DNS lookups, etc.
                        This rule says "if it's part of a conversation we started,
                        let the replies back in."
SSH NEW ACCEPT          The single inbound service we permit. --ctstate NEW is the
                        first packet of a new connection.
Policy DROP             The catch-all. Anything not explicitly accepted is silently
                        dropped. This is the "deny by default" posture.
```

### Verify

```bash
sudo iptables -L -n -v
# From Kali:  ssh operator@192.168.244.131   → works
# From Kali:  curl http://192.168.244.131    → times out (port 80 not allowed)
# From Kali:  nmap -p 22,80,443 192.168.244.131   → only 22 open
```

---

## Part 3: Checklist Item 3 — Log Denied Traffic

A `DROP` is silent — you can't see what you blocked. Add a `LOG` rule immediately before the drop. Because `LOG` is non-terminal (it continues to the next rule), the packet gets logged and then hits the policy DROP.

Two ways to do this. The clean, scalable way uses a **custom chain**:

```bash
# Create a custom chain that logs then drops
sudo iptables -N LOGDROP
sudo iptables -A LOGDROP -j LOG --log-prefix "IPTABLES-DENIED: " --log-level 4
sudo iptables -A LOGDROP -j DROP

# Now, instead of relying only on the policy, send unmatched traffic to LOGDROP.
# Add this as the LAST rule in INPUT (after all your ACCEPT rules):
sudo iptables -A INPUT -j LOGDROP
```

```
--log-prefix "IPTABLES-DENIED: "   tags each log line so you can grep for it
--log-level 4                       syslog level 4 = warning
-N LOGDROP                          create a new user-defined chain
The custom chain means: "log it, then drop it" is reusable — INPUT, FORWARD,
anywhere you want logged drops, you just -j LOGDROP.
```

### Where the logs land and how to read them

```bash
# On CentOS/RHEL, kernel firewall logs go to /var/log/messages by default
sudo grep "IPTABLES-DENIED" /var/log/messages

# Or via the journal
sudo journalctl -k | grep "IPTABLES-DENIED"

# Live view while you test
sudo tail -f /var/log/messages | grep "IPTABLES-DENIED"
```

### Decode a log line

```
IPTABLES-DENIED: IN=ens192 OUT= MAC=... SRC=192.168.244.129 DST=192.168.244.131
    PROTO=TCP SPT=51234 DPT=80 ...

IN=ens192    arrived on the external interface
SRC=...129   from Kali
DST=...131   to this box
DPT=80       tried to reach port 80 (which we don't allow) → logged, then dropped
```

### Test it

```bash
# From Kali, hit a blocked port:
nc -vn 192.168.244.131 80          # times out
# On CentOS:
sudo tail -n 5 /var/log/messages | grep DENIED    # you'll see the attempt logged
```

> Tip: in production, rate-limit the LOG rule so a port scan doesn't flood your disk:
> `iptables -A LOGDROP -m limit --limit 5/min -j LOG --log-prefix "IPTABLES-DENIED: "`

---

## Part 4: Checklist Item 2 — NAT Between Subnets (Source Disguise)

This is the heart of the lab. CentOS routes between 192.168.244.0/24 (external) and 172.16.0.0/24 (internal). You want external clients to reach internal hosts, but have the internal host see the traffic as coming **from CentOS's internal address (172.16.0.1)**, not from the original external client. That's **Source NAT**.

### First: enable IP forwarding

A box won't route between interfaces unless forwarding is on.

```bash
# Enable now
sudo sysctl -w net.ipv4.ip_forward=1

# Persist across reboots
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl --system

# Verify
cat /proc/sys/net/ipv4/ip_forward     # should print 1
```

### Allow the forwarded traffic through the filter table

Forwarding is routing; the FORWARD chain still filters it. With a default DROP policy on FORWARD you must explicitly permit the flows:

```bash
# Allow external → internal, and the return path
sudo iptables -A FORWARD -i ens192 -o ens224 -s 192.168.244.0/24 -d 172.16.0.0/24 -j ACCEPT
sudo iptables -A FORWARD -i ens224 -o ens192 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# Log + drop anything else being forwarded
sudo iptables -A FORWARD -j LOGDROP
```

### MASQUERADE — the dynamic source rewrite

`MASQUERADE` rewrites the source address of forwarded packets to the IP of the **outgoing interface**. As packets leave CentOS toward the internal subnet (out `ens224`, which is 172.16.0.1), their source becomes 172.16.0.1. The internal host replies to 172.16.0.1, and CentOS's conntrack translates the reply back to the real client.

```bash
# Masquerade traffic leaving on the internal interface
sudo iptables -t nat -A POSTROUTING -s 192.168.244.0/24 -o ens224 -j MASQUERADE
```

```
Result on Ubuntu (172.16.0.2):
  A connection that really came from Kali (192.168.244.129) appears to come
  from 172.16.0.1. Ubuntu's own firewall — which only trusts 172.16.0.0/24 —
  accepts it, because the source now looks local.
```

### SNAT — the static equivalent

`MASQUERADE` figures out the source IP dynamically (good when the interface IP changes, e.g. DHCP/dial-up). `SNAT` hardcodes it — slightly faster, use when the gateway IP is static:

```bash
# Equivalent to the MASQUERADE above, but static
sudo iptables -t nat -A POSTROUTING -s 192.168.244.0/24 -o ens224 -j SNAT --to-source 172.16.0.1
```

```
MASQUERADE  →  source = whatever the outgoing interface's IP currently is (dynamic)
SNAT        →  source = a specific IP you name (static, marginally faster)
Use MASQUERADE when the gateway IP can change; SNAT when it's fixed.
```

### DNAT — redirecting a destination (port forwarding)

The other half of "redirect traffic between subnets" is **destination** rewriting. Say you want external clients hitting CentOS on port 8080 to actually reach Ubuntu's web server on 172.16.0.2:80. That's DNAT, in PREROUTING:

```bash
# Redirect inbound :8080 on CentOS → Ubuntu :80
sudo iptables -t nat -A PREROUTING -i ens192 -p tcp --dport 8080 -j DNAT --to-destination 172.16.0.2:80

# Allow the forwarded flow and masquerade the source so Ubuntu replies via CentOS
sudo iptables -A FORWARD -p tcp -d 172.16.0.2 --dport 80 -j ACCEPT
sudo iptables -t nat -A POSTROUTING -d 172.16.0.2 -p tcp --dport 80 -j MASQUERADE
```

```
Now from Kali:  curl http://192.168.244.131:8080
Flow: Kali → CentOS:8080  --DNAT-->  Ubuntu:80
      Ubuntu sees source 172.16.0.1 (MASQUERADE) and replies to CentOS,
      CentOS translates back to Kali.
This is exactly "redirect traffic from one subnet to another while making it
look like it comes from the destination subnet."
```

### Verify the whole NAT path

```bash
# On Ubuntu, watch what source IP connections appear to come from:
sudo tcpdump -i ens38 -n port 80

# From Kali:
curl http://192.168.244.131:8080

# On Ubuntu's tcpdump you'll see the connection sourced from 172.16.0.1,
# NOT from Kali's 192.168.244.129 — the disguise worked.

# Inspect the NAT translation table live:
sudo conntrack -L    # (install conntrack-tools) shows the address translations
sudo iptables -t nat -L -n -v    # hit counters on each NAT rule
```

---

## Part 5: Persisting Rules

Rules live in kernel memory and vanish on reboot. Save them.

```bash
# CentOS/RHEL (iptables-services)
sudo service iptables save               # writes to /etc/sysconfig/iptables
sudo systemctl enable iptables           # reload them at boot

# Debian/Ubuntu
sudo apt install -y iptables-persistent  # prompts to save current rules
sudo netfilter-persistent save           # re-save after changes
# rules stored in /etc/iptables/rules.v4

# Manual save/restore (any distro)
sudo iptables-save > /etc/iptables.rules
sudo iptables-restore < /etc/iptables.rules
```

---

## Part 6: Checklist Item 4 — Remote Logging with rsyslog

Centralized logging means hosts ship their logs to a collector. If an attacker clears logs on a compromised box, you still have a copy on the log server. Here CentOS is the server; Ubuntu is a client.

### Server side (CentOS — receive logs)

```bash
sudo dnf install -y rsyslog     # usually present
sudo nano /etc/rsyslog.conf
```

Enable the TCP (or UDP) receiver by uncommenting/adding:

```
# --- modern rsyslog syntax (preferred) ---
module(load="imtcp")
input(type="imtcp" port="514")

# Optional: file logs from remote hosts into per-host files
template(name="RemoteHost" type="string"
    string="/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log")
*.* ?RemoteHost
```

```bash
sudo mkdir -p /var/log/remote
sudo systemctl restart rsyslog
sudo systemctl enable rsyslog

# Open port 514 in the firewall (from Part 2 you're default-deny!)
sudo iptables -A INPUT -p tcp --dport 514 -s 172.16.0.0/24 -j ACCEPT
sudo service iptables save

# Confirm it's listening
sudo ss -tlnp | grep 514
```

### Client side (Ubuntu — send logs)

```bash
sudo nano /etc/rsyslog.d/50-remote.conf
```

Add a forwarding rule pointing at CentOS's internal IP:

```
# Send ALL logs to the central server over TCP (@@ = TCP, @ = UDP)
*.* @@172.16.0.1:514

# Or forward only auth events:
# auth,authpriv.* @@172.16.0.1:514
```

```bash
sudo systemctl restart rsyslog
# Generate a test event
logger "TEST from Ubuntu to central rsyslog"
```

### Verify on the server

```bash
# On CentOS
sudo ls -R /var/log/remote/
sudo grep "TEST from Ubuntu" /var/log/remote/*/*.log
# You should see Ubuntu's test message collected on CentOS.

# Bonus: forward your iptables DENIED logs centrally too — now firewall drops
# from every host land in one place for monitoring.
```

```
@@172.16.0.1:514   TCP (double @) — reliable, preferred for security logs
@172.16.0.1:514    UDP (single @) — fire-and-forget, can lose messages under load
Port 514           the standard syslog port
```

---

## Full Rule Set Reference (CentOS firewall/router)

```bash
#!/bin/bash
# Complete CentOS firewall + NAT + logging rule set
set -e

# Flush
iptables -F; iptables -X; iptables -t nat -F

# Custom log-and-drop chain
iptables -N LOGDROP
iptables -A LOGDROP -m limit --limit 5/min -j LOG --log-prefix "IPTABLES-DENIED: " --log-level 4
iptables -A LOGDROP -j DROP

# INPUT: default deny, allow lo + established + SSH + syslog-from-internal
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
iptables -A INPUT -p icmp -j ACCEPT
iptables -A INPUT -p tcp --dport 514 -s 172.16.0.0/24 -j ACCEPT
iptables -A INPUT -j LOGDROP
iptables -P INPUT DROP

# FORWARD: route external↔internal, log the rest
iptables -A FORWARD -i ens192 -o ens224 -s 192.168.244.0/24 -d 172.16.0.0/24 -j ACCEPT
iptables -A FORWARD -i ens224 -o ens192 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -j LOGDROP
iptables -P FORWARD DROP

# OUTPUT: allow our own traffic out
iptables -P OUTPUT ACCEPT

# NAT: source-disguise internal-bound traffic + DNAT 8080→Ubuntu:80
iptables -t nat -A PREROUTING -i ens192 -p tcp --dport 8080 -j DNAT --to-destination 172.16.0.2:80
iptables -t nat -A POSTROUTING -s 192.168.244.0/24 -o ens224 -j MASQUERADE

# Save
service iptables save
```

---

## Prove You Understand It

1. Name the three filter-table chains and exactly which packets each one sees.
2. Why must `-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT` come near the top of a default-deny INPUT chain? What breaks without it?
3. Why does the `LOG` target go *before* the `DROP`, and why doesn't it stop the packet?
4. What's the difference between `MASQUERADE` and `SNAT`, and when do you pick each?
5. In the NAT disguise scenario, after MASQUERADE, what source IP does the internal host see — and why does that let it accept traffic its firewall would otherwise reject?
6. Which chain and table does `DNAT` live in, and why does it have to run *before* the routing decision?
7. You applied `iptables -P INPUT DROP` over SSH and got kicked out. What happened and how do you recover?
8. What's the difference between `@@host:514` and `@host:514` in an rsyslog forwarding rule?
9. Why is centralized logging a security control, not just an ops convenience?
10. Write, from memory, the minimal rule set to allow only SSH inbound while logging everything you drop.

## What You Keep

Save the full rule set script to your repo under `Networking/` as `firewall-nat-logging.sh`, plus a note explaining the packet-flow diagram and the MASQUERADE/SNAT/DNAT distinction. This is the reference you'll reach for every time you build a lab router or need to reason about a target's firewall.
