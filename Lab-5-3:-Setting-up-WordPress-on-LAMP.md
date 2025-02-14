### PreReqs

Complete Lab 5-3

## Step 5: Install WordPress

### Download WordPress and Set Up Database

1. Download Newest WordPress Install with wget

```
wget https://wordpress.org/latest.tar.gz
```

2. Unzip and Unarchive the Install Package

```
tar -xzf latest.tar.gz
```

3. Start Database Server

```
sudo systemctl start mariadb
```

4. login

User: root

Passwd: Password previously chosen

```
mysql -u root -p
```

5. Create a User and Password

This is used for wordpress to communicate with your SQL Server

```
CREATE USER 'wordpress-user'@'localhost' IDENTIFIED BY 'your_strong_password';
```

6. Create Database

```
CREATE DATABASE `wordpress-db`;
```

7. Grant Full Privileges to your Database to WordPress

```
GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "wordpress-user"@"localhost";
```

8. Flush the DB Privs to pick up all changes

```
FLUSH PRIVILEGES;
```

9. Exit mysql

```
exit
```

### Create and edit the wp-config.php file

1. Copy the wp-config-sample.php file to a file called wp-config.php. This creates a new configuration file and keeps the original sample file intact as a backup.

```
cp wordpress/wp-config-sample.php wordpress/wp-config.php
```

2. Edit the wp-config.php file with your favorite text editor (such as nano or vim) and enter values for your installation. If you do not have a favorite text editor, use vim. Vim is best.

```
vim wordpress/wp-config.php
``` 

   * Find the line that defines DB_NAME and change database_name_here to the database name that you created in Step 4 of To create a database user and database for your WordPress installation.

```
define('DB_NAME', 'wordpress-db');
```

   * Find the line that defines DB_USER and change username_here to the database user that you created in Step 3 of To create a database user and database for your WordPress installation.

```
define('DB_USER', 'wordpress-user');
```

   * Find the line that defines DB_PASSWORD and change password_here to the strong password that you created in Step 3 of To create a database user and database for your WordPress installation.

```
define('DB_PASSWORD', 'your_strong_password');
```

   * Find the section called Authentication Unique Keys and Salts. These KEY and SALT values provide a layer of encryption to the browser cookies that WordPress users store on their local machines. Basically, adding long, random values here makes your site more secure. You can create unique values by visiting [https://api.wordpress.org/secret-key/1.1/salt/Links to an external site.](https://api.wordpress.org/secret-key/1.1/salt/)[ Links to an external site.](https://api.wordpress.org/secret-key/1.1/salt/)to randomly generate a set of key values that you can copy and paste into your wp-config.php file. To paste text into a PuTTY terminal, place the cursor where you want to paste the text and right-click your mouse inside the PuTTY terminal.

   * Save the file with : then wq
