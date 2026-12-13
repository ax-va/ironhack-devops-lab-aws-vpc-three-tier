### Round 1: The plan, on paper

| Subnet | AZ         | CIDR          | Range                     | Type     |
| ------ | ---------- | ------------- | ------------------------- | -------- |
| web-a  | us-east-1a | 10.30.1.0/24  | 10.30.1.0 - 10.30.1.255   | Public   |
| web-b  | us-east-1b | 10.30.2.0/24  | 10.30.2.0 - 10.30.2.255   | Public   |
| app-a  | us-east-1a | 10.30.11.0/24 | 10.30.11.0 - 10.30.11.255 | Private  |
| app-b  | us-east-1b | 10.30.12.0/24 | 10.30.12.0 - 10.30.12.255 | Private  |
| data-a | us-east-1a | 10.30.21.0/24 | 10.30.21.0 - 10.30.21.255 | Isolated |
| data-b | us-east-1b | 10.30.22.0/24 | 10.30.22.0 - 10.30.22.255 | Isolated |

- VPC /16: 65,536 total IP addresses
- Subnet /24: 256 total IP addresses, 251 usable (the first four and last reserved)

Think: 
Why /24 for three tiers when the VPC is a /16? 
What would you regret in two years if each subnet were a /28?

- Using /24 subnets provides 251 usable IP addresses per subnet,
leaving enough room for future growth and scaling.

- A /16 VPC also leaves plenty of address space for additional subnets in the future.

- With /28 subnets, we would have only 11 usable IP addresses per subnet. 
- As the application grows, we could run out of available IP addresses.

- Since existing AWS subnets cannot be resized, 
we would need to create larger subnets and migrate resources, 
increasing operational complexity and potentially causing downtime.

### Round 2: Build the VPC

```console
$ H=$(bash .lab/handle.sh)
echo "$H"
dev-delorian
```

#### VPC

"VPC" -> "Virtual Private Cloud" -> "Ihre VPCs" -> "VPC erstellen"

Set Up and Create.

#### IGW

"VPC" -> "Virtual Private Cloud" -> Ihre VPCs" -> "Internet-Gateways" -> "Internet-Gateway erstellen"

Set Up and Create.

"Aktionen" -> "An VPC anfügen" -> "Internet-Gateway anfügen"

#### Subnets

"VPC" -> "Virtual Private Cloud" -> "Subnetze" -> "Subnetz estellen"

Repeate "Subnetz hinzufügen"

#### Enable auto-assign public IPv4 only for "web-a" and "web-b"

"Aktionen" -> "Subnetzeinstellungen bearbeiten" -> "Automatische Zuweisung von öffentlichen IPv4-Adressen aktivieren"

#### Allocate Elastic IP

"VPC" -> "Virtual Private Cloud" -> "Elastic IPs" -> "Elastische IP-Adresse zuweisen"

#### NAT Gateway (enough only for "web-a")

"VPC" -> "Virtual Private Cloud" -> "NAT-Gateways" -> "NAT-Gateway erstellen"

#### Route Tables

"VPC" -> "Virtual Private Cloud" -> "Routing Tabellen" -> "Routing-Tabelle erstellen"

"clippy-rt-web", "clippy-rt-app", "clippy-rt-data"

#### Configure routes

"Aktionen" -> "Routen bearbeiten"

"clippy-rt-web": "0.0.0.0/0" -> "Internet-Gateway"
"clippy-rt-app": "0.0.0.0/0" -> "NAT-Gateway"

#### Subnet associations

"VPC" -> "Virtual Private Cloud" -> "Routing Tabellen" -> "Aktionen" -> "Subnetzzuordnungen bearbeiten"

One-to-Many Relationship:

- "clippy-rt-web" -> Check "web-a" and "web-b"
- "clippy-rt-app"-> Check "app-a" and "app-b"
- "clippy-rt-data" -> Check "data-a" and "data-b"

Think: The data route table has no route `to 0.0.0.0/0`. 
A database in it cannot download an update. 
How do you patch it anyway? (Think: VPC endpoints, a bastion, a managed service.)

- The database can be patched without direct internet access by using VPC endpoints 
to access an internal package repository in Amazon S3, 
or by transferring updates through a bastion host with controlled network access.

- Alternatively, a managed database service such as Amazon RDS 
can handle infrastructure patching and maintenance.

- This allows us to maintain database isolation while keeping the system up to date.

### Round 3: One security group per tier

#### Security Groups

"VPC" -> "Sicherheit" -> "Sicherheitsgruppen" -> "Sicherheitsgruppe erstellen"

Think: Security groups are *stateful*: you never write a rule for the reply. 
Say in your own words what that means for the data group, 
and why there is no inbound rule for the web tier anywhere in it.

- Security groups are stateful, which means they track connections
and automatically allow return traffic.

- When the app tier connects to the database on TCP port 5432,
the database can send a response without an additional outbound rule.

- There is no inbound rule for the web tier in clippy-data
because the web tier should communicate with the app tier,
not directly with the database.

- This enforces tier separation and the *principle of least privilege*.

### Round 4: The second lock - NACL

Defense in Depth:
- Route Table 
- NACL = Network ACL = Network Access Control List
- Security Group

NACL:
- Default NACL: Web and App Tiers
- Custom NACL: Data Tier

"VPC" -> "Netzwerk-ACLs" -> "Netzwerk-ACL erstellen"

"clippy-data"

"Aktionen" -> "Regeln für eingehenden Datenverkehr bearbeiten"

"Aktionen" -> "Regeln für ausgehenden Datenverkehr bearbeiten"

"Aktionen" -> "Subnetzzuordnungen bearbeiten"

Check: "data-a" and "data-b"

Think:
Because the ACL is stateless, the replies from the database need their own outbound rule. 
Why do the replies use ports 1024-65535 and not 5432? 
What happens to an `apt` download in the data tier now?

- The application uses a temporary client-side port called an *ephemeral port* 
when connecting to PostgreSQL on TCP port 5432.

- The database sends its response from port 5432 back to the client's ephemeral port. 
- Since network ACLs are stateless, we must explicitly allow outbound traffic 
to destination ports 1024-65535 in the app subnets.

- An `apt` download from an external repository in the data tier 
would fail for two independent reasons:

  - The data route table has no route to the internet.
  - The network ACL blocks outbound traffic to external repositories on ports 80 and 443.

- This provides defense in depth and maintains the isolation of the data tier.

### Round 5: Be the auditor

```console
$ aws ec2 describe-route-tables \
  --filters "Name=tag:student,Values=$(bash .lab/handle.sh)" \
  --query 'RouteTables[].[Tags[?Key==`Name`]|[0].Value,Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId]]'
[
    [
        "clippy-rt-app",
        [
            [
                "10.30.0.0/16",
                "local",
                null
            ],
            [
                "0.0.0.0/0",
                null,
                "nat-0ed0fb8435bd2bc6f"
            ]
        ]
    ],
    [
        "clippy-rt-data",
        [
            [
                "10.30.0.0/16",
                "local",
                null
            ]
        ]
    ],
    [
        "clippy-rt-web",
        [
            [
                "10.30.0.0/16",
                "local",
                null
            ],
            [
                "0.0.0.0/0",
                "igw-00b5c6f531baf28ed",
                null
            ]
        ]
    ]
]
```

```console
$ aws ec2 describe-network-acls \
  --filters "Name=tag:student,Values=$(bash .lab/handle.sh)" \
  --no-cli-pager
{
    "NetworkAcls": [
        {
            "Associations": [
                {
                    "NetworkAclAssociationId": "aclassoc-06bfb32dab5635eb3",
                    "NetworkAclId": "acl-0a43a760ffd315af6",
                    "SubnetId": "subnet-0481897bc9aa492f5"
                },
                {
                    "NetworkAclAssociationId": "aclassoc-04b59c2680de3c212",
                    "NetworkAclId": "acl-0a43a760ffd315af6",
                    "SubnetId": "subnet-0b73b611a45c9afdf"
                }
            ],
            "Entries": [
                {
                    "CidrBlock": "10.30.11.0/24",
                    "Egress": true,
                    "PortRange": {
                        "From": 1024,
                        "To": 65535
                    },
                    "Protocol": "6",
                    "RuleAction": "allow",
                    "RuleNumber": 100
                },
                {
                    "CidrBlock": "10.30.12.0/24",
                    "Egress": true,
                    "PortRange": {
                        "From": 1024,
                        "To": 65535
                    },
                    "Protocol": "6",
                    "RuleAction": "allow",
                    "RuleNumber": 110
                },
                {
                    "CidrBlock": "0.0.0.0/0",
                    "Egress": true,
                    "Protocol": "-1",
                    "RuleAction": "deny",
                    "RuleNumber": 32767
                },
                {
                    "CidrBlock": "10.30.11.0/24",
                    "Egress": false,
                    "PortRange": {
                        "From": 5432,
                        "To": 5432
                    },
                    "Protocol": "6",
                    "RuleAction": "allow",
                    "RuleNumber": 100
                },
                {
                    "CidrBlock": "10.30.12.0/24",
                    "Egress": false,
                    "PortRange": {
                        "From": 5432,
                        "To": 5432
                    },
                    "Protocol": "6",
                    "RuleAction": "allow",
                    "RuleNumber": 110
                },
                {
                    "CidrBlock": "0.0.0.0/0",
                    "Egress": false,
                    "Protocol": "-1",
                    "RuleAction": "deny",
                    "RuleNumber": 32767
                }
            ],
            "IsDefault": false,
            "NetworkAclId": "acl-0a43a760ffd315af6",
            "Tags": [
                {
                    "Key": "student",
                    "Value": "dev-delorian"
                },
                {
                    "Key": "lab",
                    "Value": "aws-vpc-three-tier"
                },
                {
                    "Key": "Name",
                    "Value": "clippy-data"
                }
            ],
            "VpcId": "vpc-03177850041d82129",
            "OwnerId": "686699774218"
        }
    ]
}
```


Can a host in the data subnets reach the internet?

- No. The AWS CLI output provides two independent pieces of evidence:

  1. Route Table:
    - The `clippy-rt-data` route table contains only the local route (10.30.0.0/16). 
    - There is no default route (0.0.0.0/0) to an Internet Gateway or a NAT Gateway.

  2. Network ACL:
    - The `clippy-data` network ACL allows outbound TCP traffic 
    only to the two app subnet CIDRs (10.30.11.0/24 and 10.30.12.0/24) 
    on destination ports 1024-65535. 
    - All other outbound traffic is denied by rule 32767.

- Even if an internet route were accidentally added,
the network ACL would still block direct internet access.

- This demonstrates the principle of Defense in Depth.

### Round 6

```console
$ ./verify.sh
PASS  no AWS keys in the repository
Your handle: dev-delorian (the checks look only at resources tagged student=dev-delorian)
== The VPC and its six subnets ==
PASS  exactly one VPC tagged lab=aws-vpc-three-tier and student=dev-delorian, a /16 in private address space
PASS  six subnets, two per tier, tagged Tier = web, app, data
PASS  each tier spans two different availability zones
PASS  subnets are /24 to /26, inside the VPC and do not overlap
PASS  only the web subnets give servers a public IP automatically
== Routes: who can reach the internet ==
PASS  web subnets: 0.0.0.0/0 goes to an internet gateway
PASS  app subnets: 0.0.0.0/0 goes to a NAT Gateway (out, not in)
PASS  data subnets: NO default route at all (no internet gateway, no NAT: not in either direction)
PASS  a NAT Gateway is available and sits in a WEB (public) subnet
PASS  the NAT Gateway and its Elastic IP are tagged student=dev-delorian (the teardown finds them by that tag)
PASS  an internet gateway is attached
== Security groups: each tier trusts only the one in front of it ==
PASS  security groups clippy-web, clippy-app and clippy-data exist in your VPC
PASS  clippy-web: 80 and 443 from anywhere, nothing else
PASS  clippy-app: port 8000 from the clippy-web group only
PASS  clippy-data: port 5432 from the clippy-app group only
== The network ACL on the data subnets (the second lock) ==
PASS  a custom network ACL is associated with BOTH data subnets
PASS  inbound: TCP 5432 allowed from each app subnet, nothing else allowed
PASS  outbound: the replies (ephemeral ports 1024-65535) allowed to the app subnets only
PASS  no rule allows 0.0.0.0/0 on that ACL

ALL CHECKS PASSED (20/20)
```

### Teardown

```console
$ ./teardown.sh
Your handle: dev-delorian (only resources tagged student=dev-delorian are touched)
deleting NAT Gateway nat-0ed0fb8435bd2bc6f (takes a minute)
released Elastic IP eipalloc-069b3b09888e24965
deleted VPC vpc-03177850041d82129
Now run ./verify-teardown.sh
```

```console
$ ./verify-teardown.sh
Checking account 686699774218, region us-east-1, handle dev-delorian
PASS  no VPC tagged student=dev-delorian
PASS  no NAT Gateway tagged student=dev-delorian (it bills every hour)
PASS  no Elastic IP tagged student=dev-delorian
PASS  no internet gateway, subnet or security group tagged student=dev-delorian

TEARDOWN VERIFIED (4/4) in account 686699774218
```



















