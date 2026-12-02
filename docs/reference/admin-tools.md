# Administrative Tools

| Tool | How to open | What it is for |
|------|-------------|----------------|
| **Task Manager** | `Ctrl + Shift + Esc` | Processes, performance, startup apps |
| **Device Manager** | `devmgmt.msc` | Drivers and hardware status |
| **Event Viewer** | `eventvwr` | Errors, warnings, crashes, logon events |
| **Services** | `services.msc` | Start, stop, and restart services |
| **Disk Management** | `diskmgmt.msc` | Drives and partitions |
| **Computer Management** | `compmgmt.msc` | Many tools in one place |
| **Resource Monitor** | `resmon` | See what is using disk and network |
| **Performance Monitor** | `perfmon` | Long-term performance data |
| **Local Users and Groups** | `lusrmgr.msc` | Local accounts |
| **Group Policy Editor** | `gpedit.msc` | Local policy (Pro and above) |
| **Registry Editor** | `regedit` | Registry (careful) |
| **System Configuration** | `msconfig` | Boot and startup options |
| **System Information** | `msinfo32` | Hardware and software inventory |
| **Remote Desktop** | `mstsc` | Connect to another computer |
| **Control Panel** | `control` | Legacy settings |

## Domain environment tools (RSAT)

| Tool | Purpose |
|------|---------|
| **Active Directory Users and Computers** (`dsa.msc`) | Users, computers, groups, unlocks, resets |
| **Group Policy Management** (`gpmc.msc`) | Create and link policies |
| **DNS Manager** (`dnsmgmt.msc`) | DNS records |
| **DHCP Manager** (`dhcpmgmt.msc`) | Scopes and leases |
| **Print Management** (`printmanagement.msc`) | Print servers and drivers |

## Cloud admin portals

- **Microsoft 365 admin center**: licenses, users, mailboxes
- **Entra ID (Azure AD)**: identity, MFA, sign-in logs
- **Intune**: device management

Which of these you can use depends on your role. Ask what you have access to and note it here.

## Event Viewer cheat sheet

| Event ID | Log | Meaning |
|----------|-----|---------|
| 4624 | Security | Successful logon |
| 4625 | Security | Failed logon |
| 4740 | Security | Account locked out |
| 41 | System | Unexpected shutdown or crash |
| 1000 | Application | Application crash |
| 7036 | System | Service started or stopped |
