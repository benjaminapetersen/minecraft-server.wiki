A quick script to connect to your amazon aws instance for managing. You will have to update `ec2-user` and `aws-or-duck-dns` and `ip-address-for-your-box` to actual values:

```bash
#!/bin/bash
# command to connect:               
# via public IP, but this likely changes:
#ssh -i "minecraft_aws.pem" <ec2-user>@<ip-address-for-your-box>.compute-1.amazonaws.com
# via public DNS:                   
# ssh -i "minecraft_aws_2.pem"  <ip-address-for-your-box>.compute-1.amazonaws.com
# via DuckDNS, just cuz... i guess? 
ssh -i "minecraft_aws.pem" <ec2-user>@<aws-or-duck-dns.org-if-you-use-that>
```