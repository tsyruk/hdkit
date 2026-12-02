# Windows Run Commands

Press `Win + R`, type the command, press Enter.

| Command | Opens | Use it for |
|---------|-------|------------|
| `cmd` | Command Prompt | Quick commands |
| `powershell` | PowerShell | Admin tasks |
| `taskmgr` | Task Manager | Slow PC, frozen apps |
| `devmgmt.msc` | Device Manager | Drivers, missing hardware |
| `diskmgmt.msc` | Disk Management | Drives, partitions |
| `services.msc` | Services | Restart or check services |
| `eventvwr` | Event Viewer | Errors and crashes |
| `compmgmt.msc` | Computer Management | Users, shares, many tools |
| `lusrmgr.msc` | Local Users and Groups | Local accounts (not on Home editions) |
| `gpedit.msc` | Local Group Policy | Local policy settings |
| `regedit` | Registry Editor | Advanced fixes (back up first) |
| `msconfig` | System Configuration | Boot options, startup |
| `ncpa.cpl` | Network Connections | Adapter settings |
| `appwiz.cpl` | Programs and Features | Uninstall software |
| `control` | Control Panel | Legacy settings |
| `sysdm.cpl` | System Properties | Computer name, domain, remote |
| `inetcpl.cpl` | Internet Options | Proxy and legacy browser settings |
| `main.cpl` | Mouse Properties | Mouse issues |
| `mmsys.cpl` | Sound | Audio devices |
| `printmanagement.msc` | Print Management | Print servers (needs the tool installed) |
| `perfmon` | Performance Monitor | Deeper performance data |
| `resmon` | Resource Monitor | Disk and network use by process |
| `mstsc` | Remote Desktop | Connect to another PC |
| `msinfo32` | System Information | Detailed hardware and software summary |
| `cleanmgr` | Disk Cleanup | Free space |
| `snippingtool` | Snipping Tool | Screenshots for tickets |
| `\\server\share` | A network share | Access shared folders |
| `%temp%` | Temp folder | Clear temp files |
| `%appdata%` | AppData Roaming | App settings and profiles |
| `shell:startup` | Startup folder | Apps that launch at sign-in |

!!! warning "Registry"
    `regedit` changes can break Windows. Export the key before editing.
