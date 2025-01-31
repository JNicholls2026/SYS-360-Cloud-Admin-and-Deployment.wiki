## Step 1 - Install AWS CLI

Run the AWS CLI Installer:

```
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

![{DFCC4AC4-C90A-4E8A-84AB-B75ECF78651C}](https://github.com/user-attachments/assets/8a0c8ed7-f072-423f-bc8a-91703ee32ce3)

Check version in windows:

```
Get-WmiObject -Class Win32_Product | Where-Object {$_.Name -like "*aws*"} | Select-Object Name, Version
```

Deliverable 1:

![{E645FE2A-82AB-454A-8845-F4D17DCF6BC6}](https://github.com/user-attachments/assets/c5e57ee3-fedb-473a-b1f5-16d2f38297cd)

## Step 2 - Configure AWS CLI

![{EB716C2E-AEC4-49BB-85CD-DEB3D3A459D3}](https://github.com/user-attachments/assets/80d4398e-428d-4b19-b795-fc88b38a9073)

Then Click "AWS CLI - Show

Create the needed files:

```
New-Item -Path "c:\Users\james.nicholls" -Name ".aws" -ItemType Directory

New-Item -Path "C:\Users\james.nicholls\.aws\credentials" -ItemType File

New-Item -Path "C:\Users\james.nicholls\.aws\config" -ItemType File
```

## Step 3 - Launch an AWS Instance

To use the CLI, you will need some info regarding your AWS configuration.  Notably:

The name of your Key Pair

The name of your Security Group

The identifier of the AMI (image) that you want to launch

Deliverable 2:

```
aws ec2 run-instances --image-id ami-0c614dee691cbbf37 --count 1 --instance-type t2.micro --key-name JNichollsKeyPair --security-groups JNicholls_SG_useast --region us-east-1
```

![{E0CAD13E-B00A-4FE4-9BB4-A2A085F49461}](https://github.com/user-attachments/assets/94b4d597-bfa6-4366-9680-79910035d00d)

## Step 4 - Connect to Instance

```
aws ec2 describe-instances
```

## Step 5 - Terminate Your Instance

```
aws ec2 terminate-instances --instance-ids i-0008326a73ef874ab
```

![{B6689C89-69E8-4545-8AB6-EF31E8C0B938}](https://github.com/user-attachments/assets/728c9e64-1712-48f6-ad63-b593f4b34dd5)
