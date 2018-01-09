# Installasjon og konfigurasjon av Linux.

## Grub
* sudo yum install epel-release
* sudo yum --enablerepo epel install ntfs-3g
* sudo grub2-mkconfig -o /boot/grub2/grub.cfg

## MariaDB
* sudo yum install mariadb
* sudo yum install mariadb-server
* systemctl status mariadb
  * Viser status
* systemctl enable mariadb
* systemctl start mariadb
* mysql_secure_installation