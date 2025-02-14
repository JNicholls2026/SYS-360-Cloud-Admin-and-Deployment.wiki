### Note: Your ~./aws/credentials file will need your current access key id, secret access key, and session token

### Download and open openssl

1. Download the OpenSSL For Windows Binaries Zip File

2. Open powershell and cd to where the file is and go into the directory under it: \bin

3. run the following to ensure openssl is working:

```
.\openssl version
```

![{6BE63CF0-9871-4B04-B5B8-5838DCB7EF89}](https://github.com/user-attachments/assets/8444cf0c-9402-4098-a676-d9678c1f0b84)

### Create a key that you can use to encrypt your files

1. Run the following:

```
.\openssl enc -aes-128-cbc -k secret -P
```

2. Save the key output to a file for the future (This is your encryption key)

### Copy a file from your computer to S3 bucket using Server-Side Encryption (SSE) with a Client key

File Used:

![image](https://github.com/user-attachments/assets/ee1de8ca-453c-44e7-a075-4f59c9e063a7)

```
aws s3 cp "Path to File" s3://jn-s3-encrypt --sse-c --sse-c-key "Key"
```

Deliverable 1 - Screenshot of terminal output  of successful CLI upload of file using your client key

![{B44BAE84-1907-4AD0-AC06-E8BBBB2F9380}](https://github.com/user-attachments/assets/f30b78c2-69ec-4b9e-9f24-daef5560f50c)

Deliverable 2 - Screenshot of terminal output  of successful CLI download of file using your client key

![{F762208E-A014-4D66-A214-1023DF8A8012}](https://github.com/user-attachments/assets/ca131234-6637-4390-95fb-e137f91b607d)
