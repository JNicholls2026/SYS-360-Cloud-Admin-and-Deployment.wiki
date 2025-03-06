## Step 1: Enable TLS on the server

A self-signed certificate is acceptable for testing but not production. If you expose your self-signed certificate to the internet, visitors to your site are greeted by security warnings.

1. Use the AWS Educate Learner Lab - and launch a free-tier EC2 Amazon Linux 2 (HVM) instance NOTE: NOT AMAZON LINUX 2023 - that will cause issues with the next lab!

2. Connect to your instance and confirm that Apache is running.

```
sudo systemctl is-enabled httpd
```

If the returned value is not "enabled," start Apache and set it to start each time the system boots.

```
sudo systemctl start httpd && sudo systemctl enable httpd
```

3. To ensure that all of your software packages are up to date, perform a quick software update on your instance. This process may take a few minutes, but it is important to make sure that you have the latest security updates and bug fixes.

-y Installs without confirmations

```
sudo yum update -y
```

4. Now that your instance is current, add TLS support by installing the Apache module "mod_ssl".

```
sudo yum install -y mod_ssl
```

Your instance now has the following files that you use to configure your secure server and create a certificate for testing:

* /etc/httpd/conf.d/ssl.conf

The configuration file for mod_ssl. It contains directives telling Apache where to find encryption keys and certificates, the TLS protocol versions to allow, and the encryption ciphers to accept.

* /etc/pki/tls/certs/make-dummy-cert

A script to generate a self-signed X.509 certificate and private key for your server host. This certificate is useful for testing that Apache is properly set up to use TLS. Because it offers no proof of identity, it should not be used in production. If used in production, it triggers warnings in Web browsers.

5. Run the script to generate a self-signed dummy certificate and key for testing.

```
cd /etc/pki/tls/certs

sudo ./make-dummy-cert localhost.crt
```

This generates a new file localhost.crt in the /etc/pki/tls/certs/ directory. The specified file name matches the default that is assigned in the SSLCertificateFile directive in /etc/httpd/conf.d/ssl.conf.

This file contains both a self-signed certificate and the certificate's private key. Apache requires the certificate and key to be in PEM format, which consists of Base64-encoded ASCII characters framed by "BEGIN" and "END" lines.

The file names and extensions are a convenience and have no effect on function. For example, you can call a certificate cert.crt, cert.pem, or any other file name, so long as the related directive in the ssl.conf file uses the same name.

6. Open the /etc/httpd/conf.d/ssl.conf file and comment out the following line, because the self-signed dummy certificate also contains the key. If you do not comment out this line before you complete the next step, the Apache service fails to start.

```
SSLCertificateKeyFile /etc/pki/tls/private/localhost.key
```

7. Restart Apache.

```
sudo systemctl restart httpd
```

Make sure that TCP port 443 is accessible on your EC2 instance via your Inbound Security Group

8. Your Apache web server should now support HTTPS (secure HTTP) over port 443. Test it by entering the IP address or fully qualified domain name of your EC2 instance into a browser URL bar with the prefix https://

Because you are connecting to a site with a self-signed, untrusted host certificate, your browser may display a series of security warnings. Override the warnings and proceed to the site.

If a page loads, it means that you have successfully configured TLS on your server. All data passing between the browser and server is now encrypted.

9. **SUBMIT: Screenshot of your site loaded in a browser - with the HTTPS and address of your server visible**


![{8030AA9C-C702-42CE-9D3A-7E167EAED562}](https://github.com/user-attachments/assets/7e97a815-ac7b-41f6-8866-e185b7d31710)

## Step 2: Test and harden your TLS Server

On the [Qualys SSL Lab Links to an external site.](https://www.ssllabs.com/ssltest/)site, enter the Public DNS  name of your server, (e.g. https://ec2-54-210-91-192.compute-1.amazonaws.com/)

After about two minutes, you receive a grade (from A to F) for your site and a detailed breakdown of the findings.

Though the overview shows that there are Trust issues as you used a self-signed certificate - the rest of the configuration is mostly sound. The detailed report may flag several potential problems, such as:

* The RC4 cipher is supported for use by certain older browsers.

* Old TLS versions are supported.

* Forward secrecy is not fully supported.

![{BA29B4B2-B6CE-4B31-9136-F43BFE0CC26F}](https://github.com/user-attachments/assets/397cde53-3722-4ca4-a75c-a87b397dfa2d)

### To correct and future-proof the TLS configuration

1. Open the configuration file /etc/httpd/conf.d/ssl.conf in a text editor and comment out the following line by entering "#" at the beginning of the line.

```
#SSLProtocol all -SSLv3
```

2. Add the following directive:

```
#SSLProtocol all -SSLv3
SSLProtocol -SSLv2 -SSLv3 -TLSv1 -TLSv1.1 +TLSv1.2
```

This directive explicitly disables SSL versions 2 and 3, as well as TLS versions 1.0 and 1.1. The server now refuses to accept encrypted connections with clients using anything except TLS 1.2. The verbose wording in the directive conveys more clearly, to a human reader, what the server is configured to do.

Disabling TLS versions 1.0 and 1.1 in this manner blocks a small percentage of outdated web browsers from accessing your site.

### To modify the list of allowed ciphers

1. In the configuration file /etc/httpd/conf.d/ssl.conf, find the section with the SSLCipherSuite directive and comment out the existing line by entering "#" at the beginning of the line.

```
#SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5
```

2. Specify explicit cipher suites and a cipher order that prioritizes forward secrecy and avoids insecure ciphers. The SSLCipherSuite directive used here is based on output from the Mozilla SSL Configuration Generator, which tailors a TLS configuration to the specific software running on your server. (For more information, see Mozilla's useful resource Security/Server Side TLS.) First determine your Apache and OpenSSL versions by using the output from the following commands.

```
yum list installed | grep httpd
```

```
yum list installed | grep openssl
```

For example, if the returned information is Apache 2.4.34 and OpenSSL 1.0.2, we enter this into the generator. If you choose the "modern" compatibility model, this creates an SSLCipherSuite directive that aggressively enforces security but still works for most browsers. If your software doesn't support the modern configuration, you can update your software or choose the "intermediate" configuration instead.

The selected ciphers have ECDHE in their names, an abbreviation for Elliptic Curve Diffie-Hellman Ephemeral . The term ephemeral indicates forward secrecy. As a by-product, these ciphers do not support RC4.

We recommend that you use an explicit list of ciphers instead of relying on defaults or terse directives whose content isn't visible.

Copy the generated directive into /etc/httpd/conf.d/ssl.conf.

(Only the SSLCipherSuite part)

Though shown here on several lines for readability, the directive must be on a single line when copied to /etc/httpd/conf.d/ssl.conf, with only a colon (no spaces) between cipher names.

3. Finally, uncomment the following line by removing the "#" at the beginning of the line.

```
#SSLHonorCipherOrder on
```

This directive forces the server to prefer high-ranking ciphers, including (in this case) those that support forward secrecy. With this directive turned on, the server tries to establish a strong secure connection before falling back to allowed ciphers with lesser security.

4. After completing both of these procedures, save the changes to /etc/httpd/conf.d/ssl.conf and restart Apache.

```
systemctl restart httpd
```

5. Test your server again on Qualys SSL Labs, you may see that some of the warnings are gone.

6. **Submit: Screenshot of your Qualys SSL Lab Report**

![{2404C958-D73F-464B-AF89-989C443F83A0}](https://github.com/user-attachments/assets/c8bdb7c5-28c0-4a5b-af2d-09e3c44c9244)
