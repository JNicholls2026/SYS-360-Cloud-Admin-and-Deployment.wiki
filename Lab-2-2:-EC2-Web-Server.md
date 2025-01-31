## Step 1: Launch a Free-Tier EC2 AWS instance

OS Type (I Chose Red Hat):

![{8A88EAB4-9AF0-487B-B8F4-A408C5267CC3}](https://github.com/user-attachments/assets/77bf1757-5c87-4741-b7e4-0cd576594ad9)

Instance Type:

![{6B664CD6-9DEB-4CAB-8531-1AD9DC7C239F}](https://github.com/user-attachments/assets/cffffec8-7cf4-466e-ad50-6b86c9eaa298)

KeyPair:

![{99CCB36A-20F6-4A85-A880-37FD518D5E5B}](https://github.com/user-attachments/assets/694fdf81-ca61-4308-8383-86d04c704f47)

Security Group:

![{6BD2EEBC-143C-4A93-908A-41575CB0FD90}](https://github.com/user-attachments/assets/5b2dfa57-62e6-4810-8a5d-863ea6a133ce)

Instance Running:

![{D8DFB6FA-516D-4128-92FB-41C0AF0FD248}](https://github.com/user-attachments/assets/59121886-dba7-4255-bc93-0dd117a7226f)

## Step 2: Install a web service

### I decided on installing wordpress to challenge myself a bit

Connected to my RedHat Box:

![{3DF17F49-5AAB-4A23-9E26-354A91899665}](https://github.com/user-attachments/assets/abda0ed9-a707-4708-b6e2-9eb04381b0f2)

```
sudo yum update
```

Configure Apache:
```
sudo yum install httpd

sudo systemctl start httpd

sudo systemctl enable httpd

sudo systemctl status httpd
```

Configure SQL Server:
```
sudo yum install mariadb-server

sudo systemctl start mariadb

sudo systemctl enable mariadb

sydo systemctl status mariadb

sudo mysql_secure_installation
```

Install PHP:
```
sudo yum install php php-mysqlnd php-gd php-xml php-mbstring

sudo systemctl restart httpd
```

Install and Config Wordpress:
```
wget https://wordpress.org/latest.tar.gz

ter -xzvf latest.tar.gz

sudo cp -r wordpress/* /var/www/html/

sudo chown -R apache:apache /var/www/html/

sudo chmod -R 755 /var/www/html/
```

Config SQL DB:
```
sudo mysql -u root -p

CREATE DATABASE wordpress;
CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

SetUp Web Server:
```
cd /var/www/html/

mv wp-config-sample.php wp-config.php

sudo yum install vim

sudo vim wp-config.php
```

Replace the following:

```
define('DB_NAME', 'wordpress');
define('DB_USER', 'wordpress');
define('DB_PASSWORD', 'your_password');
```

Navigate to:

http:// publicIPAddress

**Deliverable-1: Submit screenshot of successful connection to web service from your workstation browser**

![{D08CAE02-FC4B-48D9-85E7-6F1B7675C515}](https://github.com/user-attachments/assets/268ffff4-e600-438f-a03a-98056fa77d48)

## Step 3: Create a custom homepage for your web server

![{1F4F7B25-7FED-473B-A5E6-B1C36486CFDF}](https://github.com/user-attachments/assets/4b66ae8c-3020-49ad-a215-1a56a1f45302)

**Deliverable-2: Submit screenshot of successful connection to your custom web page from lab computer browser**

![{38EF389A-086A-4C6C-B94C-33F10BD56C8E}](https://github.com/user-attachments/assets/7da214c9-691c-444a-ab0a-8238bfb8a32d)


![{8614AAC6-1B33-4F4B-9081-112CA9388E8C}](https://github.com/user-attachments/assets/11d93686-bcfa-41a0-bf9d-23a9c7dc2452)

I had to change my distro to get this part to work:

![{A1EAD021-929F-480C-98EC-EB3C9DCB9CE1}](https://github.com/user-attachments/assets/ac0d4ffe-b339-4e7d-aedc-fb327fcfa4a9)

Deliverable-3: Submit screenshot of successful ssh auth to server from your new user

![{F2662FBE-4D2A-42C5-BF4A-6B93FCD6BBB9}](https://github.com/user-attachments/assets/a381059b-4b83-4ead-b216-1fe915df0dca)
