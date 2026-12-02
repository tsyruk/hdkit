# Commands

Three places to run things, each for different jobs:

| Tool | Best for |
|------|----------|
| **CMD** | Quick network and system checks, legacy tools |
| **PowerShell** | Admin tasks, Active Directory, scripting, structured output |
| **Run box** (`Win + R`) | Instantly opening Windows tools |

!!! tip "Run as administrator"
    Many commands need elevation. Search for CMD or PowerShell, right-click, then **Run as administrator**.

!!! warning "Look before you leap"
    Read-only commands (`ipconfig`, `Get-*`) are safe. Anything that deletes, resets, or changes (`del`, `Remove-*`, `Set-*`, `netsh ... reset`) deserves a second look, and ideally a ticket note.
