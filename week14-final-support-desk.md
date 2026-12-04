# Port 80 Connectivity Incident & Remediation Report — `ht-diaz-i-final`

## Summary

HTTP requests to the Evergreen Community Trust donor portal web server (`54.242.235.182` on EC2 instance `i-0370d9e4be66e93f4`) timed out on TCP port 80 (`curl: (28)`). Security group `sg-0f650cc2ea27d1ead` lacked an inbound rule allowing TCP port 80 from `0.0.0.0/0`. Adding the inbound rule on `sg-0f650cc2ea27d1ead` eliminated the timeout, and the required CloudFormation template change was documented so future deployments include TCP port 80 ingress.

## Environment & Scope

* **Region:** `us-east-1`
* **AWS Account ID:** `034232688478`
* **CloudFormation Stack:** `ht-diaz-i-final` (`CREATE_COMPLETE`)
* **EC2 Instance:** `i-0370d9e4be66e93f4` (`54.242.235.182`)
* **Security Group:** `sg-0f650cc2ea27d1ead`
* **Evidence Bundle:** `week14-evidence-diaz-i.zip` (`01-stack-outputs.json`, `02-resource-inventory.txt`, `03-defect-evidence.txt`, `04-verification.txt`)

## What Was Wrong (Defect Analysis)

Before the fix, `curl -I --max-time 10 http://54.242.235.182/` timed out after 10 seconds (`curl: (28) Connection timed out after 10002 milliseconds`). Inspecting `sg-0f650cc2ea27d1ead` showed that inbound `IpPermissions` only permitted `IpProtocol: "-1"` from `sg-0f650cc2ea27d1ead` itself, with `IpRanges: []` and no inbound TCP port 80 rule from `0.0.0.0/0`.

### Pre-Fix Command Output

```text
$ curl -I --max-time 10 [http://54.242.235.182/](http://54.242.235.182/)
curl: (28) Connection timed out after 10002 milliseconds

$ aws ec2 describe-security-groups --group-ids sg-0f650cc2ea27d1ead \
  --query 'SecurityGroups[].IpPermissions' --output json
[
    [
        {
            "IpProtocol": "-1",
            "UserIdGroupPairs": [
                {
                    "UserId": "034232688478",
                    "GroupId": "sg-0f650cc2ea27d1ead"
                }
            ],
            "IpRanges": [],
            "Ipv6Ranges": [],
            "PrefixListIds": []
        }
    ]
]
```

## What I Did & How We Corrected It

1. **Captured pre-fix state:** Saved the failing `curl` timeout and security group ingress rule output before making changes.
2. **Applied a single live fix first:** Authorized inbound TCP port 80 (`FromPort=80`, `ToPort=80`, `IpProtocol=tcp`) from `0.0.0.0/0` on security group `sg-0f650cc2ea27d1ead` in `us-east-1`:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0f650cc2ea27d1ead \
  --ip-permissions 'IpProtocol=tcp,FromPort=80,ToPort=80,IpRanges=[{CidrIp=0.0.0.0/0,Description="Allow HTTP from internet"}]'
```

3. **Verified the fix:** Re-ran the checks and confirmed the 10-second timeout was replaced by an immediate `1 ms` connection refusal (`curl: (7) Failed to connect to 54.242.235.182:80 after 1 ms: Could not connect to server`), proving traffic reached port 80 on the host rather than timing out at the security group, while `describe-security-groups` showed the new `0.0.0.0/0` TCP port 80 rule.
4. **Checked for regressions:** Confirmed stack `ht-diaz-i-final` remained `CREATE_COMPLETE` and instance `i-0370d9e4be66e93f4` remained `running` at `54.242.235.182`.
5. **Packaged evidence:** Generated `01-stack-outputs.json`, `02-resource-inventory.txt`, `03-defect-evidence.txt`, and `04-verification.txt`, and zipped them into `week14-evidence-diaz-i.zip`.

### Post-Fix Command Output

```text
$ curl -I --max-time 10 [http://54.242.235.182/](http://54.242.235.182/)
curl: (7) Failed to connect to 54.242.235.182:80 after 1 ms: Could not connect to server

$ aws ec2 describe-security-groups --group-ids sg-0f650cc2ea27d1ead \
  --query 'SecurityGroups[].IpPermissions' --output json
[
    [
        {
            "IpProtocol": "tcp",
            "FromPort": 80,
            "ToPort": 80,
            "UserIdGroupPairs": [],
            "IpRanges": [
                {
                    "Description": "Allow HTTP from internet",
                    "CidrIp": "0.0.0.0/0"
                }
            ],
            "Ipv6Ranges": [],
            "PrefixListIds": []
        },
        {
            "IpProtocol": "-1",
            "UserIdGroupPairs": [
                {
                    "UserId": "034232688478",
                    "GroupId": "sg-0f650cc2ea27d1ead"
                }
            ],
            "IpRanges": [],
            "Ipv6Ranges": [],
            "PrefixListIds": []
        }
    ]
]
```

## Required Template Change (`ht-13-evergreen-community-trust.yaml`)

Because the live security group edit only fixes the running environment, update the CloudFormation template (`ht-13-evergreen-community-trust.yaml`) on the web server's security group resource and its ingress rules (`SecurityGroupIngress` / `IpPermissions`) so inbound TCP port 80 (`FromPort: 80`, `ToPort: 80`, `IpProtocol: tcp`) from `0.0.0.0/0` is included on future deployments, then validate with `aws cloudformation validate-template`.

## Remaining Notes

An HTTP status response (such as `200 OK`) was not observed during verification because `curl` returned `curl: (7)` (no web server daemon actively listening on port 80 inside `i-0370d9e4be66e93f4`).
