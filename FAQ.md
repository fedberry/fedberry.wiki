# Frequently Asked Questions
## Kernel

**Q:** How do I change the kernel used for booting?

**A:** As root user, run [fedberry-config](https://github.com/fedberry/fedberry-config), navigate to (System ---> Set Boot Kernel), select the desired kernel, then reboot.

`fedberry-config`

## Omxplayer

**Q:** omxplayer fails with the following error when I try to open/play a file

`* failed to open vchiq instance`

**A:** As compared to raspbian, security on Fedberry is a bit tighter and by default and won't allow access to /dev/vchiq for non-root users. If you want to use omxplayer as a non-root user, you will have to add the desired user to the 'video' group and then reboot.

`usermod -aG video USERNAME`

## Upgrading
**Q:** How do I upgrade Fedberry to a newer release?

**A:** You can upgrade to newer releases using dnf's system-upgrade plugin. Refer:

[Upgrade Fedberry 25 to 26 Using DNF](https://github.com/fedberry/fedberry/wiki/Upgrade-Fedberry-25-to-26-Using-DNF)

[Upgrade Fedberry 26 to 27 Using DNF](https://github.com/fedberry/fedberry/wiki/Upgrade-Fedberry-26-to-27-Using-DNF)

