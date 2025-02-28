## Task 1: Create a Security Group for the RDS DB Instance

1. In the AWS Management Console, in the search box in the top left, search for and select VPC.

2. In the left navigation pane, choose Security groups.

3. Select "Create Security Group"

   * **Security group name:** DB Security Group

   * **Description:** Permit access from Web Security Group

   * **VPC:** Lab VPC

![{9B67D2EE-DBB6-4858-865A-6533566CE1A4}](https://github.com/user-attachments/assets/738fec62-6d12-4e90-aaca-3b82bcfbe3dd)

4. In the Inbound rules pane, shoose "Add rule"

5. Configure the following settings:

   * **Type:** MySQL/Aurora (3306)

   * **Source:** Place you cursor in the field to the right of Custom, type sg, and then select Web Security Group.

![{3BA00B4F-DE0C-4E21-B18E-E2304FDF1B8B}](https://github.com/user-attachments/assets/d116e261-2f01-4558-93a3-20b50b9f883d)

6. Choose "Create security group"

![{94C7CA84-F3E7-4891-BA79-959FF6B932F2}](https://github.com/user-attachments/assets/6a4566d3-5126-44ca-b9c8-b86d25ca7e39)

## Task 2: Create a DB Subnet Group

1. In the AWS Management Console, in the search box top left, search for and select RDS.

2. In the left navigation pane, choose Subnet groups.

   If the navigation pane is not visible, choose the  menu icon in the top-left corner.

3. Choose "Create DB Subnet Group" then configure:

   * **Name:** DB-Subnet-Group

   * **Description:** DB Subnet Group

   * **VPC:** Lab VPC

![{850008F5-FD0A-4C8C-98B0-32893C1B3236}](https://github.com/user-attachments/assets/36346bf4-ac12-4536-a7eb-232b5b86538f)

4. Scroll down to the Add subnets section.

5. Expand the list of values under Availability Zones and  select the first two zones: us-east-1a and us-east-1b.

6. Expand the list of values under Subnets and select the subnets associated with the CIDR ranges 10.0.1.0/24 and 10.0.3.0/24.

![{DF9B9E5B-AC61-48FE-A8BB-8E86424FE737}](https://github.com/user-attachments/assets/4a35494a-d176-4124-bd75-bb423435a670)

7. Choose "Create"

   You will use this DB subnet group when creating the database in the next task.

![{F357135D-80B8-4EEF-9973-D42B7F84965E}](https://github.com/user-attachments/assets/450a1328-50ae-4952-9b2d-c3ccf2404e7d)

## Task 3: Create an Amazon RDS DB Instance

1. In the left navigation pane, choose Databases.

2. Choose "Create database"

If you see Switch to the new database creation flow at the top of the screen, please choose it.

3. Select MySQL under Engine Options.

![{E47F9E1F-C9B8-4A08-B319-1A6A8D5CC6AB}](https://github.com/user-attachments/assets/040cbb6a-0385-479f-88d2-c830cb83922d)

4. Under Templates choose Dev/Test.

![{336CD932-F4AB-43E4-A84C-B54497CACC88}](https://github.com/user-attachments/assets/57aaebc9-539d-4b5a-b077-67ac03e86da8)

5. Under Availability and durability choose Multi-AZ DB instance.

![{CFC0D0A7-8F6D-47BA-AEBE-BAF4EC29F6F9}](https://github.com/user-attachments/assets/f8ce5546-5bf4-4114-af32-6b17313acd98)

6. Under Settings, configure:

   * **DB instance identifier:** lab-db

   * **Master username:** main

   * **Master password:** lab-password

   * **Confirm password:** lab-password

![{EF920CBF-AF53-4F28-8B69-A22845E79059}](https://github.com/user-attachments/assets/29caadb7-668f-4b1b-9baa-cadaed64bdfe)

7. Under DB instance class, configure:

   * Select Burstable classes (includes t classes).

   * Select db.t3.micro

![{B68BF5BD-8BC9-45B8-9CCF-39C0DD3E4815}](https://github.com/user-attachments/assets/5a57b9eb-b9fd-4704-b329-32f54ae48a86)

8. Under Storage, configure:

   * **Storage type:** General Purpose (SSD)

   * **Allocated storage:** 20

![{89569184-2F8E-4A30-9CAC-3F8DFAE68719}](https://github.com/user-attachments/assets/ebfccb02-845c-494f-a0e9-5fd5cf64b526)

9. Under Connectivity, configure:

   * **Virtual Private Cloud (VPC):** Lab VPC

![{F2C43B67-0DBF-4502-ABAA-F717918C49B4}](https://github.com/user-attachments/assets/96afefe6-83dc-4f21-aa49-e47dd4e97d90)

10. Under Existing VPC security groups, from the dropdown list:

   * Choose DB Security Group

   * Deselect default

![{7B08CB09-1367-4763-9862-3994F47A2872}](https://github.com/user-attachments/assets/49dabc35-c087-4fbc-ac2d-6a4338f7d82a)

11. Under Monitoring expand Additional configuration

   * Uncheck Enable Enhanced Monitoring

![{972F2457-7FBC-4EEC-BCED-F75466D07EF1}](https://github.com/user-attachments/assets/88494673-0a4e-4710-97a1-7bcca6f3dd94)

12. Under Additional configuration, configure:

   * **Initial database name: lab

   * Uncheck **Enable automatic backups**

   * Uncheck **Enable encryption**

   This will turn off backups, which is not normally recommended, but will make the database deploy faster for this lab.

![{465E7EB0-2651-41DA-8B91-D016AC55820D}](https://github.com/user-attachments/assets/7cdbce5e-6704-4bf4-a342-e2828ada7c49)

13. Choose "Create database"

If you receive an error that mentions "not authorized to perform: iam:CreateRole", make sure you unchecked Enable Enhanced monitoring in the previous step.

![{B68D759D-4F8A-4913-A310-D221B1888DB1}](https://github.com/user-attachments/assets/79342e2c-b1a2-474a-a353-d65abe4a0354)

14. Choose lab-db (choose the link itself).

![{24D2174F-11DA-41EE-B1A2-FC33ABDFD3D6}](https://github.com/user-attachments/assets/1f805d28-1f04-48aa-be9e-96f5a5b58884)

15. Wait until Info changes to Modifying or Available.

![{62274650-29DA-486D-8995-BFB7F9BE655E}](https://github.com/user-attachments/assets/c9e871d9-a6d4-45b0-bcc5-d4496d032426)

16. Scroll down to the Connectivity & security section and copy the Endpoint field.

    It will look similar to: lab-db.xxxx.us-east-1.rds.amazonaws.com.

17. Paste the Endpoint value into a text editor. You will use it later in the lab.

## Task 4: Interact with Your Database

1. To discover the WebServer IP address, choose on the  AWS Details drop down menu above these instructions. Copy the IP address value.

2. Open a new web browser tab, paste the WebServer IP address and press Enter

3. Open a new web browser tab, paste the WebServer IP address and press Enter

4. Configure the following settings:
  
   * **Endpoint:** Paste the Endpoint you copied to a text editor earlier

   * **Database:** lab

   * **Username:** main

   * **Password:** lab-password

   * Choose **Submit**