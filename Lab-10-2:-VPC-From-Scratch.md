## Objective

1. Learn how to build Public and Private subnets from scratch.

2. The VPC wizard will not be used. Every component required to build public and private subnets will be created and configured manually.

3. This will give an in-depth understanding of internal components of VPCs and subnets.

4. This lab walks you through AWS Virtual Private Cloud (VPC) creation from scratch.

5. In this lab, we will create a VPC without using VPC Wizard. We will create our own public and private subnets. Along with that, we will be configuring Route tables.

## Step 1: Create VPC

1. Click on VPC (under Networking & Content Delivery section) or you can also search for VPC.

2. Click on Your VPCs from the left menu.

3. Click on Create VPC.

* Name tag: testVPC

* IPv4 CIDR block: 10.0.0.0/16

* IPv6 CIDR block: No need to change this, make sure No IPv6 CIDR Block is checked.

* Tenancy: No need to change this, make sure Default is selected.

4. Now click on Create VPC.

5. Once VPC is created, click on Your VPCs.

## Step 2: Create Subnet

In this lab, we will create one public subnet and a private subnet in us-east-1a and us-east-1b Availability Zones

1. For the Public Subnet, click on Subnets from the left menu and click on Create subnet.

   * VPC: Select testVPC from the list you created earlier.

   * Name tag: PublicSubnet

   * Availability Zone: Select us-east-1a

   * IPv4 CIDR block: Enter the range 10.0.1.0/24

2. Click on Create subnet.

3. For the Private Subnet, click on Subnets from the left menu and click on Create subnet.

   * VPC: Select testVPC from the list you created earlier.

   * Name tag: PrivateSubnet

   * Availability Zone: Select us-east-1b

   * IPv4 CIDR block: Enter the range 10.0.2.0/24

4. Click on Create subnet.

## Step 3: Create and configure Internet Gateway

1. Click on Internet Gateways from the left menu and click on Create internet gateway.

* Name Tag : IGW.

2. Click on Create internet gateway.

3. Select the Internet gateway you created from the list

* Click on Actions.

* Click on Attach to VPC.

* Select test which you created from the list and click on Attach internet gateway.

## Step 4: Create Route Tables

1. Go to Route Tables from the left menu and click on Create route table.

* Name Tag: PublicRouteTable.
* VPC: Select testVPC from the list.

2. Click on Create.

3. Repeat the same steps to create a route table for the RDS database tier (Private Subnet).

* Name Tag: PrivateRouteTable.

* VPC: Select testVPC from the list.

4. Click on Create

## Step 5: Associate the public subnet to the public route table.

1. Click on PublicRouteTable id and go to the Subnet Associations tab.

2. Click on Edit subnet associations.

3. Select PublicSubnet from the list.

4. Click on Save associations.

## Step 6: Associate the private subnet to the private route table.

1. Click on PrivateRouteTable Id and go to the Subnet Associations tab.

2. Click on Edit subnet associations.

3. Select PrivateSubnet from the list.

4. Click on Save associations

**Make sure not to associate any subnets with the Main Route Table.**

5. PublicRouteTable: Add a route to allow Internet traffic to the VPC.

* Select PublicRouteTable from the list.

* Go to Routes tab, click on Edit routes

* Destination: 0.0.0.0/0

* Target: Select Internet Gateway from the dropdown menu to select IGW.

6. Click on Save changes.

## Step 7: EC2 Instances

Now that your VPC and Subnets are created, you can test them with some EC2 instances:

1. Launch 2 Free-Tier EC2 instances

   * One on Public Subnet

      * For this instance - make sure to "enable" auto assign Public IP

   * One on Private Subnet

      * For this instance - leave auto-assign IP as disabled

   * Make sure to assign your new VPC and subnets when configuring

2. SSH into your Public Instance with your private key

   * Then, use scp to copy your aws ssh key to the Public instance

   * You should then be able to SSH from the Public Instance to the Private Instance

3. The Private Instance should be able to ping the Public Instance but not the Internet

4. The Public Instance should be able to ping Private Instance and the Internet

## Submissions

1. New VPC Details

![{A16C7EA9-FA53-4022-8859-BF4800B47A5E}](https://github.com/user-attachments/assets/b53daf3c-a650-4a51-b44a-144c31a23f9c)

2. New Subnet Details

![{D3F0767C-7EF2-457E-8FAC-E0209726746F}](https://github.com/user-attachments/assets/54754b3b-57e8-4ab7-b220-ed8f34a85574)

3. New Routing Table Details

![{1D6E91B5-89C4-4E0B-B710-F510D8A5B2E7}](https://github.com/user-attachments/assets/b6093fc3-d80d-4ca8-9175-b3d8771dbcb0)

4. Pings from Private Instance (success to Public, Fail to Internet)

![{F8874D22-FDB6-4307-AA2C-B39C5B02FE7D}](https://github.com/user-attachments/assets/0bef00ca-0242-4407-b15e-69f0fcecfc14)

5. Pings from Public Instance (success to Private, Success to Internet)

![{411E4BDF-9FCA-4633-BAD7-357124B40C42}](https://github.com/user-attachments/assets/cb65021c-3df3-4f7a-ae7d-ab4ee4c3a5d4)
