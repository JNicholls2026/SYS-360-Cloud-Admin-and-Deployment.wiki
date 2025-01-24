## Step 1: Launch an instance

### To launch an instance

**OS Type (Amazon Linux):**

![{4C18A081-BDCB-459A-A498-7769F4CD3AFE}](https://github.com/user-attachments/assets/8f96b3bb-4a5d-49e5-a4d2-6888f10a46cf)

**Instance Type (t2.micro since it is the free option):**

![{7B9DAA4B-18D9-46EB-AC12-2E18CD42F025}](https://github.com/user-attachments/assets/c6802bd4-5bba-4841-b928-ad7010bc0cb3)

**KeyPair (Created in the First Lab):**

![{EBCB2533-C4B8-4A86-A81B-AC9D79FEFC8A}](https://github.com/user-attachments/assets/9cd060f6-d67e-4443-801a-0fa87485d6ed)

**Instance Summary:**

![{B9DA6E94-9B53-4F95-945F-137FFE1BA252}](https://github.com/user-attachments/assets/d8fcf56d-099a-46d1-bafc-c63747c16962)

**To Change the Security Group:**

![{D9C6222C-2294-4703-8A94-74DE368D2C31}](https://github.com/user-attachments/assets/ecef9b84-b4d7-422c-b6c3-d06c6d38c374)

![{3EDED949-3176-456C-B95C-0BEF2288FC76}](https://github.com/user-attachments/assets/2e95a7a5-01f9-4ddc-bd00-c3ea3898069b)

![{BB171083-21D8-4787-8FD7-98E2AEAD63B8}](https://github.com/user-attachments/assets/5fed11a4-e256-4876-b5c6-f2feb9f44002)

**Deliverable-1: Submit Screenshot that shows your instance running in EC2 Console**

![{E6080D9F-9806-4DCA-9819-9E8860994D75}](https://github.com/user-attachments/assets/f3f93986-4798-45c6-963a-c88bd156c50d)

## Step 2: Connect to your instance


```
cd directoryKeyFileIsLocated

ssh -i .\keyFile.pem ec2-user@publicIPv4Address
```

**Deliverable-2: Submit Screenshot showing successful connection**

![{9E992754-09C2-41F6-81F7-89181A8AB431}](https://github.com/user-attachments/assets/aefcf76f-394b-40e8-bf57-1cc13aa2ece4)

## Step 3: Clean up your instance

### To terminate your instance

Click on Instance ID:

![{E4A632EE-C1DA-489D-8777-066A997C4023}](https://github.com/user-attachments/assets/68c38ebe-2145-4669-a5a2-d7c6c9bec282)

Click Manage Instance State:

![{A2A2805F-B1AB-4412-AE2B-D5D8E984ABE8}](https://github.com/user-attachments/assets/d6495fa1-ee01-4eff-8b8b-d55966453ff7)

Click Terminate and Change State:

![{CBAAF1B4-F4CF-479C-9012-FE110EC786E8}](https://github.com/user-attachments/assets/94effd59-50f0-4c82-b744-3e0343c0dded)

Confirmation:

![{57942FB9-ECE2-40F9-B2A2-4DE7E0E7BCC6}](https://github.com/user-attachments/assets/cdd76bc5-a9a3-40e7-b2fe-981471c9d944)

**Deliverable-3: Submit Screenshot showing instance terminated in EC2 console**

![{4A0E1607-3878-4130-84A0-6D1AC912FAA3}](https://github.com/user-attachments/assets/d3ac5aa8-a77b-4b05-bc33-3e6096daa0a5)
