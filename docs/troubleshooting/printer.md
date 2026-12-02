# Printer Problems

## Symptoms

- Job stuck in queue, printer shows offline, wrong output, no printer listed

## Ask first

- Which printer, and is it the only one failing?
- Can other users print to it?
- Is the printer on, with no error on its own screen (paper, toner, jam)?
- Network printer or USB?

## Steps

1. **Check the printer itself:** power, paper, jams, error messages, network cable or Wi-Fi.
2. **Clear the queue:** Settings > Printers & scanners > the printer > Open queue > cancel all.
3. **Restart the print spooler** (admin prompt):
   ```
   net stop spooler
   del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*"
   net start spooler
   ```
4. **Confirm the printer is not set to "Use printer offline".**
5. **Ping the printer's IP** to confirm it is reachable.
6. **Set the correct default printer** and print a test page.
7. **Remove and re-add the printer**, using the IP or the print server path.
8. **Reinstall or update the driver** from the manufacturer or the approved source.

## Verify

Print a test page, then print from the actual app the user was using.

## Escalate if

- Print server issues affect many users
- The printer hardware needs service
- Driver deployment must be done centrally
