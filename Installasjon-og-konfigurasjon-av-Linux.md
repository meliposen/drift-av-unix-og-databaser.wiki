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
firewall-cmd --list-all-zones
# Get the default zone by:
firewall-cmd --get-default-zone
# Set the default zone by:
firewall-cmd --set-default-zone=<Zone>
# Ask FirewallD to remember the default zone after a reboot:
firewall-cmd --permanent --set-default-zone=<Zone>
```
```bash
# list active zones
firewall-cmd --get-active-zones
# If the zone is not active, restart the network service, or restart the computer
# add the MariaDB service to the dmz zone for the current session, 
# i.e. we are opening the network for connections to MariaDB:
firewall-cmd --zone=dmz --add-service mysql
# We must also ask firewalld to remember our decision after a reboot:
firewall-cmd --permanent --zone=dmz --add-service mysql