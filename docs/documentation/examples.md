# Worked Examples

Fictional examples to model your own notes on.

## Example 1: Printer offline

```
SUMMARY
User cannot print to shared printer HP-2F (shows Offline).

USER / CONTACT
Jordan Lee, Accounting, 2nd floor.

DESCRIPTION
User reports printer has shown "Offline" since this morning. Other users on the floor can print.

TROUBLESHOOTING STEPS
1. Verified printer powered on, no errors on its display - OK
2. Pinged printer IP - replies received, 3 ms
3. Checked user's print queue - 4 stuck jobs, status "Error"
4. Cleared queue and restarted Print Spooler service - queue cleared
5. Confirmed "Use Printer Offline" was unchecked - already unchecked
6. Removed and re-added printer via print server path - added successfully
7. Printed test page - successful

ROOT CAUSE
Corrupted job in the user's local spooler blocking the queue.

RESOLUTION
Cleared spooler and re-added the printer.

VERIFICATION
Test page and a real document printed. User confirmed.
```

## Example 2: Account lockout

```
SUMMARY
User account repeatedly locking out.

DESCRIPTION
Sam Rivera reports being locked out three times today after changing password yesterday.

TROUBLESHOOTING STEPS
1. Verified identity per policy
2. Unlocked account in AD - user could sign in
3. Account locked again after 10 minutes
4. Asked user about other devices - phone mail app still using old password
5. User removed and re-added work account on phone with new password
6. Monitored for 30 minutes - no further lockouts

ROOT CAUSE
Phone mail client retrying with the old password.

RESOLUTION
Updated saved credentials on the mobile device.

VERIFICATION
No lockouts after 30 minutes. User confirmed.

FOLLOW-UP
Reminded user to update saved passwords on all devices after a change.
```

## Example 3: Escalation (multiple users, no internet)

```
ESCALATION: Floor 3 users cannot reach internet
Priority: High   Escalating to: Network team

Scope: 8 users on floor 3, floors 1-2 unaffected
Started: approx 09:10
Symptoms: Wired and Wi-Fi clients get 169.254.x.x addresses
Steps taken:
1. Confirmed issue on two affected PCs - APIPA address on both
2. Checked cable and link light - link up
3. Tested a laptop on floor 2 - works
4. ipconfig /release and /renew on affected PCs - no DHCP response

Result: Suspect DHCP scope or floor 3 switch issue
Business impact: 8 users unable to work online
User has been told: Network team engaged, update within 30 minutes
```
