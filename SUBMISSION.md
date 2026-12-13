# Submission

Fork URL: https://github.com/ax-va/ironhack-devops-lab-aws-vpc-three-tier

## Files to commit

- [x] `notes.md` with your CIDR plan and the commands you used (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Show the route table of each tier (`aws ec2 describe-route-tables`). Which one has the internet gateway, which has the NAT, which has neither, and what does that mean for the data tier?

**Your answer:**

The AWS CLI command returned the following route tables:

```json
[
    [
        "clippy-rt-app",
        [
            ["10.30.0.0/16", "local", null],
            ["0.0.0.0/0", null, "nat-0ed0fb8435bd2bc6f"]
        ]
    ],
    [
        "clippy-rt-data",
        [
            ["10.30.0.0/16", "local", null]
        ]
    ],
    [
        "clippy-rt-web",
        [
            ["10.30.0.0/16", "local", null],
            ["0.0.0.0/0", "igw-00b5c6f531baf28ed", null]
        ]
    ]
]
```

- **Web tier:** has a default route to the Internet Gateway.
- **App tier:** has a default route to the NAT Gateway, 
allowing outbound internet access without direct inbound connections from the internet.
- **Data tier:** has neither an Internet Gateway nor a NAT Gateway route. It contains only the local VPC route.

This means that the data tier is isolated from direct internet access 
while retaining local routing within the VPC, subject to security group and network ACL rules.

### Q2. Paste the security groups and the network ACL of the data tier. Why do you need both? Which one is stateful and what does that mean for the return traffic?

**Your answer:**

The security group and the network ACL provide two independent layers of network security.

The security group operates at the network interface level 
and allows inbound PostgreSQL traffic on TCP port 5432 only from the `clippy-app` security group.

The network ACL operates at the subnet level 
and allows inbound TCP traffic on port 5432 only from the two app subnet CIDRs. 
Outbound TCP traffic is allowed only to these subnets on destination ports 1024-65535. 
All other traffic covered by these rules is denied.

Security groups are *stateful*, meaning that return traffic for an allowed connection 
is automatically permitted.

Network ACLs are *stateless*, meaning that return traffic must be explicitly allowed by a separate rule.

Using both mechanisms implements the principle of *Defense in Depth*. 
If the security group is accidentally configured too permissively, 
the network ACL still provides an additional layer of protection.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```console
$ ./teardown.sh
Your handle: dev-delorian (only resources tagged student=dev-delorian are touched)
deleting NAT Gateway nat-0ed0fb8435bd2bc6f (takes a minute)
released Elastic IP eipalloc-069b3b09888e24965
deleted VPC vpc-03177850041d82129
Now run ./verify-teardown.sh
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```console
$ ./verify-teardown.sh
Checking account 686699774218, region us-east-1, handle dev-delorian
PASS  no VPC tagged student=dev-delorian
PASS  no NAT Gateway tagged student=dev-delorian (it bills every hour)
PASS  no Elastic IP tagged student=dev-delorian
PASS  no internet gateway, subnet or security group tagged student=dev-delorian

TEARDOWN VERIFIED (4/4) in account 686699774218
```
