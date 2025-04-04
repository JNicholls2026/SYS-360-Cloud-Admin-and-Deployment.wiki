## Step 1: Create a New Non-Default VPC

In this step, you'll use the Amazon VPC service in the Amazon VPC console to create a VPC. We will set up the following:

* Create a VPC with a /16 IPv4 CIDR block (a network with 65,536 private IP addresses).

* Attach an internet gateway to the VPC.

* Create a size /24 IPv4 subnet (a range of 256 private IP addresses) in the VPC.

* A custom route table, and associates it with your subnet, so that traffic can flow between the subnet and the internet gateway.

To create a VPC using the Your VPC menu

1. Open the Amazon VPC console from Services in the AWS Console

2. In the navigation bar, on the top-right, take note of the [AWS Region](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html) in which you'll be creating the VPC. Ensure that you continue working in the same Region for the rest of this exercise, as you cannot launch an instance into your VPC from a different Region.

3. In the navigation pane, choose VPC dashboard. From the dashboard, choose Create VPC

4. Choose VPC and More

5. On the configuration page:

   1. enter a name tag for your VPC in the Auto-Generate field;
   
   2. Select 1 Availability Zone
 
   3. Select 1 Public Subnet

   4. Select 0 Private subnets

   5. Customize the CIDR block to be a /24 (and can change second or third octet if you want

   6. leave defaults for everything else

   7. Click Create VPC

6. A status window shows the work in progress. When the work completes, choose View VPC

7. Screenshot of your new VPC:

![{CD4393CF-2408-4B77-9A14-9AB3DAD9E8CF}](https://github.com/user-attachments/assets/5dc9302f-72d8-4350-95ae-eafc7f0263fc)

## View information about your VPC

After you've created the VPC, you can view information about the subnet, the internet gateway, and the route tables. The VPC that you created has two route tables — a main route table that all VPCs have by default, and a custom route table that was created by the wizard. The custom route table is associated with your subnet, which means that the routes in that table determine how the traffic for the subnet flows. If you add a new subnet to your VPC, it uses the main route table by default.

To view information about your VPC

1. Open the Amazon VPC console

2. In the navigation pane, choose Your VPCs. Take note of the name and the ID of the VPC that you created (look in the Name and VPC ID columns). You will use this information to identify the components that are associated with your VPC.

3. In the navigation pane, choose Subnets. The console displays the subnet that was created when you created your VPC. You can identify the subnet by its name in Name column, or you can use the VPC information that you obtained in the previous step and look in the VPC column.

![{F2F60ECA-2245-4ACC-A720-8C4FF53F0023}](https://github.com/user-attachments/assets/9a4ddd92-edce-44e5-90bb-98dbe91cfbd5)

4. In the navigation pane, choose Internet Gateways. You can find the internet gateway that's attached to your VPC by looking at the VPC column, which displays the ID and the name (if applicable) of the VPC.

![{5D73BC81-9F8F-4EC0-B8D4-D9B28F653545}](https://github.com/user-attachments/assets/d4fc3ba6-2024-4f65-ac1b-ab731fcf8a0f)

5. In the navigation pane, choose Route Tables. Select the custom route table (the Main column displays No), and then choose the Routes tab to display the route information in the details pane:

* One of the rows in the table is the local route, which enables instances within the VPC to communicate. This route is present in every route table by default, and you can't remove it.

* The other row shows the route that the Amazon VPC wizard added to enable traffic destined for the internet (0.0.0.0/0) to flow from the subnet to the internet gateway.

![{0EABF9F7-0302-462C-BDCA-51CF916A2732}](https://github.com/user-attachments/assets/6f40f8a1-1734-486c-ba4f-a769c283f947)

6. Select the main route table. The main route table has a local route, but no other routes.

## Step 3: Launch an instance into your VPC

When you launch an EC2 instance into a VPC, you must specify the subnet in which to launch the instance. In this case, you'll launch an instance into the public subnet of the VPC you created. You'll use the Amazon EC2 launch wizard in the Amazon EC2 console to launch your instance.

To launch an EC2 instance into a VPC

1. Open the Amazon EC2 console

2. In the navigation bar, on the top-right, ensure that you select the same Region in which you created your VPC.

3. From the dashboard, choose Launch Instance.

4. On the Name and Tags section, you can tag your instance with a Name tag; for example Name=MyWebServer. This helps you to identify your instance in the Amazon EC2 console after you've launched it.

5. Choose a Free-tier Eligible Ubuntu 20.04 AMI.

6. On the Instance Type choose an instance type that Supports Free-Tier.

7. On the Network Settings, select the VPC that you created from the Network list, and the subnet from the Subnet list. Leave the rest of the default settings

8. Security Groups are associated with VPCs, so the one you created for other labs is not present

* Add a rule to allow inbound HTTP

* Add a rule to allow inbound SSH

9. Choose Launch instance.

10. In the Select an existing key pair or create a new key pair dialog box, you can choose an existing key pair, or create a new one. If you create a new key pair, ensure that you download the file and store it in a secure location. You'll need the contents of the private key to connect to your instance after it's launched.

11. On the confirmation page, choose View Instances to view your instance on the Instances page. Select your instance. The Private IPv4 Addresses field displays the private IP address that's assigned to your instance from the range of IP addresses in your subnet.

12. You will notice that no Public IP is assigned, so you cannot SSH into the system remotely

![{5D058F50-1AD8-4C49-BD42-7BB3CBC65B08}](https://github.com/user-attachments/assets/f56dda1c-7062-42ab-a45b-4dfe49c9e466)

## Step 4: Assign an Elastic IP address to your instance

In the previous step, you launched your instance into a public subnet — a subnet that has a route to an internet gateway. However, the instance in your subnet also needs a public IPv4 address to be able to communicate with the internet. By default, an instance in a non-default VPC is not assigned a public IPv4 address. In this step, you'll allocate an Elastic IP address to your account, and then associate it with your instance.

To allocate and assign an Elastic IP address

1. Open the Amazon VPC console

2. In the navigation pane, choose Elastic IPs.

3. Choose Allocate Elastic IP address, and then Allocate.

4. Select the Elastic IP address from the list, choose Actions, and then choose Associate Elastic IP address.

5. For Resource type, ensure that Instance is selected. Choose your instance from the Instance list. Choose Associate when you're done.

Your instance is now accessible from the internet. 

## Step 5: Configure a Web Service and Connect

1. SSH into your instance

   * Use the Elastic IP

   * You should be able to use the same key (pem file)

   * The user is "ubuntu"

2. Install Apache2

```
sudo apt-get update

sudo apt-get apache2
```

3. Start apache2 with systemctl

```
sudo systemctl start apache2

sudo systemctl status apache2
```

4. From a browser, you should be able to browse to your new server!

![{D134692B-3530-4DBB-A001-6B1B0518BBE9}](https://github.com/user-attachments/assets/8f120ed5-d1f9-4fdf-9503-4ec96c244a74)

DNS

1. Can add/update your DuckDNS account for your new server (duckdns.org)

2. It can take a bit to propagate across DNS

![{EA941233-90BB-41BB-8B58-33656B407F6F}](https://github.com/user-attachments/assets/fa4fd93b-e2e8-44de-9823-d2c353d7f0e1)