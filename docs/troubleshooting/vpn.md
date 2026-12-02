# VPN Issues

## Symptoms

- Cannot connect, connects but cannot reach resources, keeps dropping

## Ask first

- What is the exact error and which VPN client?
- Is regular internet working without the VPN?
- Home network, public Wi-Fi, or hotspot?
- Did it work before? What changed (password, MFA, update)?

## Steps

1. **Confirm normal internet works** first. A VPN cannot fix no internet.
2. **Check credentials and MFA.** Expired password or a missed MFA prompt is the top cause.
3. **Check date and time** on the device. Certificate-based VPNs fail when the clock is wrong.
4. **Restart the VPN client**, then the computer.
5. **Try another network** (phone hotspot) to rule out the home router or ISP blocking VPN traffic.
6. **Connected but cannot reach resources:** check DNS and test by IP vs name.
   ```
   nslookup internal-server
   ping <internal IP>
   ```
7. **Reinstall or update the VPN client** if nothing else works.

## Verify

Connect, reach an internal resource by name, and stay connected for several minutes.

## Escalate if

- Many users cannot connect (gateway or firewall problem)
- Certificates or VPN configuration need changing
- The error points to server or policy rules
