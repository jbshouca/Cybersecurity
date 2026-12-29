# Lab 5: Bash Scripting for Operators

## Objective

Build practical bash scripts that automate the sysadmin and recon tasks you actually do: log triage, package management, filesystem hunting, service control, and environment setup. Culminates in a single "operator startup" script that configures interfaces, updates the system, opens terminals, and launches Firefox — plus a recon-automation script you can reuse on engagements.

This lab is run entirely on **Ubuntu (172.16.0.2 / 192.168.244.130)** unless noted. No attack chain — this is a skills-building lab. Every section ends with a script you keep.

## Skills Practiced

- Bash fundamentals: variables, quoting, conditionals, loops, functions, exit codes
- Parsing command output (`awk`, `cut`, `grep`, `sort`, `uniq`)
- Reading Linux logs programmatically (`journalctl`, `dmesg`, `wtmp`, `btmp`, `auth.log`)
- Package management across distros (`apt`, `dnf`, `dpkg`, `rpm`, `pip`, `.whl`)
- Filesystem operations (`find`, `locate`, `dd`, `grep`, `cp`)
- Mounting (`/etc/fstab`, ISO via for-loop, `fsck`), `chroot`, python venv
- Service and process control (`systemctl`, `cron`, `kill`)
- Permissions scripting (`chmod`/`chown`, octal + symbolic)
- The `man`/`which`/`apropos` toolchain
- Writing idempotent, re-runnable setup scripts

## Prerequisites

```bash
# On Ubuntu — install the tools this lab uses
sudo apt update
sudo apt install -y net-tools htop tree xterm firefox-esr p7zip-full xz-utils
```

Make a working directory for your scripts (keep scripts OUT of any folder you download untrusted data into):

```bash
mkdir -p ~/operator-scripts
cd ~/operator-scripts
```

---

## Part 1: Bash Fundamentals Refresher

Before scripting the real tasks, lock in the pieces people get wrong.

### The shebang and strict mode

Every script starts with a shebang and should use "strict mode" so bugs fail loudly instead of silently continuing:

```bash
#!/bin/bash
set -euo pipefail
# -e  = exit immediately if any command fails (non-zero exit)
# -u  = error on use of an unset variable (catches typos)
# -o pipefail = a pipeline fails if ANY command in it fails, not just the last
```

```
Without set -e:  a failed command is ignored, script keeps going → silent corruption
Without set -u:  $TYPOVAR expands to empty string → rm -rf "$DIR/" becomes rm -rf /
With both:        the script stops at the first real problem
```

### Variables and quoting — the #1 source of bugs

```bash
NAME="file with spaces.txt"

rm $NAME        # WRONG → runs: rm file with spaces.txt  (three arguments!)
rm "$NAME"      # RIGHT → runs: rm "file with spaces.txt" (one argument)
```

```
ALWAYS quote variable expansions: "$VAR" not $VAR
Use "${VAR}" when you need to disambiguate: "${VAR}_suffix"
Command substitution: RESULT="$(command)"  — prefer $() over backticks (nests cleanly)
```

### Conditionals and exit codes

Every command returns an exit code: `0` = success, non-zero = failure. Bash tests read that.

```bash
if ping -c 1 -W 2 172.16.0.1 &>/dev/null; then
    echo "Gateway is up"
else
    echo "Gateway is DOWN"
fi

# [[ ]] is the modern test — use it over [ ]
if [[ -f /etc/passwd ]]; then echo "file exists"; fi
if [[ -d /opt ]]; then echo "directory exists"; fi
if [[ "$USER" == "root" ]]; then echo "running as root"; fi
if [[ -z "$VAR" ]]; then echo "VAR is empty"; fi
if [[ -n "$VAR" ]]; then echo "VAR is set"; fi

# Check the exit code of the last command explicitly
some_command
if [[ $? -eq 0 ]]; then echo "worked"; fi
```

### Loops

```bash
# for loop over a list
for ip in 1 2 3 4 5; do
    echo "172.16.0.$ip"
done

# for loop over command output
for user in $(cut -d: -f1 /etc/passwd); do
    echo "User: $user"
done

# while loop reading a file line by line (the correct way)
while IFS= read -r line; do
    echo "Line: $line"
done < /etc/hostname

# C-style for loop
for ((i=1; i<=10; i++)); do
    echo "Count: $i"
done
```

### Functions

```bash
log() {
    # $1 is the first argument passed to the function
    echo "[$(date +%H:%M:%S)] $1"
}

check_service() {
    local svc="$1"   # 'local' keeps the variable inside the function
    if systemctl is-active --quiet "$svc"; then
        log "$svc is running"
        return 0
    else
        log "$svc is NOT running"
        return 1
    fi
}

log "Starting checks"
check_service ssh
```

---

## Part 2: Scripting Log Triage

The checklist wants you to know what each log is for. Here's the reference, then a script that reads them all.

### Linux log reference

```
journalctl         The systemd journal — unified binary log for all systemd services.
                   Query it, don't cat it.
dmesg              Kernel ring buffer — boot messages, hardware detection, driver errors,
                   OOM killer, USB events. "Why didn't my NIC come up?" lives here.
/var/log/syslog    General system messages (Debian/Ubuntu). Catch-all for daemons.
/var/log/messages  Same role on RHEL/CentOS.
/var/log/wtmp      Binary log of ALL login/logout history + boots. Read with 'last'.
/var/log/btmp      Binary log of FAILED login attempts. Read with 'lastb' (needs root).
/var/log/auth.log  Authentication events: sudo, ssh logins, su (Debian/Ubuntu).
                   On RHEL/CentOS this is /var/log/secure.
```

### Viewing journalctl errors

```bash
journalctl -p err -b           # priority 'err' and worse, this boot
journalctl -p err..emerg       # range of priorities
journalctl -u ssh              # logs for one unit (service)
journalctl -u ssh --since "1 hour ago"
journalctl -f                  # follow (live tail), like tail -f
journalctl -k                  # kernel messages (same as dmesg but from the journal)
journalctl --since today
```

### Reading login history

```bash
last           # successful logins/reboots (reads /var/log/wtmp)
last -f /var/log/wtmp
lastb          # failed logins (reads /var/log/btmp) — needs sudo
who            # currently logged-in users (reads /var/run/utmp)
w              # who + what they're doing
```

### Script: `log-triage.sh`

```bash
cat > ~/operator-scripts/log-triage.sh << 'EOF'
#!/bin/bash
set -uo pipefail
# Log triage — quick health snapshot of a Linux host
# Usage: sudo ./log-triage.sh

RED='\033[0;31m'; GRN='\033[0;32m'; YEL='\033[1;33m'; NC='\033[0m'

section() { echo -e "\n${YEL}=== $1 ===${NC}"; }

section "Kernel errors (dmesg)"
dmesg --level=err,crit,alert,emerg 2>/dev/null | tail -n 10 || echo "none / need root"

section "Systemd journal errors (this boot)"
journalctl -p err -b --no-pager 2>/dev/null | tail -n 10 || echo "none"

section "Failed services"
systemctl --failed --no-pager

section "Recent successful logins"
last -n 5

section "Recent FAILED logins"
lastb -n 5 2>/dev/null || echo "need root for btmp"

section "Recent auth events"
if [[ -f /var/log/auth.log ]]; then
    tail -n 10 /var/log/auth.log
elif [[ -f /var/log/secure ]]; then
    tail -n 10 /var/log/secure
else
    journalctl -u ssh --no-pager | tail -n 10
fi

section "Currently logged in"
who

echo -e "\n${GRN}Triage complete.${NC}"
EOF
chmod +x ~/operator-scripts/log-triage.sh
sudo ~/operator-scripts/log-triage.sh
```

---

## Part 3: Scripting Package Management

### Cross-distro reference

```
                     Debian/Ubuntu          RHEL/CentOS
Update index         apt update             dnf check-update
Upgrade all          apt upgrade -y         dnf upgrade -y
Install              apt install -y PKG      dnf install -y PKG
Download only        apt install --download-only PKG   dnf download PKG
Remove               apt remove PKG          dnf remove PKG
Search               apt search PKG          dnf search PKG
Low-level install    dpkg -i file.deb        rpm -ivh file.rpm
List installed       dpkg -l                 rpm -qa
What package owns X   dpkg -S /path           rpm -qf /path
Repo config files    /etc/apt/sources.list   /etc/yum.repos.d/*.repo
                     /etc/apt/sources.list.d/*
```

### The answers to the checklist sub-questions

```bash
# Download but NOT install
sudo apt install --download-only nmap        # lands in /var/cache/apt/archives/
sudo dnf download nmap                         # lands in current directory (needs dnf-plugins-core)

# dpkg — Debian's low-level package tool (apt is the high-level front end)
dpkg -i package.deb          # install a .deb
dpkg -l                       # list installed packages
dpkg -L nmap                  # list files a package installed
dpkg -S /usr/bin/nmap         # which package owns this file

# Install an rpm
sudo rpm -ivh package.rpm     # -i install, -v verbose, -h progress hashes
sudo dnf install ./package.rpm  # better — resolves dependencies

# Install a .deb
sudo dpkg -i package.deb
sudo apt install -f           # fix missing dependencies afterward

# Install a pip package
pip install requests
python3 -m pip install requests    # safer — uses the right python

# What is a .whl file?
# A "wheel" — a pre-built, zip-format Python package. No compilation needed on
# install (unlike a source .tar.gz sdist). pip install package.whl
```

### Script: `sysupdate.sh` (detects the distro)

```bash
cat > ~/operator-scripts/sysupdate.sh << 'EOF'
#!/bin/bash
set -euo pipefail
# Detect package manager and update the system

if command -v apt &>/dev/null; then
    echo "[*] Debian/Ubuntu detected"
    sudo apt update && sudo apt upgrade -y
elif command -v dnf &>/dev/null; then
    echo "[*] RHEL/CentOS (dnf) detected"
    sudo dnf upgrade -y
elif command -v yum &>/dev/null; then
    echo "[*] RHEL/CentOS (yum) detected"
    sudo yum update -y
else
    echo "[!] No known package manager found" >&2
    exit 1
fi
echo "[+] System updated"
EOF
chmod +x ~/operator-scripts/sysupdate.sh
```

---

## Part 4: Filesystem Hunting

### The tools

```bash
# find — the workhorse. Searches live, by any attribute.
find / -name "*.conf" 2>/dev/null                    # by name
find /home -type f -mtime -1                           # files modified in last 24h
find / -perm -4000 -type f 2>/dev/null                # SUID binaries (privesc hunting)
find / -user fileadmin 2>/dev/null                    # owned by a user
find /var -size +100M                                  # larger than 100MB
find / -name "*.txt" -exec grep -l "password" {} \;   # find + act on results

# locate — instant, but reads a cached database (run 'sudo updatedb' first)
sudo updatedb
locate nmap

# grep — search inside files
grep -r "password" /etc/ 2>/dev/null       # recursive
grep -i "error" /var/log/syslog            # case-insensitive
grep -n "root" /etc/passwd                 # show line numbers
grep -v "nologin" /etc/passwd              # invert — lines WITHOUT the pattern
grep -E "root|admin" /etc/passwd           # extended regex (OR)

# dd — low-level copy, block by block. Disk imaging, wiping, bootable media.
dd if=/dev/zero of=testfile bs=1M count=10    # create a 10MB file of zeros
dd if=/dev/sda of=disk.img bs=4M status=progress   # image a whole disk (forensics)
# WARNING: dd with the wrong 'of=' destroys data instantly. "disk destroyer."
```

### Script: `cred-hunt.sh` (reusable on engagements)

```bash
cat > ~/operator-scripts/cred-hunt.sh << 'EOF'
#!/bin/bash
set -uo pipefail
# Hunt for credentials and interesting files on a compromised host
# Usage: ./cred-hunt.sh

echo "=== SUID binaries ==="
find / -perm -4000 -type f 2>/dev/null

echo -e "\n=== Config files mentioning 'pass' ==="
grep -rliE "password|passwd" /etc/ 2>/dev/null | head -n 20

echo -e "\n=== SSH keys ==="
find / -name "id_rsa" -o -name "id_ed25519" -o -name "authorized_keys" 2>/dev/null

echo -e "\n=== History files ==="
find /home /root -name ".*_history" 2>/dev/null

echo -e "\n=== World-writable files ==="
find / -type f -perm -0002 2>/dev/null | grep -vE "^/proc|^/sys" | head -n 20

echo -e "\n=== Recently modified files (last 2 days) in home dirs ==="
find /home -type f -mtime -2 2>/dev/null
EOF
chmod +x ~/operator-scripts/cred-hunt.sh
```

---

## Part 5: Mounting, chroot, venv

### /etc/fstab — what it is

`/etc/fstab` is the filesystem table: it tells the system what to mount, where, and how, at boot. Each line: `<device> <mountpoint> <type> <options> <dump> <pass>`.

```bash
# View it
cat /etc/fstab

# Example line for a network share (NFS):
# 172.16.0.1:/share  /mnt/share  nfs  defaults,_netdev  0  0
#
# _netdev = wait for the network before trying to mount (critical for remote mounts)

# Test an fstab entry without rebooting
sudo mount -a          # mounts everything in fstab that isn't already mounted
```

### Mount a remote Windows share from Linux

```bash
sudo apt install -y cifs-utils
sudo mkdir -p /mnt/winshare
sudo mount -t cifs //192.168.244.140/ShareName /mnt/winshare \
     -o username=smbtest,password='YourPass',vers=3.0

# To make it persistent, add to /etc/fstab:
# //192.168.244.140/ShareName /mnt/winshare cifs username=smbtest,password=xxx,vers=3.0,_netdev 0 0
```

### Mount an ISO with a for-loop one-liner

The checklist asks for this specific pattern — find an ISO, then mount it:

```bash
# Create a test ISO first
genisoimage -o /tmp/test.iso /etc/hostname 2>/dev/null || \
  mkisofs -o /tmp/test.iso /etc/hostname 2>/dev/null

sudo mkdir -p /mnt/iso

# The for-loop one-liner: find the ISO, mount it
for iso in $(find /tmp -name "*.iso" 2>/dev/null); do
    echo "Mounting $iso"
    sudo mount -o loop "$iso" /mnt/iso
done

ls /mnt/iso
sudo umount /mnt/iso
```

```
-o loop = treat the file as a block device (loopback). Required to mount a file
          (an ISO is just a file) as if it were a physical disc.
```

### chroot — what and when

`chroot` changes the apparent root directory for a process. Everything that process sees as `/` is actually a subdirectory. Use it for: **repairing a broken system from a live USB** (chroot into the installed system to run its own tools), building clean package environments, and basic isolation.

```bash
# Repair scenario: boot a live environment, mount the broken install, chroot in
sudo mount /dev/sda1 /mnt
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo chroot /mnt /bin/bash
# Now you're "inside" the installed system — run grub-install, passwd, etc.
# as if you had booted it normally
exit
```

### Python virtual environment

A venv isolates a project's Python packages so they don't collide with system packages or other projects. Use it for **every** Python project — it's why your pip installs don't break the OS.

```bash
python3 -m venv ~/myproject/venv      # create
source ~/myproject/venv/bin/activate   # activate (prompt shows (venv))
pip install requests                    # installs INTO the venv only
deactivate                              # leave the venv
```

### parted / gparted and fsck

```bash
# parted — CLI partition editor. Use for scripting partition changes or on headless systems.
sudo parted /dev/sdb print              # show the partition table
sudo parted /dev/sdb mklabel gpt        # create a GPT label
sudo parted /dev/sdb mkpart primary ext4 0% 100%
# gparted is the same thing with a GUI — use it when you want to SEE the layout
# and resize partitions visually with less chance of a typo.

# fsck — filesystem check and repair. Checks for corruption, fixes inconsistencies.
# NEVER run on a mounted filesystem. Boot to recovery or unmount first.
sudo umount /dev/sdb1
sudo fsck -y /dev/sdb1          # -y = auto-answer yes to repairs
# Purpose: recover from unclean shutdowns, bad blocks, corrupted metadata.
```

---

## Part 6: Services, Cron, Processes, Permissions

### systemctl / systemd

**systemd** is the init system and service manager — PID 1, the first process the kernel starts, which brings up everything else. Unit files define services.

```bash
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable ssh          # start at boot
sudo systemctl disable ssh
sudo systemctl status ssh
systemctl is-active ssh
systemctl list-units --type=service

# Where the config lives:
# /etc/systemd/system/      → admin-created and overrides (highest priority)
# /lib/systemd/system/      → packages install their unit files here
# /usr/lib/systemd/system/  → same role on some distros
systemctl cat ssh            # show the active unit file and its path
```

### Crontab — boot and interval

```bash
crontab -e        # edit your user's crontab
crontab -l        # list it

# Format: minute hour day-of-month month day-of-week  command
# *  *  *  *  *   = every minute

# Run at boot:
@reboot /home/user/operator-scripts/net-setup.sh

# Run every 15 minutes:
*/15 * * * * /home/user/operator-scripts/log-triage.sh >> /var/log/triage.log 2>&1

# Run daily at 2:30 AM:
30 2 * * * /home/user/backup.sh
```

### Killing processes

```bash
ps aux | grep firefox          # find the PID
kill 1234                       # polite — sends SIGTERM (15), lets it clean up
kill -9 1234                    # force — SIGKILL (9), cannot be caught or ignored
killall firefox                 # kill by name
pkill -f "python3 app.py"       # kill by matching the full command line
```

### chmod / chown — descriptors explained

```
Permission string:  d rwx r-x r-x
                     │  │   │   │
                     │  │   │   └── others: read + execute
                     │  │   └────── group:  read + execute
                     │  └────────── owner:  read + write + execute
                     └───────────── type: d=directory, -=file, l=symlink

Octal: each group is a 3-bit number  r=4  w=2  x=1
  7 = rwx (4+2+1)    5 = r-x (4+0+1)    6 = rw- (4+2+0)    0 = ---

777 = rwxrwxrwx  → everyone can do everything (dangerous)
755 = rwxr-xr-x  → owner full, others read+execute (typical for binaries/dirs)
644 = rw-r--r--  → owner read/write, others read (typical for files)
600 = rw-------  → owner only (private keys, flags)
```

```bash
# chmod — change permissions
chmod 755 script.sh            # octal
chmod u+x script.sh            # symbolic: add execute for user
chmod -R 755 /var/www/html     # recursive (-R applies to all contents)
chmod go-w file.txt            # remove write from group and others

# chown — change owner
sudo chown fileadmin file.txt            # owner only
sudo chown fileadmin:fileadmin file.txt  # owner and group
sudo chown -R www-data:www-data /var/www # recursive
```

### FHS — where things live

```
/bin, /usr/bin      Essential and user command binaries (ls, cat, grep)
/sbin, /usr/sbin    System administration binaries (iptables, fdisk) — usually root
/opt                Optional / third-party software installed outside the package manager
/usr/local/bin      Binaries you compiled/installed manually (not from a package)
/etc                System-wide configuration files
/var                Variable data — logs (/var/log), caches, spools, web roots
/home               User home directories
/root               root's home directory
/tmp                Temporary files, world-writable, cleared on reboot
/proc, /sys         Virtual filesystems — kernel and process info (not real files on disk)
```

### man pages, which, apropos

```bash
man ls              # the manual for ls
man 5 crontab       # section 5 (file formats) — crontab the FILE, not the command
man 1 crontab       # section 1 (commands) — the crontab command

# Man page sections:
#  1 = user commands        5 = file formats/config
#  2 = system calls         6 = games
#  3 = library functions    7 = misc/conventions
#  4 = special files/devices 8 = system administration commands

which ls            # where does the 'ls' binary live? → /usr/bin/ls
type ls             # richer — shows aliases, builtins, functions too
apropos network     # search man page descriptions for a keyword — "find related tools"
man -k network      # same as apropos
whereis nmap        # binary + source + man page locations
```

### System resources

```bash
top        # live process/resource view (built in everywhere)
htop       # nicer top — colors, scrolling, tree view, click to kill (install separately)
ps aux     # snapshot of all processes (not live)
ps -ef     # same, different format
ps aux --sort=-%mem | head    # top memory consumers
ps aux --sort=-%cpu | head    # top CPU consumers
free -h    # memory usage
df -h      # disk usage by filesystem
du -sh *   # disk usage of items in current directory
```

---

## Part 7: Compression and Encryption

```bash
# tar — archive (bundle) files. Does NOT compress by itself.
tar -cvf archive.tar /path/to/dir     # create
tar -xvf archive.tar                   # extract
tar -tvf archive.tar                   # list contents
# c=create x=extract t=list v=verbose f=file

# tar + gzip (most common)
tar -czvf archive.tar.gz /path         # z = gzip
tar -xzvf archive.tar.gz

# tar + bzip2 (better compression, slower)
tar -cjvf archive.tar.bz2 /path        # j = bzip2
tar -xjvf archive.tar.bz2

# tar + xz (best compression, slowest)
tar -cJvf archive.tar.xz /path         # J = xz
tar -xJvf archive.tar.xz

# Standalone compressors (operate on single files, replace the original)
gzip file.txt         # → file.txt.gz
gunzip file.txt.gz    # → file.txt
bzip2 file.txt        # → file.txt.bz2
bunzip2 file.txt.bz2
xz file.txt           # → file.txt.xz
unxz file.txt.xz

# zip / unzip (cross-platform, Windows-friendly)
zip -r archive.zip /path/to/dir
unzip archive.zip
unzip -l archive.zip          # list without extracting

# 7zip (highest ratios, handles many formats)
7z a archive.7z /path         # a = add
7z x archive.7z               # x = extract with full paths
7z l archive.7z               # list
7z a -p archive.7z /path      # -p = encrypt with a password (AES-256)
```

---

## Part 8: The Capstone — Operator Startup Script

This is the exact checklist item: a script that sets up your interfaces, updates your system, opens your terminals, and opens Firefox. Built idempotent so you can run it every time you boot the box.

```bash
cat > ~/operator-scripts/operator-startup.sh << 'EOF'
#!/bin/bash
set -uo pipefail
# Operator startup — configure environment for a work session
# Run after logging into the GUI. Does NOT use set -e so one failure
# doesn't abort the whole startup.

LOG() { echo -e "\033[1;32m[*]\033[0m $1"; }
ERR() { echo -e "\033[0;31m[!]\033[0m $1" >&2; }

# --- 1. Interface setup ---
# Add the internal NIC's IP if it isn't already configured.
# Replace ens38 with your actual second interface name (check: ip link).
INTERNAL_IF="ens38"
INTERNAL_IP="172.16.0.2/24"

if ip link show "$INTERNAL_IF" &>/dev/null; then
    if ! ip addr show "$INTERNAL_IF" | grep -q "${INTERNAL_IP%/*}"; then
        LOG "Configuring $INTERNAL_IF with $INTERNAL_IP"
        sudo ip addr add "$INTERNAL_IP" dev "$INTERNAL_IF"
        sudo ip link set "$INTERNAL_IF" up
    else
        LOG "$INTERNAL_IF already configured"
    fi
else
    ERR "$INTERNAL_IF not found — skipping interface setup"
fi

# Add a static route to a network reachable through the jump box (optional)
# sudo ip route add 10.10.0.0/24 via 172.16.0.1 2>/dev/null || true

# --- 2. System update ---
LOG "Updating package index"
sudo apt update -y >/dev/null 2>&1 && LOG "Index updated" || ERR "apt update failed"
# Uncomment to also upgrade (slower):
# sudo apt upgrade -y

# --- 3. Open terminals ---
# Launch a few terminals for the session. xterm is universal; swap for your
# preferred terminal (gnome-terminal, xfce4-terminal, konsole).
if command -v xterm &>/dev/null; then
    LOG "Opening terminals"
    xterm -geometry 100x30+0+0 &
    xterm -geometry 100x30+700+0 &
elif command -v gnome-terminal &>/dev/null; then
    gnome-terminal &
    gnome-terminal &
else
    ERR "No terminal emulator found"
fi

# --- 4. Open Firefox ---
if command -v firefox &>/dev/null; then
    LOG "Launching Firefox"
    firefox &>/dev/null &
elif command -v firefox-esr &>/dev/null; then
    firefox-esr &>/dev/null &
else
    ERR "Firefox not found"
fi

LOG "Startup complete. Session ready."
EOF
chmod +x ~/operator-scripts/operator-startup.sh
```

Run it from a GUI session:

```bash
~/operator-scripts/operator-startup.sh
```

To auto-run at login, add it to your desktop environment's autostart, or for a headless/interface-only version use `@reboot` in cron (Part 6).

---

## Part 9: Bonus — Recon Automation Script

A reusable script that takes a target and runs your standard enumeration. This is the kind of tooling you build once and use on every box.

```bash
cat > ~/operator-scripts/quick-recon.sh << 'EOF'
#!/bin/bash
set -uo pipefail
# Quick recon automation
# Usage: ./quick-recon.sh <target-ip>

if [[ $# -ne 1 ]]; then
    echo "Usage: $0 <target-ip>" >&2
    exit 1
fi

TARGET="$1"
OUTDIR="recon-${TARGET}"
mkdir -p "$OUTDIR"

echo "[*] Recon of $TARGET → $OUTDIR/"

echo "[*] Ping check..."
if ping -c 1 -W 2 "$TARGET" &>/dev/null; then
    echo "    host is up"
else
    echo "    host did not respond to ping (may still be up)"
fi

echo "[*] Fast port scan (top 1000)..."
nmap -sV -oN "$OUTDIR/nmap-quick.txt" "$TARGET" >/dev/null
grep -E "^[0-9]+/tcp" "$OUTDIR/nmap-quick.txt"

echo "[*] Parsing open ports..."
OPEN_PORTS=$(grep -E "^[0-9]+/tcp.*open" "$OUTDIR/nmap-quick.txt" | cut -d/ -f1 | tr '\n' ',' | sed 's/,$//')
echo "    open: ${OPEN_PORTS:-none}"

# If a web port is open, grab the title and headers
for webport in 80 443 8080 8000; do
    if echo "$OPEN_PORTS" | grep -qw "$webport"; then
        echo "[*] Web service on $webport — grabbing headers..."
        curl -sI "http://${TARGET}:${webport}" | head -n 10 | tee "$OUTDIR/http-${webport}.txt"
    fi
done

echo "[+] Recon complete. Results in $OUTDIR/"
EOF
chmod +x ~/operator-scripts/quick-recon.sh
```

---

## Prove You Understand It

Answer these from memory — if you can't, re-run the relevant part.

1. What does `set -euo pipefail` protect you from, line by line?
2. Why does `rm $VAR` break on a filename with spaces but `rm "$VAR"` doesn't?
3. Which log holds **failed** SSH logins, and what command reads it?
4. What's the difference between `apt install --download-only` and `apt install`?
5. What does `-o loop` do when mounting an ISO, and why is it required?
6. You boot a live USB to fix a broken GRUB install. Why do you `chroot` into the mounted system first?
7. Translate `drwxr-x---` to octal. Translate `640` to the `rwx` string.
8. Where does systemd look for unit files, in priority order?
9. Write a cron line that runs `/opt/backup.sh` every day at 3:15 AM.
10. What's the difference between `kill`, `kill -9`, and `pkill -f`?

## What You Keep

```
~/operator-scripts/
├── log-triage.sh          # host health snapshot
├── sysupdate.sh           # cross-distro updater
├── cred-hunt.sh           # engagement credential hunt
├── operator-startup.sh    # the capstone startup script
└── quick-recon.sh         # reusable target recon
```

Commit these to your repo under `Utility/` or a new `Scripts/` folder. They're the start of your personal operator toolkit.
