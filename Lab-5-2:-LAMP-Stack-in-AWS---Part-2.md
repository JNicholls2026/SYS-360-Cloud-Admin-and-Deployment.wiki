### PreReqs

Complete Lab 5-1

## Step 3: Secure the database server

The default installation of the MariaDB server has several features that are great for testing and development, but they should be disabled or removed for production servers. The mysql_secure_installation command walks you through the process of setting a root password and removing the insecure features from your installation. Even if you are not planning on using the MariaDB server, we recommend performing this procedure.

1. Start MariaDB

```
sudo systemctl start mariadb
```

2. Run mysql_secure_installation

```
sudo mysql_secure_installation
```

3. Start MariaDV at Boot

```
sudo systemctl enable mariadb
```

## Step 4:  Install phpMyAdmin

1. Install the Required Dependencies

```
sudo yum install php-mbstring -y
```

2. Restart Apache

```
sudo systemctl restart httpd
```

3. Restart php-fpm

```
sudo systemctl restart php-fpm
```

4. Navigate to html Directory

```
cd /var/www/html
```

5. Download phpMyAdmin with wget

```
wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
```

6. create a phpMyAdmin folder and extract the package in it

```
mkdir phpMyAdmin && tar -xvzf phpMyAdmin-latest-all-languages.tar.gz -C phpMyAdmin --strip-components 1
```

7. Delete the phpMyAdmin tarball

```
rm phpMyAdmin-latest-all-languages.tar.gz
```

8. Start MySQL if not running

```
sudo systemctl start mariadb
```

9. type the following url

```
http://my.public.dns.amazonaws.com/phpMyAdmin
```

10. login

User: root

Passwd: DB Password set up earlier