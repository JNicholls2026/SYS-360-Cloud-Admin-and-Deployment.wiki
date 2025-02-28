## Step 1 - Create a Table

To create a new Music table using the DynamoDB console:

1. Sign in to the AWS Educate Learner Lab and launch Management Console

2. Open the DynamoDB console (you can type dynamoDB in the search bar at the top of the page)

3. In the navigation pane on the left side of the console, choose Dashboard.

4. On the right side of the console, choose Create Table.

5. Enter the table details as follows:

   * For the table name, enter "Music"

   * For the partition key, enter "Artist"

   * Enter "SongTitle" as the sort key

   * Leave Default settings selected

6. Choose Create to create the table.

![{8769D9C6-0E05-4123-A5F9-CED8FBC7CB4B}](https://github.com/user-attachments/assets/4977a4cd-55d7-431a-9648-53a2ec21ed14)

## Step 2: Write Data to the Table

1. In the navigation pane on the left side of the console, choose "Tables"

2. In the table list, choose the "Music" table.

3. Select "Explore Table Items" (at the right top)

4. In the Items returned view, choose "Create item"

5. Choose Add new attribute, and then choose Number. Name the field "Awards"

6. Repeat this process to create an AlbumTitle of type "String"

7. Enter the following values for your item:

   * For Artist, enter "No One You Know" as the value

   * For SongTitle, enter "Call Me Today"

   * For AlbumTitle, enter "Somewhat Famous"

   * For Awards, enter 1

![{6652E29D-8147-4FAE-84BC-AD96BF16E11D}](https://github.com/user-attachments/assets/dfbea852-e8b8-4d2d-8995-69a1b28b49dc)

8. Choose Create item

9. Create 7 more items and include the AlbumTitle and Awards Attiributes

   * Please create some entries by the same artist and from the same album (helpful for queries later)

   * NOTE: The values are case-sensitive, so make sure your case for AlbumTitle and Artist is consistent

10. **Submit:** Screenshot of 8 entries in table

![{13B09AE4-7011-4BF5-A8A4-BA90FB477F27}](https://github.com/user-attachments/assets/0a9c4d8f-197e-4b50-bafe-e69ea7142e16)

## Step 3: Query Data

1. Choose Query

2. For Partition key, enter <an artist in your table>, and then choose Run

3. Play around with the filters to see how they work!

4. **Submit:** Screenshot of a successful query

![{FC79E6C2-D890-41B3-B4FC-2AD5A45CCC6A}](https://github.com/user-attachments/assets/60164524-daec-46ab-84f8-9f0ee4010a58)

## Step 4: Create a Global Secondary Index

1. In the navigation pane on the left side of the console, choose Tables

2. Choose the Music table from the table list

3. Choose the Indexes tab for the Music table

4. Choose Create index

5. For the Partition key, enter AlbumTitle

6. For Index name, enter AlbumTitle-index

7. Leave the other settings on their default values and choose Create index

![{7A04A6DD-02B1-46C5-8364-43BEADF43972}](https://github.com/user-attachments/assets/2ccbea7f-b8cb-42d7-af67-a5f6e68d49d0)

8. It can take a bit for the Index to be created (check Indexes- Status- and should become "Active"

9. Once Active - you can query using that Index

10. Perform a query using that index (AlbumTitle)

11. Submit: Screenshot of successful query of AlbumTitle index)

![{AA409ADA-5D4F-490D-A701-44BC1C71B74E}](https://github.com/user-attachments/assets/21874b33-0841-4e23-98a9-4ad3a7a4c524)

## Step 5: Importing Logs and other Files into DynamoDB

1. Create a new S3 bucket with a name for this lab

2. Upload .json files to the new S3 Bucket

3. From DynamoDB - use the Import from S3 feature

   * Can browse to the bucket - should be able to select the bucket to import all files

   * Format is DynamoDB JSON and compression is NONE

![{4609DD9C-9F3D-4DE9-A667-8369D73DF234}](https://github.com/user-attachments/assets/3a95ef17-8b16-4c2e-b25e-37d11bf65ff8)

4. Name the new table

   * Use PK as the Primary Key and SK as the Sort Key (both strings)

   * Accept defaults

![{AB84A197-587F-4627-9E7F-421435DC4007}](https://github.com/user-attachments/assets/c35edd17-ad36-409a-8361-9d865a6cf31c)

5. It make take a bit to create - and you will get some validation errors

6. Once the table is active, run a query

7. Submit: Screenshot of successful query of new table

![{6D7313F7-53AA-4748-881A-0F1C61026516}](https://github.com/user-attachments/assets/be3f2d43-0885-4c73-9cf8-c64cef23b51f)

## Step 6: Troubleshooting Import

1. Follow the Validation Error in DynamoDB to get to the error logs in CloudWatch

2. Submit Screenshot: Showing the specifics of why the 2 items failed import

![{E35A0742-F9FE-471E-818D-AC2F625854B3}](https://github.com/user-attachments/assets/6959bb7e-af4f-4451-b4c9-e365371e959e)

## Step 7: Clean Up

Delete your 2 Tables from DynamoDB - and your S3 Bucket