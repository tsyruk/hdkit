# Password Resets and Account Lockouts

## Symptoms

- "Incorrect password", "account locked", or prompts repeating after a password change

## Ask first

- What exact message do they see, and on which system?
- Did they recently change their password?
- Do they have old credentials saved on another device (phone mail, saved Wi-Fi, mapped drive)? These are the classic lockout cause.

## Before you do anything

!!! warning "Verify identity first"
    Follow your company's verification process before any reset. Social engineering targets help desks. Never reset on the strength of "I am in a hurry, I am the boss".

## Steps (Active Directory environment)

1. Verify the user's identity per policy.
2. Find the account in Active Directory Users and Computers, or with PowerShell:
   ```powershell
   Get-ADUser jsmith -Properties LockedOut, PasswordExpired, PasswordLastSet
   ```
3. **Unlock** if locked:
   ```powershell
   Unlock-ADAccount -Identity jsmith
   ```
4. **Reset** if needed, with "User must change password at next logon":
   ```powershell
   Set-ADAccountPassword -Identity jsmith -Reset
   Set-ADUser -Identity jsmith -ChangePasswordAtLogon $true
   ```
5. If it locks again, find the source: check other devices, mobile mail, and mapped drives with old credentials, and check the lockout source in event logs on the domain controller (Event ID 4740).
6. For cloud accounts, use the admin portal instead (for example Microsoft 365 admin center).

## Verify

Have the user sign in, then confirm they stay unlocked after a few minutes.

## Escalate if

- Account keeps locking and you cannot find the source
- Suspected compromise (unusual sign-in locations, unexpected MFA prompts)
- The user cannot be verified through the normal process
