# Frequently Asked Questions
## Omxplayer

**Q:** omxplayer fails with the following error when I try to open/play a file

`* failed to open vchiq instance`

**A:** As compared to other distros, security on Fedberry is a bit tighter. By default it won't allow access to /dev/vchiq for non-root users. If you want to use omxplayer as a non root user, you will have to add the desired user to the 'video' group and then reboot.

`usermod -aG video USERNAME`