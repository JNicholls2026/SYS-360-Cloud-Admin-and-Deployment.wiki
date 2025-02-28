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

8. Choose Create item

9. Create 7 more items and include the AlbumTitle and Awards Attiributes

   * Please create some entries by the same artist and from the same album (helpful for queries later)

   * NOTE: The values are case-sensitive, so make sure your case for AlbumTitle and Artist is consistent

10. **Submit:** Screenshot of 8 entries in table

## Step 3: Query Data

1. Choose Query

2. For Partition key, enter <an artist in your table>, and then choose Run

3. Play around with the filters to see how they work!

4. **Submit:** Screenshot of a successful query

## Step 4: Create a Global Secondary Index

1. In the navigation pane on the left side of the console, choose Tables

2. Choose the Music table from the table list

3. Choose the Indexes tab for the Music table

4. Choose Create index

5. For the Partition key, enter AlbumTitle

6. For Index name, enter AlbumTitle-index

7. Leave the other settings on their default values and choose Create index

8. It can take a bit for the Index to be created (check Indexes- Status- and should become "Active"

9. Once Active - you can query using that Index

10. Perform a query using that index (AlbumTitle)

11. Submit: Screenshot of successful query of AlbumTitle index)

## Step 5: Importing Logs and other Files into DynamoDB

1. Create a new S3 bucket with a name for this lab

2. Upload .json files to the new S3 Bucket

3. From DynamoDB - use the Import from S3 feature

   * Can browse to the bucket - should be able to select the bucket to import all files

   * Format is DynamoDB JSON and compression is NONE

4. Name the new table

   * Use PK as the Primary Key and SK as the Sort Key (both strings)

   * Accept defaults

5. It make take a bit to create - and you will get some validation errors

6. Once the table is active, run a query

7. Submit: Screenshot of successful query of new table

## Step 6: Troubleshooting Import

1. Follow the Validation Error in DynamoDB to get to the error logs in CloudWatch

2. Submit Screenshot: Showing the specifics of why the 2 items failed import

## Step 7: Clean Up

Delete your 2 Tables from DynamoDB - and your S3 Bucket