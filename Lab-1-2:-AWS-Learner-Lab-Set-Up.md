## Step 1: Create a key pair

To create your key pair

1. Navigate to the Amazon EC2 Console from the AWS Console (select EC2 from the Services pane)

2. In the navigation pane, choose Key Pairs.

3. Choose Create key pair.

4. For Name, enter a descriptive name for the key pair. Amazon EC2 associates the public key with the name that you specify as the key name. A key name can include up to 255 ASCII characters. It can’t include leading or trailing spaces.

5. For File format, choose the format in which to save the private key. To save the private key in a format that can be used with OpenSSH, choose pem. To save the private key in a format that can be used with PuTTY, choose ppk.

6. Choose Create key pair.

7. The private key file is automatically downloaded by your browser. The base file name is the name you specified as the name of your key pair, and the file name extension is determined by the file format you chose.

8. Save the private key file in a safe place.

**Important:** This is the only chance for you to save the private key file.

9. If you will use an SSH client on a macOS or Linux computer to connect to your Linux instance, use the following command to set the permissions of your private key file so that only you can read it.

```
chmod 400 my-key-pair.pem
```

**Deliverable 1:** Screenshot of your console showing a key pair was created

![{A5973D44-E426-432C-94FC-0A7FB8095E70}](https://github.com/user-attachments/assets/1c1c70c8-dad4-43a4-8a77-55e34bbbb283)

## Step 2: Create a Security Group

**Prerequisites**

You'll need the public IPv4 address of your local computer. The security group editor in the Amazon EC2 console can automatically detect the public IPv4 address for you.

Alternatively, you can use the search phrase "what is my IP address" in an Internet browser.

If you are connecting through an Internet service provider (ISP) or from behind a firewall without a static IP address, you need to find out the range of IP addresses used by client computers.

   * For our labs - you can start with using the /24 for your Public IP

   * For example, if Google "What is my IP" shows 72.232.18.56 - you can start with 72.232.18.0/24

   * If your IP is showing up as IPv6 - try some other What is My IP services to get your IPv4 address

   * It is easy to modify Security Groups later if your IP changes

### To create a security group with least privilege

1. Continue working in the Amazon EC2 console 

2. From the upper right navigation bar, make sure that the US-East 1 (N. Virgina) Region is selected. Security groups are specific to a Region, so you should select the same Region in which you created your key pair.

3. In the navigation pane, choose Security Groups.

4. Choose Create security group.

5. In the Basic details section, do the following:

   1. Enter a name for the new security group and a description. Use a name that is easy for you to remember, such as your user name, followed by _SG_, plus the Region name. For example, me_SG_uswest2.

   2. In the VPC list, select your default VPC for the Region.

6. In the Inbound rules section, create the following rules (choose Add rule for each new rule):

   * Choose HTTP from the Type list, and make sure that Source is set to Anywhere (0.0.0.0/0).

   * Choose HTTPS from the Type list, and make sure that Source is set to Anywhere (0.0.0.0/0).

   * Choose SSH from the Type list. In the Source box, choose My IP to automatically populate the field with the public IPv4 address of your local computer. Alternatively, choose Custom and specify the public IPv4 address of your network in CIDR notation using the IP network you documented above ( Format example: 203.0.113.0/24).

 

7. Choose Create security group.

**Deliverable 2:** Screenshot showing security group created

![{373AB741-69E8-419A-A07A-5ADF7E3DC60D}](https://github.com/user-attachments/assets/74592e4d-29c4-44e6-b4c7-6e443a98dcd4)
