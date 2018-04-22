# 1. Backup your data
This is the first and most important step! If something goes wrong and you need to perform a fresh install, then you can easily restore your data. Either do a full system backup or at least backup important data such as: documents, pictures, config files, log files, databases etc.

# 2. Update to latest F25 packages
As root user:

`dnf update --refresh`

and then reboot to ensure your running the latest kernel.

`reboot`

# 3. Install dnf-plugin-system-upgrade package
(If you haven't already)

`dnf install dnf-plugin-system-upgrade `

# 4. Begin the upgrade using DNF
`dnf system-upgrade download --releasever=26`

Then check for any any errors. You _may_ need to append the following command line switches:

`--best`

`--allowerasing`

# 5. Reboot and continue the upgrade process
This step may take a **LONG** time depending on how many packages need to be installed/updated.

`dnf system-upgrade reboot`

# 6. Post upgrade cleanup
As root user:
### Rebuild the RPM database

`rpm --rebuilddb`

### Do distro sync
`dnf distro-sync --setopt=deltarpm=0`

# 7. Post upgrade issues
- If you get dropped to a maintenance shell when booting, add `fsck.repair=yes` to /boot/cmdline.txt and then reboot.