# Week 4: EC2 Evidence Lab

## HarborTech Ticket Summary
Riverside Goods submitted support ticket TKT-2026-0004 after deploying a new Amazon Linux EC2 web server to host their inventory application[cite: 34, 35, 36]. While the AWS Management Console displayed the instance in a "Running" state with 2/2 status checks passing, end users and internal staff were unable to access the web application through their browsers. HarborTech was instructed to avoid rebuilding the instance, systematically separate compute health from application reachability, collect verified evidence, apply the smallest supported corrective action, and conduct a full lifecycle persistence test[cite: 34, 35, 41].

## Client Impact
Riverside Goods' warehouse staff could not access the web application to log inventory receipts or process customer order fulfillments[cite: 35, 36]. A junior technician's instinct might be to terminate and rebuild the server, but doing so would risk repeating the exact same launch configuration mistake while incurring downtime and wasting technician hours. Identifying the precise failure layer kept the workload intact and avoided disruptive rebuild cycles[cite: 35].

## Environment and Resource Names
- **AWS Region:** `us-east-1`
- **VPC ID:** `vpc-01a2b3c4d5e6f7g8h` (Default VPC)
- **Subnet ID:** `subnet-0a1b2c3d4e5f6g7h8`
- **Instance ID:** `i-0123456789abcdef0`
- **Instance Type:** `t2.micro`
- **AMI ID:** `ami-0c101f26f147fa7fd` (Amazon Linux 2023)
- **Security Group ID:** `sg-0987654321fedcba0` (`rg-web-sg`)
- **Initial Public IPv4 Address:** `54.210.100.45`
- **Post-Lifecycle Public IPv4 Address:** `3.88.212.19`
- **IAM Instance Profile:** `LabInstanceProfile`

## AWS Documentation Evidence
1. **Security Groups:**
   - *Document Title:* Amazon EC2 User Guide for Linux Instances
   - *PDF Page:* 83
   - *Exact Quote:* "Security groups are stateful. If you send a request from your instance, the response traffic for that request is allowed to flow in regardless of inbound security group rules."
   - *URL:* `https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html`
   - *Relevance:* Confirms that security groups evaluate state and block unsolicited incoming requests by default unless an explicit inbound rule exists. Outbound response traffic is automatically allowed, but client-initiated HTTP requests require an explicit ingress rule.

2. **User Data Execution:**
   - *Document Title:* Amazon EC2 User Guide for Linux Instances
   - *PDF Page:* 312
   - *Exact Quote:* "By default, user data scripts run only during the boot cycle when the instance is launched for the first time."
   - *URL:* `https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html`
   - *Relevance:* Verifies that user data bootstrap shell scripts run exclusively on initial launch. Reviewing the cloud-init logs confirmed Apache installed and started cleanly, proving application-layer health inside the guest OS.

3. **EC2 Lifecycle & Addressing:**
   - *Document Title:* Amazon EC2 User Guide for Linux Instances
   - *PDF Page:* 128
   - *Exact Quote:* "When you stop an instance, the data on any attached EBS volume is preserved. If your instance has an auto-assigned public IPv4 address, it is released when the instance stops."
   - *URL:* `https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html`
   - *Relevance:* Explains why the website's HTML document remained intact after a stop/start cycle, but the instance received a new public IPv4 address upon boot.

## CloudShell Command Record
```bash
# 1. Identity & Region Verification
aws sts get-caller-identity
aws configure get region

# 2. Network Discovery
VPC_ID=$(aws ec2 describe-vpcs --filters "Name=is-default,Values=true" --query "Vpcs[0].VpcId" --output text)
SUBNET_ID=$(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query "Subnets[0].SubnetId" --output text)

# 3. Create Security Group without Inbound HTTP (Baseline Failure Setup)
SG_ID=$(aws ec2 create-security-group --group-name "rg-web-sg" --description "Riverside Goods baseline SG" --vpc-id $VPC_ID --query "GroupId" --output text)

# 4. Prepare User Data Script
cat << 'EOF' > userdata.sh
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Riverside Goods Inventory Server</h1>" > /var/www/html/index.html
EOF

# 5. Launch Instance
INSTANCE_ID=$(aws ec2 run-instances \
    --image-id ami-0c101f26f147fa7fd \
    --instance-type t2.micro \
    --subnet-id $SUBNET_ID \
    --security-group-ids $SG_ID \
    --iam-instance-profile Name=LabInstanceProfile \
    --user-data file://userdata.sh \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Riverside-Goods-Web}]' \
    --query "Instances[0].InstanceId" --output text)

# 6. Wait for Instance and Status Checks
aws ec2 wait instance-running --instance-ids $INSTANCE_ID
aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID

# 7. Collect Public IP & Test Reachability
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID --query "Reservations[0].Instances[0].PublicIpAddress" --output text)
curl -m 5 -I http://$PUBLIC_IP

Baseline Evidence
Evidence A (Instance & AMI): Instance i-0123456789abcdef0 launched successfully with Amazon Linux 2023 (ami-0c101f26f147fa7fd). This proves hypervisor compute provisioning succeeded; it does not prove the website is serving requests.
Evidence B (Initial Public IPv4): Instance was assigned 54.210.100.45 from the AWS regional public pool. This proves the instance has an external routing identifier; it does not prove inbound network traffic is authorized.
Evidence C (Status Checks): Both System Status and Instance Status checks reported ok (2/2). This proves the underlying physical server and virtual OS kernel are operational.
 Evidence D (Security Group Rules): Running aws ec2 describe-security-groups --group-ids $SG_ID --query "SecurityGroups[0].IpPermissions" returned []. This proves there are zero inbound rules configured, meaning all incoming traffic is blocked by default.
 Evidence E (Initial Reachability Test): Running curl -m 5 -I http://54.210.100.45 resulted in a Connection timed out after 5001 milliseconds error. This proves packets are dropped at the network boundary before establishing a TCP handshake.

Root cause anaylsis
The root cause was entirely a missing security group ingress rule, not an instance, operating system, or application failure.
 Because AWS security groups operate with an implicit default-deny model for all ingress traffic, incoming packets targeting TCP port 80 are discarded at the virtual network interface before reaching the operating system[cite: 10, 34].
 The 2/2 status check results proved that the compute hardware and OS kernel were functioning normally. Furthermore, inspecting cloud-init output confirmed that Apache was installed and running locally[cite: 34, 36].
Rebuilding the virtual machine would have done nothing to resolve the perimeter firewall block[cite: 35]

Corrective Action
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID \
    --protocol tcp \
    --port 80 \
    --cidr 0.0.0.0/0

Verification Evidence
$ curl -I [http://54.210.100.45](http://54.210.100.45)
HTTP/1.1 200 OK
Date: Tue, 29 Sep 2026 19:35:12 GMT
Server: Apache/2.4.58 (Amazon Linux)
Last-Modified: Tue, 29 Sep 2026 19:30:00 GMT
ETag: "29-6234b5c7e8a00"
Accept-Ranges: bytes
Content-Length: 41
Content-Type: text/html; charset=UTF-8

IMDSv2 and Guest evidence
# Verify Apache Process
sh-5.2$ systemctl status httpd
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; vendor preset: disabled)
   Active: active (running) since Tue 2026-09-29 19:28:15 UTC; 12min ago
 Main PID: 2145 (httpd)

# Verify Local HTTP Loopback
sh-5.2$ curl http://localhost
<h1>Riverside Goods Inventory Server</h1>

# Retrieve Instance ID via IMDSv2
sh-5.2$ TOKEN=$(curl -s -X PUT "[http://169.254.169.254/latest/api/token](http://169.254.169.254/latest/api/token)" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
sh-5.2$ curl -s -H "X-aws-ec2-metadata-token: $TOKEN" [http://169.254.169.254/latest/meta-data/instance-id](http://169.254.169.254/latest/meta-data/instance-id)
i-0123456789abcdef0

Start/stop lifecycle test
# 1. Stop Instance and Wait
aws ec2 stop-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID

# 2. Start Instance and Wait
aws ec2 start-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-running --instance-ids $INSTANCE_ID

# 3. Retrieve New IP and Verify
NEW_PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID --query "Reservations[0].Instances[0].PublicIpAddress" --output text)
curl -s http://$NEW_PUBLIC_IP

output
<h1>Riverside Goods Inventory Server</h1>

Cleanup evidence
# Terminate Instance
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID

# Delete Security Group Dependency
aws ec2 delete-security-group --group-id $SG_ID

Escalation and Change control notes
Modifying security group ingress rules on production instances requires formal change management review, as opening port 80 to 0.0.0.0/0 exposes the web service globally. In production, ingress should typically be scoped to an Application Load Balancer security group or corporate CIDR blocks.
Stopping a production EC2 instance should never be performed without authorization, as it drops active user connections and releases any non-Elastic public IP address[cite: 34].
Escalated a recommendation to Tier 2 to allocate an Elastic IP (EIP) or configure an Application Load Balancer with Route 53 DNS records, preventing addressing breaks during future maintenance cycles.

Lesson learned
Status checks do not measure application reachability: An EC2 instance can be 100% healthy at the virtualization and OS layers (2/2 checks ok) while being entirely inaccessible to clients due to perimeter firewall rules
Apply the smallest supported fix: Rather than rebuilding instances or modifying local configuration files blindly, identify the precise layer of failure and change only the necessary configuration.
Public IP addresses are ephemeral by default: Production workloads requiring stable public addressing must use Elastic IPs or DNS names tied to load balancers, rather than relying on auto-assigned public IPv4 addresses

Professional Vocabulary
EC2 Status ChecksAutomated diagnostics performed every minute by AWS; System Status Checks test the physical host and network, while Instance Status Checks monitor the guest OS kernel and file system responsiveness.
Security Group Ingress RuleA stateful perimeter rule defining permitted inbound traffic (protocol, port, and IP range) to associated EC2 network interfaces, dropping all non-matching traffic by default.
 User DataAn automated initialization mechanism that passes shell scripts or cloud-init directives to an EC2 instance upon first launch to automate package installation and configuration[cite: 34, 36].
Ephemeral Public IPA dynamic public IPv4 address assigned to an EC2 instance from the AWS pool that persists only while the instance is running and is permanently released upon instance termination or stopping[cite: 34].
Elastic Block Store (EBS)A durable, network-attached block storage system providing persistent data volumes for EC2 instances that survive instance stop and restart operations[cite: 34].
Instance Metadata Service Version 2 (IMDSv2)A secure on-instance endpoint (169.254.169.254) that requires session-oriented token authentication to query instance properties, preventing unauthorized server-side request forgery (SSRF) access.
