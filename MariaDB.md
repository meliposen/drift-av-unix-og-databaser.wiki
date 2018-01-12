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


