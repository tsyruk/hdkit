# CMD Commands

## Network

| Command | Use it when | How to read it |
|---------|-------------|----------------|
| `ipconfig` | Quick IP check | Look at IPv4 Address and Default Gateway |
| `ipconfig /all` | Need DNS, DHCP, MAC | `169.254.x.x` = no DHCP. Check DNS Servers and DHCP Enabled |
| `ipconfig /release` then `/renew` | Bad or stale IP lease | New IP should appear after renew |
| `ipconfig /flushdns` | Sites load wrong or by IP only | Should say "Successfully flushed" |
| `ping <host>` | Test reachability | Replies = reachable. "Request timed out" = blocked or down. Check time in ms |
| `ping -t <host>` | Watch for dropouts | Stop with `Ctrl + C`. Intermittent timeouts = unstable link |
| `tracert <host>` | Find where traffic stops | Last good hop shows where the break is. `* * *` can be a firewall, not always a failure |
| `nslookup <name>` | Test DNS | Returns the IP for the name. "Non-existent domain" = DNS problem |
| `netstat -ano` | See connections and ports | Match the PID to an app in Task Manager |
| `arp -a` | See IP to MAC mapping | Duplicate MACs or odd entries can hint at conflicts |
| `netsh winsock reset` | Network stack is broken | Needs a restart |
| `netsh int ip reset` | Reset TCP/IP | Needs a restart |
| `getmac` | Need MAC address | Lists MACs for adapters |

## System

| Command | Use it when | How to read it |
|---------|-------------|----------------|
| `systeminfo` | Need OS version, uptime, hotfixes | Check OS build, boot time, RAM |
| `hostname` | Confirm the computer name | Prints the name |
| `whoami` | Confirm who you are signed in as | `domain\user` |
| `whoami /groups` | Check group memberships | Shows security groups |
| `sfc /scannow` | Suspect corrupt system files | "Found and repaired" or "no integrity violations" |
| `DISM /Online /Cleanup-Image /RestoreHealth` | SFC cannot fix things | Run before SFC again if SFC fails |
| `chkdsk C: /scan` | Disk errors suspected | Reports errors without locking the drive |
| `tasklist` | List running processes | Pair with `taskkill` |
| `taskkill /IM app.exe /F` | App is frozen | Force closes the process |
| `gpupdate /force` | Group Policy change not applied | Refreshes computer and user policy |
| `gpresult /r` | See which policies apply | Lists applied GPOs |
| `shutdown /r /t 0` | Restart now | Use `/t 60` for a delay |
| `net user <name> /domain` | Check a domain account | Shows lockout, expiry, groups |
| `net use` | See mapped drives | `net use Z: \\server\share` to map |

## Files

| Command | What it does |
|---------|--------------|
| `dir` | List files |
| `cd <path>` | Change folder |
| `copy` / `xcopy` / `robocopy` | Copy files (robocopy for big or reliable jobs) |
| `del` | Delete files (careful) |
| `cls` | Clear the screen |
