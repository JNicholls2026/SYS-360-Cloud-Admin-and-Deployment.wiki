## Step 1: Prepare the LAMP Server

### Prereqs:

Launch a free tier of Amazon Linux 2 (Make sure it is 2)

![{6F59E7AB-C35A-4511-9DAF-8D883278DD0A}](https://github.com/user-attachments/assets/97699d38-a6b8-4e18-ab6f-93001d2cab82)

Access via ssh

![{CE25204D-46C7-4AEF-BD06-D5AE5820F6FF}](https://github.com/user-attachments/assets/e93ee904-3e82-4641-8c75-6c3adaf04780)

### Prepare the LAMP Server

1. update packages:

```
sudo yum update -y
```

2. Install the latest versions of sql and PHP

```
sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2
```

3. Install apache and mariadb

```
sudo yum install -y httpd mariadb-server
```

4. Start Apache

```
sudo systemctl start httpd
```

5. Start Apache on Boot

```
sudo systemctl enable httpd
```

6. Check Apache is Enabled

```
sudo systemctl is-enabled httpd
```

7. Allow user to manipulate the www directory

```
sudo usermod -aG apache ec2-user
```

8. log out then confirm addition to apache group

```
groups
```

![{B5445AC8-9D67-4622-A90A-F4BDFBBB3F71}](https://github.com/user-attachments/assets/08b0731e-249b-4575-98f7-93343c411d8f)

9. Change ownership of /var/www to the apache group

```
sudo chown -R ec2-user:apache /var/www
```

10. Add group write permissions and to set the group ID on future subdirectories

```
sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;

find /var/www -type f -exec sudo chmod 0664 {} \;
```

## Step 2: Test your LAMP server

1. Create a php file in the html directory

```
echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php
```

If you get a "Permission denied" error when trying to run this command, try logging out and logging back in again to pick up the proper group permissions that you configured in Step 1.

2. travel to that directory in the web browser

![{039EFE57-4F38-4647-9FFC-9ADE6D156363}](https://github.com/user-attachments/assets/42ddb37d-7407-4f70-bd92-c2b71ff674a6)

3. verify all packages were installed

```
sudo yum list installed httpd mariadb-server php-mysqlnd
```

![{6CCD4EB6-0FE3-474C-9BD1-166E495552E6}](https://github.com/user-attachments/assets/5e542b04-e0a0-4813-b810-6844bf1cb303)


4. Delete the phpinfo.php file for security concerns

![{243FFC53-7CCF-452A-A123-3C2CE430CF5E}](https://github.com/user-attachments/assets/f3d5d6b0-ff8d-439a-b4fd-9e2a0ffe3dd8)
