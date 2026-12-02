# PowerShell Commands

PowerShell outputs **objects**, not just text, so you can filter and format results. Pattern: `Verb-Noun`.

## Discover

```powershell
Get-Help Get-Service -Examples   # Learn a command
Get-Command *network*            # Find commands
Get-Member                       # Pipe an object into this to see its properties
```

## System and processes

| Command | Use it when |
|---------|-------------|
| `Get-ComputerInfo` | Need full system details |
| `Get-Process | Sort CPU -Desc | Select -First 10` | Find the CPU hogs |
| `Stop-Process -Name notepad -Force` | Kill a frozen app |
| `Get-Service` | See services and their status |
| `Restart-Service -Name Spooler` | Fix print spooler issues |
| `Get-EventLog -LogName System -Newest 20` | Check recent system events |
| `Get-WinEvent -LogName Application -MaxEvents 20` | Newer event log command |
| `Get-HotFix` | List installed updates |
| `Get-PSDrive` | Check disk space |

## Network

| Command | Use it when |
|---------|-------------|
| `Get-NetIPConfiguration` | Quick IP, gateway, DNS view |
| `Test-NetConnection google.com` | Ping plus connection details |
| `Test-NetConnection server -Port 443` | Is a specific port open? `TcpTestSucceeded : True` means yes |
| `Resolve-DnsName example.com` | DNS lookup |
| `Get-NetAdapter` | Adapter status and speed |
| `Restart-NetAdapter -Name "Wi-Fi"` | Bounce an adapter |
| `Clear-DnsClientCache` | Flush DNS |

## Active Directory (needs the RSAT module)

```powershell
Get-ADUser jsmith -Properties *                          # Full user details
Get-ADUser jsmith -Properties LockedOut | Select LockedOut
Unlock-ADAccount -Identity jsmith                        # Unlock
Set-ADAccountPassword -Identity jsmith -Reset            # Reset password
Get-ADGroupMember "Group Name"                           # Who is in a group
Add-ADGroupMember -Identity "Group Name" -Members jsmith # Add to group
Get-ADComputer PC-NAME -Properties *                     # Computer details
Search-ADAccount -LockedOut                              # Everyone locked out
```

## Filtering and output

```powershell
Get-Service | Where-Object Status -eq "Running"
Get-Process | Select-Object Name, CPU, Id
Get-Service | Export-Csv services.csv -NoTypeInformation
Get-Process | Out-File processes.txt
```

!!! note "Execution policy"
    If a script will not run, check `Get-ExecutionPolicy`. Do not loosen it system-wide without approval. Use `-Scope Process` for temporary changes.

## Safety habit

Add `-WhatIf` to many change commands to preview without doing it:

```powershell
Remove-Item C:\Temp\* -WhatIf
```
