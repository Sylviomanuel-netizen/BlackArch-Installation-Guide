# Read-only post-installation checks

```sh
cat /etc/os-release
uname -r
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINTS
findmnt /
findmnt /boot/efi
systemctl --failed
pacman-conf --repo-list
```

Check the expected root mapping, EFI mount, repositories and service status. These checks do not prove complete security. Redact identifying information before sharing output. For encrypted root and boot recovery consult https://wiki.archlinux.org/title/Dm-crypt and the relevant bootloader documentation.
