## Step 1 - Launch Instances from CLI

Launch a Windows Machine

![{838F1659-6EE0-40B6-A3AC-447B4AA98249}](https://github.com/user-attachments/assets/ca44f182-cd41-40db-ac78-5432b75439af)

Launch a Linux Machine

![{DF0BC8FB-62B2-41CC-BB60-44CB2E6DCF95}](https://github.com/user-attachments/assets/6735a549-6b95-4b89-8f93-4220ce8bb2ed)

## Step 2 - Query specific information on Instances from CLI

1. Submit Screenshot: Use the describe-instances command to just output the instance-ids  of running instances  (Hint: "instance-id" (query) and "instance-state-name" (filter)

```
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].{Instance:InstanceId}" --output text
```

![{4E11D958-242C-4823-8C70-52DF13E9D704}](https://github.com/user-attachments/assets/c3da8d24-8480-4662-83dc-a0c78f5e3b50)

2. Submit Screenshot: Use the describe-instances command to just output the instance-ids and public IP address of running instances (add query for PublicIpAddress - may need to study reference or google for syntax)

```
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].{Instance:InstanceId,PublicIpAddress:PublicIpAddress}" --output text
```

![{94E2777C-1D25-41C8-B754-D1A6AA107CFE}](https://github.com/user-attachments/assets/2e48b46d-daf1-4195-8995-ce34a1b5810d)

3. Submit Screenshot:  Use the describe-instances command to just output the instance-ids and public IP address of only Windows,  running instances (Hint "platform")

```
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" "Name=platform,Values=windows" --query "Reservations[*].Instances[*].{Instance:InstanceId,PublicIpAddress:PublicIpAddress}" --output text
```

![{C7449413-12ED-4B5D-9BE3-C9D6FDC18285}](https://github.com/user-attachments/assets/bdf24c7f-68f6-4928-b77b-948e50a05afd)

## Step 3 - Use RDP to Connect to your Windows Instance

Create New RDP Rule on Security Group:

![{9E5BA199-6F79-450A-8372-CD0CCE196C44}](https://github.com/user-attachments/assets/47a86106-b521-474f-be06-414f2cdc6015)

Download RDP Client File:

![{7EA14466-7695-4BA2-BFDB-85BE09B6DFC1}](https://github.com/user-attachments/assets/9644b23b-fdb3-4040-8bdd-10ba8b3a8cbb)

![{EE9E7EC0-60C8-4B5E-B282-71BEB49D4DBC}](https://github.com/user-attachments/assets/873c513d-69e8-48c0-a691-5c632fd081fa)

4. Submit Screenshot: Connection to instance via RDP

![{E899CA85-3EA8-4FA6-8A76-5E1E01EBF9AC}](https://github.com/user-attachments/assets/e845273a-b832-4ef6-abec-b95b8fd75d07)

## Step 4 - Terminate Instances

![{3A2572B9-A351-4BE4-B800-DBF5EC970455}](https://github.com/user-attachments/assets/56787909-a270-4ac2-ae0c-fdb462ae5af4)
