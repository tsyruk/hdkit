# Slow Computer

## Symptoms

- Long boot times, laggy apps, fans screaming, freezing

## Ask first

- Slow all the time or only with certain apps?
- When did it start? Any recent installs or updates?
- When did they last restart? (Uptime of 40 days is common.)
- Is anyone else with the same model affected?

## Steps

1. **Restart.** Yes, really. Check uptime in Task Manager > Performance > CPU.
2. **Open Task Manager** (`Ctrl + Shift + Esc`) and sort by CPU, Memory, and Disk. Find the offender.
3. **Check disk space.** Under about 10 percent free causes real slowdowns. Run Disk Cleanup or Storage Sense.
4. **Trim startup apps:** Task Manager > Startup apps, disable non-essential items.
5. **Check for pending updates** and for an update that is stuck.
6. **Scan for malware** with the approved security tool.
7. **Check system health:**
   ```
   sfc /scannow
   DISM /Online /Cleanup-Image /RestoreHealth
   ```
8. **Check disk health:**
   ```
   chkdsk C: /scan
   ```
9. **Check hardware:** very low RAM, an old spinning hard drive, or thermal throttling (dusty vents).

## Verify

Reboot, then compare boot time and the Task Manager baseline with what you saw before.

## Escalate if

- Disk reports errors or SMART warnings
- Hardware upgrade or replacement is needed
- Suspected malware that the scan does not clear
