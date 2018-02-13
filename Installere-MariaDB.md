 # Install and setup MariaDB
```bash
#CentOS 7
sudo yum install mariadb
sudo yum install mariadb-server

#Ubuntu 17.10
sudo apt-get install mariadb-client mariadb-server
```
```bash
sudo systemctl status mariadb
sudo systemctl enable mariadb
sudo systemctl start mariadb
```

```bash
# set mariadb-root password to "secretpasswd"
sudo mysqladmin --user=root password "secretpasswd"
# start "secure installation" script  
sudo mysql_secure_installation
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
sudo mysql -u root -p
```

## editing MariaDB my.cnf file
*my.cnf hierarchy*

MariaDB will look in all of the above locations, in order, even if has already found a my.cnf file, and it's possible for more than one my.cnf file to exist. For example, you can have a my.cnf file in /etc/mysql/my.cnf with global settings for all servers, and then another my.cnf file in the user's home directory, ~/my.cnf, which will add further (or overwrite) settings specific only to that user.

```bash
# CentOS 7
sudo emacs /etc/my.cnf &

# Ubuntu 17.10
sudo emacs /etc/mysql/my.cnf
```

```
# CentOS 7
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

Profiling (clear history)
```
SET @@profiling = 0;
SET @@profiling_history_size = 0;
SET @@profiling_history_size = 100; 
SET @@profiling = 1;
```