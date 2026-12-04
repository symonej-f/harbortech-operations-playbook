# Incident & Remediation Playbook: Summit Manufacturing (`TKT-2026-1402`)

**Course:** IT-4560 — Introduction to Virtualization (Week 14 Ticket Simulation)  
**Client:** Summit Manufacturing  
**Ticket ID:** `TKT-2026-1402`  
**Cloud Provider / Region:** AWS (`us-east-1`)  
**CloudFormation Stack:** `ht-jones-f`  
**Status:** Resolved & Verified

---

## 1. Executive Summary

Summit Manufacturing reported that their newly deployed web dashboard was unreachable over the internet despite the EC2 web server running in a public subnet with an assigned public IPv4 address. 

Through AWS CLI network inspection, I isolated the root cause to a **missing subnet route table association** between `PublicSubnet` (`subnet-002e19c1d7e154601`) and `PublicRouteTable` (`rtb-04abdb0597fdb66e0`). Because the subnet defaulted to the VPC's main route table (which lacked an Internet Gateway route), inbound and outbound external HTTP traffic timed out. I remediated the live environment by associating `PublicSubnet` with `PublicRouteTable`, verified external connectivity (`HTTP/1.1 200 OK`), documented the required CloudFormation template fix (`AWS::EC2::SubnetRouteTableAssociation`), packaged the audit evidence bundle, and safely decommissioned the lab stack.

---

## 2. Environment & Resource Inventory

| Logical Resource | Resource Type | Physical ID / Identifier | Notes |
| :--- | :--- | :--- | :--- |
| **CloudFormation Stack** | `AWS::CloudFormation::Stack` | `ht-jones-f` | Deployed in `us-east-1` (`Account: 179619596501`) |
| **VPC** | `AWS::EC2::VPC` | `vpc-0135cdb60df0c6696` | CIDR `10.60.0.0/16` |
| **Public Subnet** | `AWS::EC2::Subnet` | `subnet-002e19c1d7e154601` | Hosted the client web server |
| **Public Route Table** | `AWS::EC2::RouteTable` | `rtb-04abdb0597fdb66e0` | Contained `0.0.0.0/0` route to IGW, but `Subnets: []` |
| **Internet Gateway** | `AWS::EC2::InternetGateway` | `igw-09e053ded2358976e` | Attached to VPC |
| **Network ACL** | `AWS::EC2::NetworkAcl` | `acl-0e453a740c52e40f4` | Rule `100` allowed all inbound/outbound traffic |
| **Security Group** | `AWS::EC2::SecurityGroup` | `sg-045f4ccc5b0724615` | Allowed TCP port `80` ingress (`0.0.0.0/0`) and all egress |
| **Web Server Instance** | `AWS::EC2::Instance` | `i-04cb4a5ed0b270c6f` | Public IP: `44.204.24.77` \| Private IP: `10.60.10.194` |
| **Assets Bucket** | `AWS::S3::Bucket` | `ht-jones-f-assets-179619596501` | Private S3 bucket for client assets |

---

## 3. Troubleshooting & Root Cause Analysis

### Step 1: Symptom Reproduction
Testing external HTTP access against the web server's public IPv4 address (`44.204.24.77`) confirmed a complete connection timeout:

```bash
curl -I --max-time 10 http://44.204.24.77/
```

**Observed Output (Before Fix):**
```text
curl: (28) Connection timed out after 10002 milliseconds
```

### Step 2: Layer-by-Layer Network Inspection
1. **Security Group (`sg-045f4ccc5b0724615`):** Verified TCP port `80` ingress from `0.0.0.0/0` and unrestricted egress (`-1`) were properly configured.
2. **Network ACL (`acl-0e453a740c52e40f4`):** Verified Rule `100` permitted all inbound and outbound traffic (`Protocol: -1`).
3. **Route Table (`rtb-04abdb0597fdb66e0`):** Inspected route table associations and routes using AWS CLI:

```bash
aws ec2 describe-route-tables --route-table-ids rtb-04abdb0597fdb66e0 \
  --query 'RouteTables[].{Id:RouteTableId,Subnets:Associations[].SubnetId,Routes:Routes[].{Dest:DestinationCidrBlock,Target:GatewayId}}'
```

**Defect Evidence (`Subnets` array was empty):**
```json
[
  {
    "Id": "rtb-04abdb0597fdb66e0",
    "Subnets": [],
    "Routes": [
      {
        "Dest": "10.60.0.0/16",
        "Target": "local"
      },
      {
        "Dest": "0.0.0.0/0",
        "Target": "igw-09e053ded2358976e"
      }
    ]
  }
]
```

**Root Cause:** Although `PublicRouteTable` had a valid default route (`0.0.0.0/0`) pointing to `igw-09e053ded2358976e`, it had no subnet association. Consequently, `PublicSubnet` (`subnet-002e19c1d7e154601`) inherited the VPC's main route table (`rtb-0b60c4d96a462203a`), which only routed local `10.60.0.0/16` traffic.

---

## 4. Remediation & Infrastructure-as-Code Fix

### Live Environment Remediation (AWS CLI)
Associated `PublicSubnet` with `PublicRouteTable`:

```bash
aws ec2 associate-route-table \
  --route-table-id rtb-04abdb0597fdb66e0 \
  --subnet-id subnet-002e19c1d7e154601
```

**Output:**
```json
{
  "AssociationId": "rtbassoc-0504179b50023f954",
  "AssociationState": {
    "State": "associated"
  }
}
```

### Permanent CloudFormation Template Fix
To prevent configuration drift and ensure future stack deployments associate the subnet automatically, add the following `AWS::EC2::SubnetRouteTableAssociation` resource to the CloudFormation template:

```yaml
  PublicSubnetRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet
      RouteTableId: !Ref PublicRouteTable
```

---

## 5. Verification & Regression Testing

1. **Route Table Association Verification:**
   ```bash
   aws ec2 describe-route-tables --route-table-ids rtb-04abdb0597fdb66e0 \
     --query 'RouteTables[].{Id:RouteTableId,Subnets:Associations[].SubnetId,Routes:Routes[].{Dest:DestinationCidrBlock,Target:GatewayId}}'
   ```
   Confirmed `"Subnets": ["subnet-002e19c1d7e154601"]` is actively associated with `rtb-04abdb0597fdb66e0`.

2. **External HTTP Connectivity Verification:**
   ```bash
   curl -I --max-time 10 http://44.204.24.77/
   ```
   Confirmed external requests succeed with `HTTP/1.1 200 OK`.

3. **Regression Check (S3 Bucket Integrity):**
   ```bash
   aws s3 ls s3://ht-jones-f-assets-179619596501/ --recursive
   ```
   Confirmed the S3 bucket remained intact and unaffected by the networking fix.

---

## 6. Evidence Packaging, Governance & Cleanup

### Evidence Archive (`evidence-ht-jones-f.zip`)
Exported stack outputs, EC2 resource inventories, and post-fix verification outputs into `evidence-ht-jones-f.zip`:
* `01-stack-outputs.json`
* `02-instances.json`
* `03-subnets.json`
* `04-route-tables.json`
* `05-security-groups.json`
* `06-volumes.json`
* `08-verification.json`

### Change Management & Production Governance
In a live production environment for Summit Manufacturing, modifying VPC route table associations on active production subnets and tearing down CloudFormation stacks require formal change authorization. Those requests would be submitted to the **Change Advisory Board (CAB)** and the **Senior Cloud Infrastructure Lead / Engineering Manager** prior to execution.

### Post-Simulation Cleanup
After exporting the evidence archive and PDF report, deleted the lab CloudFormation stack to prevent lingering cloud resource usage:

```bash
aws cloudformation delete-stack --stack-name ht-jones-f
```
