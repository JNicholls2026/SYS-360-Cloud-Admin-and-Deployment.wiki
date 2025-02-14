## Step 1 - Create an S3 Bucket

An easy way to think of object storage service like S3, is to compare it to Google Drive, Dropbox, OneDrive...

Create Bucket:

Encryption: SSE-S3

Everything Else is Default

**Make Sure to Name it Something Simple**

![{E25F2D06-948E-4DA1-80E2-747779D669D6}](https://github.com/user-attachments/assets/46bc8710-a1c7-458c-b52f-6dc949201330)

New Bucket:

![{530E4DDA-3F70-48E9-AAAB-333A962E5897}](https://github.com/user-attachments/assets/39cfc924-e2c2-4c13-9324-01f5f8da24d9)

We will now upload a file to test

The file I used:

![{BD982F5C-2624-4F57-80C5-E6987FF7D67F}](https://github.com/user-attachments/assets/6a24bfab-8391-4c06-acdd-5b72432b2dc9)

Deliverable 1 - Submit screenshot of your S3 bucket with a file stored in it

![{B0E3A765-C7B5-43BE-96F7-6C75CE561E44}](https://github.com/user-attachments/assets/f82a2f4b-cd7d-4fb4-a598-c8f216e88a3c)

## Step 2 - Create a Customer Managed Key in KMS

Create Key Management Service Key

symmetric key

then all default

simple name once again:

![{E7508E35-1046-47FF-ADA6-F400E36737C1}](https://github.com/user-attachments/assets/57df1f22-5e2d-4d18-bc23-2d1236ba07ea)

add the following roles (all on the second page)

* vocareum

* voclabs

* vacareum-eventbridge

add the following permissions

* vocareum

* voclabs

* vacareum-eventbridge

Click finish

Key:

![{BEADEC08-A902-4F77-80E3-904F218135E5}](https://github.com/user-attachments/assets/a09954f1-a37c-4003-b2a5-159b49408130)

Deliverable 2 - Submit screenshot of your KMS key listed in the console

![{C30AF8D8-3ECE-49C3-95A0-56AFEA7BF4C4}](https://github.com/user-attachments/assets/fa8b0b4e-9515-44c0-9253-c01bae2c1554)

## Step 3 - Use native S3 SSE  (S3 Master Key) to protect a file in S3 Bucket

Click Upload to add a file to your S3 Bucket

* Expand Properties (review the Storage Class if you are interested as they are covered on CCP exam!)

https://aws.amazon.com/s3/storage-classes/

* Select "Specify and encryption key"
   
   * Override bucket settings

   * Select SSE-S3 (this uses AWS's managed key)

Deliverable 3 - Submit: Screenshot showing properties of a file in your S3 bucket that is encrypted with S3 Master Key

![{7732A980-A31E-4F23-B162-0F8AF242AD83}](https://github.com/user-attachments/assets/e965cbdb-e572-431f-abc1-f66db8eb953e)

## Step 4 - Use native AWS KMS SSE  (KMS Master Key) to protect a file in S3 Bucket

Using the mostly the same process as above - upload another file to your S3 Bucket, but this time  protect it using the AWS KMS Master Key you created in Step 2

Second Image Used:

![{9412A915-A9AE-48D1-B787-78D62A5CB84A}](https://github.com/user-attachments/assets/52ab3e2b-7561-49b3-9950-e1e418066154)

Created Key Being Used:

![{9ABEE5D9-550A-4CC8-A46B-A36BDBEFAA15}](https://github.com/user-attachments/assets/e9906afc-6518-49f9-872f-627442d3f8ee)

File Uploaded:

![{AB6625FE-A52D-4A91-B81B-8F1D44D75A5D}](https://github.com/user-attachments/assets/612e603c-4b54-4c63-b020-2aed44ef1bd0)

Deliverable 4 - Submit: Screenshot showing properties of a file in your S3 bucket that is encrypted with your AWS KMS key

![{CB6FF090-8736-42F4-AF5F-03283EFE38E0}](https://github.com/user-attachments/assets/19f8cf9a-480d-4d7c-9f82-28abf7383a65)

### NOTE:  You will continue using the same S3 bucket in the next lab.