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

   * **VPC: Lab VPC

4. Scroll down to the Add subnets section.

5. Expand the list of values under Availability Zones and  select the first two zones: us-east-1a and us-east-1b.

6. Expand the list of values under Subnets and select the subnets associated with the CIDR ranges 10.0.1.0/24 and 10.0.3.0/24.

      Expand the list of values under Subnets and select the subnets associated with the CIDR ranges 10.0.1.0/24 and 10.0.3.0/24.

7. Choose "Create"

      You will use this DB subnet group when creating the database in the next task.