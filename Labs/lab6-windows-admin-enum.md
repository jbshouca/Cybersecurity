# Lab 6: Windows Administration & Enumeration

## Objective

Build fluency in Windows administration and enumeration from the command line, PowerShell, and the GUI. Cover file operations, permissions (`icacls`), user/group/share management, process inspection and termination, event logs, scheduled tasks, network configuration and troubleshooting, and system information gathering. These are the skills you use both to administer a Windows host and to enumerate one after gaining access.

Run on **Windows 11** and **Windows Server 2022**. Server 2022 is better for the share/group/user and Active-Directory-adjacent exercises; Windows 11 works for everything else.

## Skills Practiced

- Windows CLI (cmd) and PowerShell for the same tasks
- File operations: find, read, create, permissions (`icacls`)
- User, group, and share management (create and enumerate)
- Process inspection (CLI + PowerShell) and locating the executable on disk
- Mapping network drives
- Windows Event Logs — categories and how to read them
- Scheduled tasks (recurring)
- Network troubleshooting: `nbtstat`, `ipconfig`, `getmac`, `tracert`
- GUI file operations in Explorer
- `tasklist` / `taskkill`
- `systeminfo`
- Interface configuration (GUI + PowerShell) and routing
- IPv6 configuration
- Disabling the firewall (GUI + PowerShell)

## Prerequisites

- Windows 11 VM and Windows Server 2022 VM powered on
- Administrator access (open cmd/PowerShell as Administrator — right-click → Run as administrator)
- For the share-mounting exercises, a second machine on the network (your Kali or Ubuntu VM)

```
Open an elevated prompt:
  Windows key → type "cmd" or "powershell" → Ctrl+Shift+Enter (runs as admin)
Verify elevation:
  cmd:        net session   (errors if not elevated)
  powershell: ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

---

## Part 1: File Operations (CLI)

### Find a file

```cmd
:: CMD
dir /s /b C:\ | findstr /i "flag.txt"       :: /s recurse, /b bare format
where /r C:\Users notepad.exe                :: search a tree for a filename
dir /s /b "C:\*.config"                      :: wildcard recursive search
```

```powershell
# PowerShell
Get-ChildItem -Path C:\ -Recurse -Filter "flag.txt" -ErrorAction SilentlyContinue
Get-ChildItem -Path C:\Users -Recurse -Include *.txt -ErrorAction SilentlyContinue
# Find files modified in the last day
Get-ChildItem -Path C:\Users -Recurse -ErrorAction SilentlyContinue |
    Where-Object { $_.LastWriteTime -gt (Get-Date).AddDays(-1) }
```

### Read a file

```cmd
:: CMD
type C:\Users\Public\notes.txt
more C:\Windows\System32\drivers\etc\hosts     :: paged
```

```powershell
# PowerShell
Get-Content C:\Users\Public\notes.txt
Get-Content C:\Windows\System32\drivers\etc\hosts -TotalCount 10    # first 10 lines
cat C:\Users\Public\notes.txt                   # 'cat' is an alias for Get-Content
Select-String -Path C:\Users\*.txt -Pattern "password"   # grep equivalent
```

### Create a file

```cmd
:: CMD
echo Hello World > C:\Users\Public\test.txt         :: create/overwrite
echo Second line >> C:\Users\Public\test.txt        :: append
type nul > C:\Users\Public\empty.txt                :: empty file
fsutil file createnew C:\Users\Public\big.txt 1024  :: file of a specific size (bytes)
```

```powershell
# PowerShell
New-Item -Path C:\Users\Public\test.txt -ItemType File
Set-Content -Path C:\Users\Public\test.txt -Value "Hello World"    # create/overwrite
Add-Content -Path C:\Users\Public\test.txt -Value "Second line"    # append
"Hello" | Out-File C:\Users\Public\test2.txt
```

---

## Part 2: File Permissions with icacls

`icacls` displays and modifies Windows file/folder ACLs (Access Control Lists). This is the Windows equivalent of `chmod`/`chown`, but richer — permissions are per-principal (user/group), not just owner/group/other.

```cmd
:: View permissions on a file or folder
icacls C:\Users\Public\test.txt

:: Output decoded:
::   (F) Full control      (M) Modify        (RX) Read & execute
::   (R) Read              (W) Write         (D) Delete
::   (OI) Object Inherit   (CI) Container Inherit   (I) Inherited

:: Grant a user Read & Execute
icacls C:\Users\Public\test.txt /grant blake:(RX)

:: Grant Full control
icacls C:\data /grant blake:(F)

:: Grant with inheritance (folder + everything created under it)
icacls C:\data /grant blake:(OI)(CI)(F)

:: Remove a user's permissions
icacls C:\Users\Public\test.txt /remove blake

:: Deny a user (deny overrides allow)
icacls C:\Users\Public\test.txt /deny guest:(W)

:: Take ownership (as admin)
icacls C:\data /setowner blake

:: Reset to inherited permissions
icacls C:\data /reset

:: Recursive — apply to all contents
icacls C:\data /grant blake:(F) /T        :: /T = recurse through subfolders/files
```

```
Compared to Linux:
  icacls ... /grant user:(F)   ≈  chmod/chown giving a user full access
  icacls ... /T                 ≈  chmod -R  (recursive)
  Windows ACLs can list many users each with distinct rights;
  Linux's basic model is only owner/group/other.
```

---

## Part 3: Users, Groups, and Shares

### List and create users

```cmd
:: CMD — the classic 'net' commands
net user                                 :: list all local users
net user blake                           :: details on one user
net user labuser P@ssw0rd123 /add        :: create a user
net user labuser /delete                 :: delete
net localgroup administrators labuser /add   :: add to a group
```

```powershell
# PowerShell (modern)
Get-LocalUser                                              # list users
Get-LocalUser -Name blake | Format-List *                 # details
New-LocalUser -Name "labuser" -Password (ConvertTo-SecureString "P@ssw0rd123" -AsPlainText -Force)
Remove-LocalUser -Name "labuser"
```

### List and create groups

```cmd
:: CMD
net localgroup                           :: list all local groups
net localgroup administrators            :: members of a group
net localgroup labgroup /add             :: create a group
net localgroup labgroup blake /add       :: add member
net localgroup labgroup /delete          :: delete
```

```powershell
# PowerShell
Get-LocalGroup                                    # list groups
Get-LocalGroupMember -Group "Administrators"      # members
New-LocalGroup -Name "labgroup"
Add-LocalGroupMember -Group "labgroup" -Member "blake"
```

### List and create shares

```cmd
:: CMD
net share                                :: list all shares on this machine
net share DataShare=C:\data              :: create a share
net share DataShare=C:\data /grant:blake,FULL   :: create with permissions
net share DataShare /delete              :: remove
```

```powershell
# PowerShell
Get-SmbShare                                      # list shares
New-SmbShare -Name "DataShare" -Path "C:\data" -FullAccess "blake"
Get-SmbShareAccess -Name "DataShare"              # who can access it
Remove-SmbShare -Name "DataShare" -Force
```

### Enumerate shares on a REMOTE machine (recon)

```cmd
:: From a Windows box
net view \\192.168.244.140                :: list shares on a remote host
net use Z: \\192.168.244.140\DataShare    :: map and access
```

```bash
# From Kali/Linux
smbclient -L //192.168.244.140 -U blake
crackmapexec smb 192.168.244.140 --shares -u blake -p 'P@ssw0rd123'
```

---

## Part 4: Processes — Inspect, Locate, Kill

### List running processes

```cmd
:: CMD
tasklist                                 :: all processes
tasklist /v                              :: verbose (includes window title, user)
tasklist /svc                            :: show services hosted by each process
tasklist /fi "imagename eq notepad.exe"  :: filter by name
```

```powershell
# PowerShell
Get-Process                                        # all processes
Get-Process notepad                                # one by name
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-Process | Where-Object { $_.WorkingSet -gt 100MB }   # memory hogs
```

### Find WHERE a process spawns from on disk

This is the enumeration-critical part — a malicious process named `svchost.exe` running out of `C:\Users\...\Temp\` instead of `C:\Windows\System32\` is a red flag.

```powershell
# PowerShell — show the executable path for each process
Get-Process | Select-Object Name, Id, Path
Get-Process notepad | Select-Object Path

# Full detail including command line (requires elevation)
Get-CimInstance Win32_Process | Select-Object ProcessId, Name, ExecutablePath, CommandLine
Get-CimInstance Win32_Process -Filter "Name='notepad.exe'" | Select-Object CommandLine, ExecutablePath
```

```cmd
:: CMD (WMIC is deprecated but still present on many systems)
wmic process where name="notepad.exe" get ProcessId,ExecutablePath,CommandLine
```

### Kill processes

```cmd
:: CMD
taskkill /PID 1234                       :: by PID (polite)
taskkill /PID 1234 /F                     :: force
taskkill /IM notepad.exe /F               :: by image name, force
taskkill /IM notepad.exe /T /F            :: /T also kills child processes
```

```powershell
# PowerShell
Stop-Process -Id 1234
Stop-Process -Name notepad -Force
Get-Process notepad | Stop-Process -Force
```

---

## Part 5: System Information

```cmd
:: CMD — the single most useful enumeration command on Windows
systeminfo

:: Pull specific fields
systeminfo | findstr /B /C:"OS Name" /C:"OS Version" /C:"System Type"
systeminfo | findstr /C:"Hotfix"       :: installed patches — gap analysis for privesc
```

```powershell
# PowerShell
Get-ComputerInfo
Get-ComputerInfo | Select-Object OsName, OsVersion, OsArchitecture, CsDomain
Get-HotFix                                         # installed updates
(Get-CimInstance Win32_OperatingSystem).Caption    # OS name
```

```
Why systeminfo matters for enumeration:
  - OS version + build → which privilege escalation exploits apply
  - Installed hotfixes → which patches are MISSING (cross-reference exploit DB)
  - Domain membership → are you on a workgroup or a domain?
  - System uptime, architecture (x86/x64 → payload choice)
```

---

## Part 6: Windows Event Logs

Windows logs are structured and categorized, unlike flat Linux text logs. Read them with Event Viewer (GUI) or `wevtutil`/`Get-WinEvent` (CLI).

### The log categories

```
Application   Events from applications and programs (crashes, errors, info).
System        Events from Windows system components (driver failures, service
              start/stop, hardware issues).
Security      Audit events — logon success/failure, privilege use, object access,
              account management. The most important log for security monitoring.
Setup         Events related to application/OS setup and updates.
Forwarded     Events collected from OTHER machines (central logging).
```

### Reading logs

```cmd
:: CMD — wevtutil
wevtutil el                              :: enumerate all log names
wevtutil qe System /c:10 /rd:true /f:text   :: query last 10 System events
wevtutil qe Security /c:5 /rd:true /f:text  :: last 5 Security events
```

```powershell
# PowerShell — Get-WinEvent (the modern, powerful way)
Get-WinEvent -ListLog *                            # all logs
Get-WinEvent -LogName System -MaxEvents 10
Get-WinEvent -LogName Security -MaxEvents 10

# Failed logons (Security Event ID 4625) — brute-force detection
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} -MaxEvents 20

# Successful logons (Event ID 4624)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4624} -MaxEvents 20

# Events in a time window
Get-WinEvent -FilterHashtable @{LogName='System'; StartTime=(Get-Date).AddHours(-1)}
```

```
Key Security Event IDs to know:
  4624  Successful logon          4625  Failed logon
  4634  Logoff                    4672  Admin privileges assigned
  4720  User account created      4726  User account deleted
  4732  Member added to group     1102  Security log cleared (attacker covering tracks)
```

---

## Part 7: Scheduled Tasks (Recurring)

### GUI

Task Scheduler → Create Task → Triggers tab → New → set schedule (daily/weekly/at logon/at startup) → Actions tab → New → point to a program/script.

### CLI — schtasks

```cmd
:: List all scheduled tasks
schtasks /query /fo LIST /v

:: Create a task that runs daily at 9:00 AM
schtasks /create /tn "DailyBackup" /tr "C:\scripts\backup.bat" /sc daily /st 09:00

:: Run every hour
schtasks /create /tn "HourlyCheck" /tr "C:\scripts\check.bat" /sc hourly

:: Run at system startup
schtasks /create /tn "StartupTask" /tr "C:\scripts\startup.bat" /sc onstart /ru SYSTEM

:: Run at user logon
schtasks /create /tn "LogonTask" /tr "C:\scripts\logon.bat" /sc onlogon

:: Run every 15 minutes
schtasks /create /tn "FreqTask" /tr "C:\scripts\freq.bat" /sc minute /mo 15

:: Delete a task
schtasks /delete /tn "DailyBackup" /f

:: Run a task immediately (testing)
schtasks /run /tn "DailyBackup"
```

```powershell
# PowerShell — the modern ScheduledTasks module
$action = New-ScheduledTaskAction -Execute "C:\scripts\backup.bat"
$trigger = New-ScheduledTaskTrigger -Daily -At 9am
Register-ScheduledTask -TaskName "DailyBackup" -Action $action -Trigger $trigger -RunLevel Highest

Get-ScheduledTask                                  # list
Get-ScheduledTask -TaskName "DailyBackup"
Unregister-ScheduledTask -TaskName "DailyBackup" -Confirm:$false
```

```
Why scheduled tasks matter for security:
  - Persistence: attackers create tasks to re-run their payload after reboot
  - Privesc: a task running as SYSTEM that calls a script YOU can modify = root
  - Enumeration: always 'schtasks /query /v' on a new box to spot both
```

---

## Part 8: Network Configuration

### View configuration

```cmd
:: CMD
ipconfig                                 :: basic — IPs, gateway
ipconfig /all                            :: full — MAC, DNS, DHCP, lease
ipconfig /displaydns                     :: cached DNS entries
ipconfig /flushdns                       :: clear DNS cache
route print                              :: routing table
arp -a                                   :: ARP cache (IP↔MAC map)
getmac                                    :: MAC addresses of all adapters
getmac /v                                :: verbose with adapter names
```

```powershell
# PowerShell
Get-NetIPConfiguration                             # like ipconfig /all
Get-NetIPAddress                                   # all IP addresses
Get-NetAdapter                                     # network adapters + status
Get-NetRoute                                       # routing table
Get-DnsClientCache                                 # cached DNS
```

### Configure a second interface — GUI

```
Settings → Network & Internet → Advanced network settings →
  select the adapter → Edit IP assignment → Manual → turn on IPv4 →
  set IP / mask / gateway → Save

Or the classic path:
  ncpa.cpl (Run dialog) → right-click adapter → Properties →
  Internet Protocol Version 4 (TCP/IPv4) → Properties →
  "Use the following IP address"
```

### Configure a second interface — PowerShell

```powershell
# List adapters to get the interface name/index
Get-NetAdapter

# Set a static IP on the second adapter (replace "Ethernet 2" with the real name)
New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 172.16.0.10 `
    -PrefixLength 24 -DefaultGateway 172.16.0.1

# Set DNS
Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses 172.16.0.1

# Remove an IP
Remove-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 172.16.0.10 -Confirm:$false
```

### Configure a route to a remote subnet (through another machine)

The checklist item: reach a subnet not on your primary network, via a gateway machine that is.

```cmd
:: CMD — add a route to 10.10.0.0/24 via 172.16.0.1
route add 10.10.0.0 mask 255.255.255.0 172.16.0.1

:: Make it persistent across reboots
route -p add 10.10.0.0 mask 255.255.255.0 172.16.0.1

:: Delete
route delete 10.10.0.0
```

```powershell
# PowerShell
New-NetRoute -DestinationPrefix "10.10.0.0/24" -InterfaceAlias "Ethernet 2" -NextHop "172.16.0.1"
```

### IPv6 configuration

```powershell
# View IPv6 addresses
Get-NetIPAddress -AddressFamily IPv6

# Assign a static IPv6 address
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress "2001:db8::10" -PrefixLength 64

# Test IPv6 connectivity
Test-NetConnection -ComputerName "2001:db8::1"
ping -6 2001:db8::1
```

```cmd
:: CMD
netsh interface ipv6 show addresses
netsh interface ipv6 add address "Ethernet" 2001:db8::10/64
```

---

## Part 9: Network Troubleshooting

```cmd
:: nbtstat — NetBIOS over TCP/IP. Resolve NetBIOS names, see name tables.
nbtstat -A 192.168.244.140      :: remote machine's NetBIOS name table (by IP)
nbtstat -a HOSTNAME             :: by name
nbtstat -n                      :: local NetBIOS names
nbtstat -c                      :: NetBIOS name cache

:: ipconfig — covered above; the first troubleshooting step
ipconfig /all

:: getmac — MAC addresses (useful for DHCP reservations, identifying hosts)
getmac /v

:: tracert — trace the path to a host (Windows traceroute), hop by hop
tracert 8.8.8.8
tracert -d 8.8.8.8              :: -d = don't resolve hostnames (faster)

:: Other essentials
ping 172.16.0.1
nslookup google.com            :: DNS resolution test
netstat -ano                   :: all connections + listening ports + owning PID
netstat -ano | findstr LISTENING
Test-NetConnection 172.16.0.1 -Port 445   :: PowerShell — test a specific port
```

```
netstat -ano decoded:
  -a  all connections and listening ports
  -n  numeric (don't resolve names — faster)
  -o  show the owning process ID (PID)
  → cross-reference the PID with tasklist to see WHAT owns a suspicious port
```

---

## Part 10: Mapping Network Drives

```cmd
:: CMD
net use Z: \\192.168.244.140\DataShare                 :: map, prompt for creds
net use Z: \\192.168.244.140\DataShare /user:blake P@ssw0rd123
net use Z: \\192.168.244.140\DataShare /persistent:yes :: reconnect at logon
net use                                                  :: list mapped drives
net use Z: /delete                                       :: unmap
```

```powershell
# PowerShell
New-PSDrive -Name "Z" -PSProvider FileSystem -Root "\\192.168.244.140\DataShare" -Persist
Get-PSDrive -PSProvider FileSystem
Remove-PSDrive -Name "Z"

# With credentials
$cred = Get-Credential
New-PSDrive -Name "Z" -PSProvider FileSystem -Root "\\192.168.244.140\DataShare" -Credential $cred
```

### GUI

File Explorer → This PC → right-click → Map network drive → pick a letter → enter `\\192.168.244.140\DataShare` → optionally "Connect using different credentials" → Finish.

---

## Part 11: GUI File Operations (Explorer)

The checklist wants you to know the Explorer workflow too.

```
Create a file:
  Right-click in a folder → New → Text Document (or any type)

Show file name extensions:
  View tab → Show → File name extensions  (check it)
  (Windows 11: View → Show → File name extensions)
  Critical for security — "invoice.pdf.exe" hides as "invoice.pdf" with
  extensions hidden.

Show hidden files:
  View tab → Show → Hidden items (check it)
  Reveals files/folders with the Hidden attribute and system files.

Change permissions on a file:
  Right-click file → Properties → Security tab → Edit →
  select a user/group → check/uncheck Allow/Deny boxes → Apply

Share a directory:
  Right-click folder → Properties → Sharing tab → Advanced Sharing →
  check "Share this folder" → Permissions → add users/rights → OK
  (Or: right-click → Give access to → specific people)
```

---

## Part 12: Disabling the Firewall

> Lab only. Never disable the firewall on a production or internet-facing host.

### GUI

```
Settings → Privacy & security → Windows Security → Firewall & network protection →
  click each profile (Domain / Private / Public) → toggle Microsoft Defender Firewall OFF

Or: wf.msc (Run dialog) → Windows Defender Firewall Properties →
  set Firewall state to Off per profile
```

### PowerShell / CLM

```powershell
# PowerShell — disable all profiles
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False

# Re-enable (do this when the lab is done)
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True

# Check status
Get-NetFirewallProfile | Select-Object Name, Enabled
```

```cmd
:: CMD — netsh (legacy but works everywhere)
netsh advfirewall set allprofiles state off
netsh advfirewall set allprofiles state on     :: re-enable
netsh advfirewall show allprofiles             :: status
```

---

## Prove You Understand It

1. Give the CLI and PowerShell command to find every `.txt` file under `C:\Users` recursively.
2. What does `icacls C:\data /grant blake:(OI)(CI)(F) /T` do, flag by flag?
3. A process named `svchost.exe` is running from `C:\Users\blake\AppData\Local\Temp\`. How do you find that path, and why is it suspicious?
4. Which Security Event ID means a failed logon? Which means the Security log was cleared?
5. Write a `schtasks` command to run `C:\scripts\persist.exe` as SYSTEM at every startup.
6. What does `netstat -ano` show that `netstat -an` doesn't, and how do you use it?
7. Give the PowerShell to add a static route to `10.10.0.0/24` via `172.16.0.1`.
8. In Explorer, which two "Show" settings must you enable to see a file truly named `invoice.pdf.exe`?
9. Disable all firewall profiles two different ways (PowerShell and netsh).
10. What's the single most useful command for enumerating a freshly compromised Windows box, and what three things do you look for in its output?

## What You Keep

Add a `Windows/` note to your repo with:
- The CLI ↔ PowerShell command table from this lab
- The Security Event ID reference
- The enumeration checklist (systeminfo → users/groups → shares → processes → scheduled tasks → network)

This is your Windows quick-reference for both admin work and post-exploitation enumeration.
