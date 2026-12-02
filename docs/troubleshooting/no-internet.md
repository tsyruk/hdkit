# No Internet / Can't Connect

## Symptoms

- "No internet" or a yellow triangle on the network icon
- Websites fail to load but apps may still work
- Works for others but not this user

## Ask first

- Wired or Wi-Fi?
- Does anyone else nearby have the problem?
- Did it work earlier today? What changed?
- Can they reach internal resources, external sites, or neither?

## Steps

1. **Check the physical layer.** Cable seated, Wi-Fi switch or airplane mode off, link light on.
2. **Try another site and another device** to scope the problem.
3. **Toggle the adapter**: disable and enable it, or toggle Wi-Fi off and on.
4. **Check the IP configuration:**
   ```
   ipconfig /all
   ```
    - IP starting with `169.254.x.x` means no DHCP response. Check the cable, Wi-Fi, or DHCP server.
    - No default gateway means the connection never fully came up.
5. **Test in layers:**
   ```
   ping 127.0.0.1
   ping <default gateway>
   ping 8.8.8.8
   ping google.com
   ```
    - Fails at gateway: local network problem.
    - Works to `8.8.8.8` but not `google.com`: DNS problem.
6. **Fix DNS or stale config:**
   ```
   ipconfig /release
   ipconfig /renew
   ipconfig /flushdns
   ```
7. **Reset the network stack** (admin prompt, then restart):
   ```
   netsh winsock reset
   netsh int ip reset
   ```
8. **Check for a proxy or VPN** interfering: Settings > Network > Proxy, and disconnect any VPN to test.
9. **Update or roll back the network driver** in Device Manager.

## Verify

Browse an external site, open an internal resource, and confirm the fix survives a restart.

## Escalate if

- Multiple users are affected (likely switch, router, ISP, or DHCP)
- The adapter is missing from Device Manager after a restart
- Everything checks out locally but the gateway is unreachable
