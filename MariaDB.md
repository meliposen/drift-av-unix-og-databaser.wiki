 # Install and setup MariaDB
```bash
#CentOS 7
sudo yum install mariadb
sudo yum install mariadb-server
```
```bash
#Ubuntu 17.10
sudo apt-get install mariadb-client mariadb-server
```
```bash
systemctl status mariadb                      # Viser status
systemctl enable mariadb
systemctl start mariadb
sudo mysqladmin --user=root password "secretpasswd"   # set mariadb-root password to "secretpasswd"
sudo mysql_secure_installation               # start "secure installation" script 
```
Når man kjører mysql_secure_installation får man disse spørsmålene (svarene gjelder for lab):
- Change the root password? [Y/n]
  - Yes
- Remove anonymous users? [Y/n]
  - yes
- Disallow root login remotely? [Y/n] 
  - no
- Remove test database and access to it? [Y/n] 
  - yes
- Reload privilege tables now? [Y/n]
  - yes

```bash
# log in as root
mysql -u root -p
```

```sql
CREATE USER 'user1'@'localhost' IDENTIFIED BY 'abc';
GRANT ALL PRIVILEGES ON *.* TO 'user1'@'localhost' WITH GRANT OPTION;
CREATE DATABASE privBase;
--show list of users
SELECT host,user,password FROM mysql.user;
--choose database to work on
USE privBase;
--find the active user
MariaDB [privBase]> SELECT USER();
--find current privileges
MariaDB [privBase]> SHOW GRANTS;
```
## editing MariaDB my.cnf file
*my.cnf hierarchy*

MariaDB will look in all of the above locations, in order, even if has already found a my.cnf file, and it's possible for more than one my.cnf file to exist. For example, you can have a my.cnf file in /etc/mysql/my.cnf with global settings for all servers, and then another my.cnf file in the user's home directory, ~/my.cnf, which will add further (or overwrite) settings specific only to that user.

```bash
sudo emacs /etc/my.cnf &
```

```
[client]
default-character-set=utf8mb4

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
log-error=/var/log/mariadb/mariadb.log
pid-file=/var/run/mariadb/mariadb.pid
# log-error=/var/log/mysql-error.log
# pid-file=/var/run/mysqld/mysqld.pid
```
