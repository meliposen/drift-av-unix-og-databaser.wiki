# Installasjon og konfigurasjon av Linux.

## Grub
```bash
sudo yum install epel-release
sudo yum --enablerepo epel install ntfs-3g
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```
## Firewall settings
```bash
# List all zones by:
[user@computer]$ firewall-cmd --list-all-zones
# Get the default zone by:
[user@computer]$ firewall-cmd --get-default-zone
# Set the default zone by:
[user@computer]$ firewall-cmd --set-default-zone=<Zone>
# Ask FirewallD to remember the default zone after a reboot:
[user@computer]$ firewall-cmd --permanent --set-default-zone=<Zone>
```