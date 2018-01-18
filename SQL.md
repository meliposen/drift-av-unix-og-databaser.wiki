```sql
CREATE USER 'user1'@'localhost' IDENTIFIED BY 'secretpasswd';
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