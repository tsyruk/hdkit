# Networking Fundamentals

## Key concepts

| Term | Plain meaning |
|------|---------------|
| **IP address** | A device's address on a network |
| **Subnet mask** | Defines which addresses are on the same local network |
| **Default gateway** | The router, the way out to other networks |
| **DNS** | Translates names (example.com) into IP addresses |
| **DHCP** | Hands out IP addresses automatically |
| **MAC address** | Hardware address of a network card |
| **NAT** | Lets many private devices share one public IP |
| **VLAN** | Logical separation of a network |
| **VPN** | Encrypted tunnel to another network |
| **Firewall** | Allows or blocks traffic by rules |

## Private IP ranges

| Range | Notes |
|-------|-------|
| `10.0.0.0 - 10.255.255.255` | Large networks |
| `172.16.0.0 - 172.31.255.255` | Medium |
| `192.168.0.0 - 192.168.255.255` | Home and small office |
| `169.254.x.x` | **APIPA**: the device could not reach DHCP |
| `127.0.0.1` | Loopback, the computer itself |

## Common ports

| Port | Protocol | Use |
|------|----------|-----|
| 20/21 | FTP | File transfer |
| 22 | SSH / SFTP | Secure shell |
| 23 | Telnet | Insecure remote access |
| 25 | SMTP | Sending email |
| 53 | DNS | Name resolution |
| 67/68 | DHCP | IP assignment |
| 80 | HTTP | Web |
| 110 | POP3 | Receiving email |
| 143 | IMAP | Receiving email |
| 443 | HTTPS | Secure web |
| 445 | SMB | Windows file sharing |
| 3389 | RDP | Remote Desktop |

## Troubleshooting by layer

1. **Cable, link, Wi-Fi?** Physical.
2. **IP address correct?** Not `169.254`. (`ipconfig`)
3. **Can I reach the gateway?** `ping <gateway>`
4. **Can I reach the internet by IP?** `ping 8.8.8.8`
5. **Can I resolve names?** `nslookup google.com`
6. **Is the app or port blocked?** `Test-NetConnection host -Port 443`

Where it stops working tells you where to look.

## Quick subnet reference

| CIDR | Mask | Usable hosts |
|------|------|--------------|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /30 | 255.255.255.252 | 2 |
