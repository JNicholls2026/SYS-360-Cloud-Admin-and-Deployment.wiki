## Step 1 - Acquire a Sub-Domain to use for your server  (using DuckDNS)

Let's Encrypt requires a server to have a hostname using a Fully-Qualified-Domain-Name to issue a certificate.  To that end, you will need to register a sub-domain that you can use for the lab.

DuckDNS is a service that allows you to register domains for free!

1. From AWS Console - record the public IP address of your running instance

2. Go to duckdns.org and create an account

3. Add a new subdomain (you can create up to 5)

   * I used jn-sys360.duckdns.org

4. Add the IP address of your EC2 server to the subdomain record

5. Use nslookup or dig to test  it should propagate quick and your DNS record should now work on the Internet!

## Step 2 - Use Certbot to acquire a certificate for your server

### Prepare to install

1. Download the Extra Packages for Enterprise Linux (EPEL) 7 repository packages. These are required to supply dependencies needed by Certbot.

   1. Navigate to your home directory (/home/ec2-user). Download EPEL with the following command.

```
sudo wget -r --no-parent -A 'epel-release-*.rpm' https://archives.fedoraproject.org/pub/archive/epel/7/x86_64/Packages/e/
```

   2. Install the repository packages as shown in the following command.

```
sudo rpm -Uvh archives.fedoraproject.org/pub/archive/epel/7/x86_64/Packages/e/epel-release-*.rpm
```

   3. Enable EPEL as shown in the following command.

```
sudo yum-config-manager --enable epel* 
```

   You can confirm that EPEL is enabled with the following command.

```
sudo yum repolist all
```

2. Edit the main Apache configuration file, /etc/httpd/conf/httpd.conf. Locate the "Listen 80" directive and add the following lines after it, replacing the example domain names with the actual subdomain record from you DuckDNS registration.

```
<VirtualHost *:80>
    DocumentRoot "/var/www/html"
    ServerName "example.com" 
ServerAlias "example.com" 
</VirtualHost>
```

Save the file and restart Apache

```
sudo systemctl restart httpd
```

### Install and run Certbot

1. Install Certbot packages and dependencies using the following command.

```
sudo yum install -y certbot python2-certbot-apache
```

2. Run Certbot

```
sudo certbot
```

3. At the prompt "Enter email address (used for urgent renewal and security notices)," enter a contact address and press Enter.

4. Agree to the Let's Encrypt Terms of Service at the prompt. Enter "Y" and press Enter to proceed.

5. At the authorization for EFF to put you on their mailing list, enter "Y" or "N" and press Enter.

6. Certbot displays the Common Name and Subject Alternative Name (SAN) that you provided in the VirtualHost block.

Leave the input blank and press Enter.

7. Certbot will display

```
Congratulations! You have successfully enabled https://example.com and
https://www.example.com

You should test your configuration at:
https://www.ssllabs.com/ssltest/analyze.html?d=example.com
https://www.ssllabs.com/ssltest/analyze.html?d=www.example.com
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -  
IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/fp-sys360.duckdns.org/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/fp-sys360.duckdns.org/privkey.pem
   Your certificate will expire on 2025-05-29. To obtain a new or
   tweaked version of this certificate in the future, simply run
   certbot again with the "certonly" option. To non-interactively
   renew *all* of your certificates, run "certbot renew"
```

8. Copy the configurations at httpd-le-ssl.conf to conf.d/ssl.conf

9. You should now be able to reach your website at https://www.your-duckdns-name from any browser with no certificate warnings or error.

**SUBMIT: Screenshot showing your web browser with you encrypted (https/lock visible) and hostname in address bar**

![{F08B6E43-BF1A-40E2-9539-9C53E2F6DA07}](https://github.com/user-attachments/assets/9bd37fef-0aec-4482-8fb1-fe35ba88ca83)