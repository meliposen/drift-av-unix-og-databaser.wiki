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

```sql
-- Create table
CREATE TABLE Persons (
    PersonID int,
    LastName varchar(255),
    FirstName varchar(255),
    Address varchar(255),
    City varchar(255)
);

INSERT INTO Persons (
    PersonID, 
    LastName, 
    FirstName, 
    Address, 
    City) 
    VALUES (
        '1',
        'Jensen',
        'Jens',
        'Jensegaten',
        'Jensby');

CREATE TABLE Customers (
    CustomerName varchar(255),
    ContactName varchar(255), 
    Address varchar(255), 
    City varchar(255), 
    PostalCode int, 
    Country varchar(255) );

INSERT INTO Customers (
    CustomerName, 
    ContactName, 
    Address, 
    City, 
    PostalCode, 
    Country)
    VALUES (
        'Cardinal', 
        'Tom B. Erichsen', 
        'Skagen 21', 
        'Stavanger', 
        '4006', 
        'Norway');

-- show the whole table
SELECT * FROM Persons;

-- remove the whole Persons-table
DROP TABLE Persons;

-- show tables in current DB
SHOW TABLES;

-- describe columns/fields of current DB
SHOW COLUMNS FROM Persons;
DESCRIBE Persons;

```