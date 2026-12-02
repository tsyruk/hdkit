# Outlook Issues

## Symptoms

- Outlook will not open, keeps asking for a password, "Disconnected", not syncing, search broken

## Ask first

- Desktop app, web (OWA), or mobile? Does the web version work?
- Exact error text?
- One mailbox or all?
- Any recent password change or Office update?

## Steps

1. **Test Outlook on the web.** If that works, the mailbox is fine and the problem is the local app or profile.
2. **Check internet and "Work Offline"** (Send/Receive tab).
3. **Restart Outlook in safe mode** to rule out add-ins:
   ```
   outlook.exe /safe
   ```
4. **Update credentials:** Control Panel > Credential Manager > remove saved Microsoft Office or Outlook entries, then sign in again.
5. **Repair the profile:** File > Account Settings > Repair, or create a new profile via Control Panel > Mail > Show Profiles.
6. **Repair the data file** if needed (SCANPST.EXE) for a corrupted PST.
7. **Rebuild search index:** File > Options > Search > Indexing Options.
8. **Run Office repair:** Settings > Apps > Microsoft 365 > Modify > Quick Repair, then Online Repair if needed.

## Verify

Send and receive a test email, confirm the folder list syncs, and confirm the search works.

## Escalate if

- Web access also fails (server side or licensing)
- Mailbox is full, missing, or needs admin changes
- Many users are affected at once
