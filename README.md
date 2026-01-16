# Moqui MySQL Setup – Assignment

## Overview  
In this project, Moqui was configured to work with a MySQL database for development purposes.


## MySQL Installation & Security  
MySQL 8.0.32 was installed and secured using the following command:

```bash
mysql_secure_installation
```

## Database Setup

A database named moqui was created with UTF-8 character set:

``` 
CREATE DATABASE moqui CHARACTER SET utf8;
 ```

UTF-8 is used so that the database can store multiple languages and special characters.

A user was created and given full access to the database:

```
CREATE USER 'moqui'@'localhost' IDENTIFIED BY '@12345abC';
GRANT ALL PRIVILEGES ON moqui.* TO 'moqui'@'localhost';
FLUSH PRIVILEGES;
```

## JDBC Driver

The MySQL Connector/J (8.0.32) driver was added inside:
```
runtime/lib/
```

This allows Moqui to connect to the MySQL database using JDBC.


## Moqui Configuration

The file runtime/conf/MoquiDevConf.xml was updated with the database details:
```
<default-property name="entity_ds_db_conf" value="mysql8"/>
<default-property name="entity_ds_host" value="127.0.0.1"/>
<default-property name="entity_ds_database" value="moqui"/>
<default-property name="entity_ds_user" value="root"/>
<default-property name="entity_ds_password" value="root"/>
```

Here, 127.0.0.1 (localhost) means the database is running on the same system.

## Data Loading

Data was loaded using:
``` ./gradlew load ```
The data was verified from the Moqui System Dashboard.

```
Conclusion
```

MySQL was successfully installed and connected to Moqui.
All required configurations were completed, and the data was loaded without any issues.





