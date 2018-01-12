 # Install and setup MariaDB
```bash
sudo yum install mariadb
sudo yum install mariadb-server
systemctl status mariadb         # Viser status
systemctl enable mariadb
systemctl start mariadb
mysql_secure_installation
# log in as root
mysql -u root -p
```

```sql
CREATE USER 'user1'@'localhost' IDENTIFIED BY 'abc';
GRANT ALL PRIVILEGES ON *.* TO 'user1'@'localhost' WITH GRANT OPTION;
CREATE DATABASE db1;
```
*editing MariaDB my.cnf file*
```bash
sudo emacs /etc/my.cnf &
```
```
[client]
character-set-client=utf8
[mysqld]
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
user=mysql
log-bin=mysql-bin
log-bin-trust-function-creators
log=mysql.log
character-set-server=utf8
collation-server=utf8_danish_ci
default-storage-engine=MyISAM
max_connections=200
sql-mode = NO_AUTO_CREATE_USER
[mysqld_safe]
log-error=/var/log/mysql-error.log
pid-file=/var/run/mysqld/mysqld.pid
```
