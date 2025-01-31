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
