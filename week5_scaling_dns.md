# Week 5: Scaling, Load Balancing, and DNS

## HarborTech Ticket Summary
Riverside Goods submitted support ticket TKT-2026-0005 ahead of a scheduled seasonal promotion expected to double inbound web traffic[cite: 57, 58]. The inventory application currently runs on a single EC2 instance with a single public endpoint[cite: 56, 57, 58]. During previous non-promotional peaks, this instance reached 92% CPU utilization[cite: 56, 58]. HarborTech was tasked with evaluating the current architecture, distinguishing provided ticket metrics from live AWS environment evidence, and designing an operational response combining load balancing, dynamic capacity scaling, and DNS health routing without introducing unnecessary operational complexity[cite: 57, 58, 59, 60].

## Client Impact
Operating a seasonal sales surge on a single virtual server creates an unmitigated single point of failure (SPOF)[cite: 56, 57, 58]. If request volume doubles, the current EC2 instance will experience CPU exhaustion, causing severe page latency, dropped TCP connections, and complete inventory checkout outages during Riverside Goods' highest-revenue period[cite: 56, 58]. Additionally, if the single underlying hypervisor or host fails, the client faces indefinite downtime with no automated failover mechanism[cite: 56, 57, 58].

## Provided Ticket Evidence
HarborTech documentation provided the following operational data[cite: 56, 58]:
- Current infrastructure consists of exactly one EC2 instance with a single public IPv4 endpoint[cite: 56, 58].
- Historical peak CPU utilization reached 92% under standard operational load.
- Business forecasting projects that incoming promotional traffic will double (2x load)[cite: 56, 58].
- Proposed Auto Scaling capacity parameters are: Minimum 2, Desired 2, and Maximum 6.
- Target group testing demonstrated that two registered test targets passed health checks.
- A secondary disaster recovery endpoint is available in an alternate approved environment, but Route 53 failover routing has not yet been confirmed or tested.

## AWS Commands Used
Executed the following AWS CLI inspection commands in AWS CloudShell[cite: 61, 62, 65, 68]:

```bash
# 1. Inspect Auto Scaling Groups in environment
aws autoscaling describe-auto-scaling-groups \
  --query 'AutoScalingGroups[].{Name:AutoScalingGroupName,Min:MinSize,Desired:DesiredCapacity,Max:MaxSize}' \
  --output table

# 2. Inspect Target Groups in environment
aws elbv2 describe-target-groups \
  --query 'TargetGroups[].{Name:TargetGroupName,TargetGroupArn:TargetGroupArn,Protocol:Protocol,Port:Port}' \
  --output table

# 3. Inspect Target Health for registered endpoints
TARGET_GROUP_ARN=$(aws elbv2 describe-target-groups \
  --query 'TargetGroups[0].TargetGroupArn' \
  --output text)

aws elbv2 describe-target-health \
  --target-group-arn "$TARGET_GROUP_ARN" \
  --query 'TargetHealthDescriptions[].{Target:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason}' \
  --output table

# 4. Inspect Route 53 DNS Hosted Zones
aws route53 list-hosted-zones \
  --query 'HostedZones[].{Name:Name,Id:Id,Private:Config.PrivateZone}' \
  --output table

AWS evidence collected
>Auto Scaling Capacity Evidence: Executing describe-auto-scaling-groups returned [] (an empty table).
No active Auto Scaling groups exist in the assigned account,
confirming that capacity is currently fixed and cannot scale automatically.
> Target Group & Target Health Evidence: Executing describe-target-groups returned no active Application Load Balancer target groups in the assigned environment.
While the ticket notes indicate test targets passed health checks during pre-staging, no active load balancer is currently routing production traffic to the fleet.
>Route 53 DNS Evidence: Executing list-hosted-zones returned an empty list ([]), proving that zero public hosted zones, alias records, or active-passive failover policies exist in the environment.

Virtualization Connection
>Cloud virtualization allows compute resources to be treated as ephemeral, software-defined capacity rather than static physical hardware.
Instead of vertically sizing an expensive, oversized physical machine, virtualization allows EC2 instances to be dynamically stamped out from an immutable Launch Template across multiple physical data centers (Availability Zones).
Elastic Load Balancing separates client network traffic from specific host instances, while Route 53 separates client DNS resolution from specific load balancer endpoints.
This layered abstraction ensures that instance failure, capacity scaling, and multi-region failover occur completely transparently to end users.

Operational anaylsis
> a single generic fix:   Capacity vs. Traffic Distribution: Peak CPU reaching 92% combined with a 2x traffic surge proves that compute capacity must increase. However, simply launching more EC2 instances does not solve the problem.
Without an Application Load Balancer, clients have no single entry point to distribute requests, leaving one instance overwhelmed while others sit idle.
An ALB is required for traffic distribution; an Auto Scaling group is required for capacity elasticity.
> Understanding ASG Thresholds (2 / 2 / 6): Minimum capacity (2) guarantees that Riverside Goods always has redundant compute across two Availability Zones, eliminating single-host failure.
Desired capacity (2) ensures that baseline capacity is immediately active before traffic arrives.
Maximum capacity (6) establishes an upper boundary that protects Riverside Goods against budget overrun during sustained abnormal traffic surges.
> Evaluating DNS Failover Readiness: Although a secondary disaster recovery endpoint exists, claiming "DNS failover is ready" is operationally false based on live AWS evidence. Route 53 has no hosted zones, records, or health checks configured.
 Furthermore, DNS failover is an active-passive disaster recovery mechanism for regional outages; it must never be used to solve local traffic surges while the primary web application is healthy.

Recommendation
>Deploy an Application Load Balancer (ALB): Provision an internet-facing ALB spanning two public subnets in separate Availability Zones, configured with an HTTP listener on port 80 routing to a target group with HTTP health checks configured on /index.html[cite: 56].
>Implement an EC2 Auto Scaling Group: Attach the target group to an Auto Scaling group configured with Min: 2, Desired: 2, Max: 6 across two private subnets[cite: 56, 62]. Create a Target Tracking Scaling Policy targeting an average fleet ASGAverageCPUUtilization of 60%[cite: 56]
>Configure Route 53 Failover Routing: Provision a public hosted zone, establish a primary Alias record pointing to the ALB with an associated Route 53 Health Check, and establish a secondary record pointing to the approved recovery endpoint to ensure automated disaster recovery[cite: 56]

Escalation Notes
>The proposed Auto Scaling ceiling (Max: 6 instances) and Launch Template AMI selection must be submitted to the Tier 2 Operations Lead to confirm lab budget and billing guardrails are not exceeded during scaling events.
>Production DNS delegation and Route 53 nameserver migration require written sign-off from Riverside Goods' domain administrator before switching live traffic from the raw public IP to the ALB DNS record.

Learned Lesson
>Distinguish Capacity from Load Balancing: Adding servers increases total compute capacity, but only a load balancer provides the software-defined entry point required to distribute incoming HTTP requests evenly.
>Separate Claims from Verified Evidence: A client or ticket description stating that a feature is "available" does not mean it is configured.
You must verify live configuration through the CLI before declaring a service like DNS failover operational.
>Health Checks Are Layered: Target health checks only monitor backend instances behind an ALB; Route 53 health checks monitor the ALB endpoint globally.
Both are required for true end-to-end availability.

Professional Vocabulary
> Launch Template
An immutable configuration specification that defines instance parameters—such as AMI ID, instance type, key pair, security groups, and user data scripts—used by Auto Scaling to launch new instances.
> Auto Scaling Group (ASG)
A collection of EC2 instances managed as a logical unit that automatically provisions or terminates instances according to user-defined policies, schedules, and health status.
> Health Check
A recurring automated probe sent by a load balancer or DNS service to test whether a registered backend instance or web endpoint is responsive and operational.
>Target Group
A logical routing construct used by an Elastic Load Balancer to route requests to registered compute targets (such as EC2 instances, containers, or IP addresses) and run periodic health checks.
> Application Load Balancer (ALB)
A reverse proxy service operating at OSI Layer 7 that inspects HTTP/HTTPS traffic and distributes incoming client requests across registered target groups based on routing rules.
> Scalability
The structural ability of a system to handle increased workload gracefully by expanding compute, storage, or throughput capacity horizontally or vertically. 
> Elasticity
The ability of cloud infrastructure to dynamically acquire resources when demand increases and automatically release them when demand decreases to minimize cost.

