When I get a new Windows computer, I back up the OS so that I can revert to it should OS updates or other software make it fail in ways that are too complex for me to untangle. I generally don't trust bundled backup programs because they often don't back up system files in a predictable way or the restore process takes too long. After backing up, I run the latest OS updates and back up again.

# Backup
1. Disable hibernation:
    1. Running cmd as administrator, enter,
    `powercfg /h off`
2. Disable swap:
    1. Control Panel > System > Advanced System Settings > Advanced tab > Performance > Settings > Advanced tab > Virtual Memory > Change... >   
    2. Uncheck "Automatically manage".  
    3. Select "No paging file" for partitions to be backed up.
    4. Click "Set".
3. Re-partition drive:
    1. Note: For the initial backup, do not execute this step and instead back up the entire disk to capture the factory restore partition if it exists.
    2. Run GPartEd live CD and re-partition the drive to create a partition for user documents and data if one doesn't exist already
4. Move user docs:
    1. In Windows Explorer, open C:\Users and Documents\[Your User].
    2. Move user folders (Documents, Downloads, Favorites, Music, Pictures, Videos, etc.) to the newly created user partition using Properties > Location tab.
5. Clone partitions:
    1. Run Clonezilla with image mode (as opposed to partition mode).

# Restore
1. Clone partitions back to drive.
2. Re-enable swap:
3. Virtual Memory > Select "System manage size".
4. Re-enable hibernation:
`powercfg /h on`
