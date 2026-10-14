 Week 6: Containers and Serverless Computing

 HarborTech Ticket Summary
HarborTech received ticket TKT-2026-0006 regarding an inefficient compute architecture where two disparate workloads are co-located on a single Amazon EC2 instance: a daily reporting script that runs once each morning and then halts, and a small REST API that handles intermittent requests throughout the day. While the server is operational, it remains largely idle between tasks, yet the client incurs continuous compute expenses and bears the ongoing administrative overhead of operating system patching, runtime maintenance, and security hardening. HarborTech was tasked with evaluating workload behavior against virtual machine, container, and serverless models to recommend the optimal execution architecture for each service.

 Client Impact
Maintaining an always-on EC2 virtual machine for intermittent, short-lived workloads inflates operational costs by paying for unused capacity 24 hours a day. From a reliability and security standpoint, bundling unrelated workloads onto a single OS instance creates unnecessary blast radius: a failure or patch cycle on the host operating system disrupts both the daily reports and the customer-facing API. Furthermore, manual server maintenance diverts staff effort away from core application development.

 AWS Services Involved
- Containers: Evaluated for standardized application packaging, microservice isolation, and environments sharing an OS kernel without hypervisor overhead.
- Serverless Computing:Evaluated to eliminate server management, provide automated multi-AZ scalability, and align costs directly with execution time.
- AWS Lambda: Event-driven serverless compute runtime for executing the reporting script and REST API backend logic without provisioning servers.
- Amazon API Gateway: Managed API management service handling ingress routing, TLS termination, throttling, and request validation for the REST API.
- AWS Step Functions: Serverless visual workflow orchestration evaluated for multi-step processes and resilient error handling.
- IAM Execution Roles: Security roles granting Lambda functions least-privilege permissions to write CloudWatch logs and access downstream AWS resources.
- Event-Driven Computing (Amazon EventBridge):Scheduled time-based cron triggers used to invoke the morning reporting task automatically.

 Virtualization Connection
Compute virtualization exists on an abstraction spectrum. Traditional virtual machines (Amazon EC2) virtualize physical hardware via a hypervisor, granting the user full control over the guest operating system at the cost of managing the entire OS stack. Containers (Docker on Amazon ECS/EKS) virtualize the operating system kernel, isolating application user spaces while sharing the host OS to improve density and portability. Serverless computing (AWS Lambda) abstracts both hardware and operating systems entirely, transforming compute into ephemeral, event-driven function executions where infrastructure provisioning, patching, and scaling are fully delegated to the cloud provider.

 Evidence Reviewed
The technical investigation evaluated the following workload metrics:
- Daily Report: Runs exactly once every 24 hours, executes in under two minutes, maintains no local disk state between runs, and requires zero compute capacity for the remaining 23 hours and 58 minutes of the day.
- REST API: Handles bursty, intermittent client traffic with small payload sizes and variable intervals between requests.
- Host Utilization: CloudWatch metrics confirmed the current EC2 instance operates with low average CPU and memory utilization, indicating that compute capacity is predominantly idle.
- Dependency & Access Boundaries: The reporting script and REST API require standard runtime environments such as Python/Node.js without proprietary kernel modules, whereas continuous workloads (Workload C) require custom OS packages and direct host-level diagnostic access.

Operational Analysis
The evidence indicates that running these workloads on a persistent virtual machine is an architectural mismatch:
1. Reporting Task Fit: Because the daily report is short-lived, scheduled, and stateless, running it on an EC2 instance wastes budget on idle compute. Migrating this workload to AWS Lambda triggered by an Amazon EventBridge scheduled rule aligns execution costs directly with runtime duration (billed per millisecond) while eliminating server patching.
2. REST API Fit: The intermittent request pattern makes the API an ideal fit for Amazon API Gateway paired with AWS Lambda. API Gateway acts as the public entry point, handling request routing, rate limiting, and SSL/TLS termination, while Lambda executes the business logic on demand and scales to zero when no traffic is present.
3. Trade-offs for Continuous/Custom Workloads: In contrast, workloads requiring continuous execution, custom OS-level packages, or direct host-level shell troubleshooting (such as Workload C) are poorly suited for Lambda due to its 15-minute timeout ceiling, managed environment restrictions, and lack of interactive host access. Such workloads remain appropriately placed on Amazon EC2 or self-managed container hosts.

Recommendation
HarborTech recommends decoupling the workloads and migrating them to serverless architectures:
1. Refactor Daily Reporting to Lambda: Package the reporting script as an AWS Lambda function with an execution timeout of 5 minutes and an attached IAM execution role granting access to destination storage. Schedule execution using an Amazon EventBridge rule set to fire daily at the required morning hour.
2. Deploy Serverless REST API:Implement an Amazon API Gateway REST API with routes configured to trigger dedicated AWS Lambda functions, enabling automatic scaling from zero to peak demand with built-in CloudWatch logging.
3. Decommission Legacy EC2 Instance:Once serverless migrations are verified, terminate the unneeded EC2 instance and release associated security groups and storage volumes to reduce ongoing operating costs.

 Escalation Notes
- Runtime Validation: Junior consultants must confirm in a non-production staging environment that the reporting script's execution duration never exceeds Lambda's maximum 15-minute execution limit under peak data volumes.
- VPC & Database Access: If the Lambda functions require access to backend databases located inside a private VPC, escalate the configuration of VPC-enabled Lambda networking (subnets, security groups, and NAT gateways) to the Tier 2 lead to prevent cold-start latency and IP exhaustion.
- API Security Approval: Escalate the API Gateway authentication strategy (Cognito user pools, Lambda authorizers, or API keys) and domain mapping to the security lead prior to production cutover.

Lessons Learned
- Match the Compute Model to Workload Behavior: Always-on virtual machines should not host brief, intermittent, or scheduled tasks when serverless alternatives can eliminate idle cost.
- Serverless Does Not Mean Zero Responsibility: While serverless shifts hypervisor and OS maintenance to AWS, the organization remains entirely responsible for code security, IAM permissions, timeout tuning, error monitoring, and data architecture.
- Respect Abstraction Boundaries: Do not force workloads requiring custom OS kernel configurations or interactive host access into serverless sandboxes where those layers are intentionally abstracted away.

Professional Vocabulary

-Container
A lightweight, standalone software package containing an application and all its dependencies, running as an isolated process on a shared operating system kernel.

-Serverless Computing
A cloud execution model where the cloud provider dynamically manages the provisioning, scaling, and maintenance of physical and virtual servers, billing users strictly based on actual execution resources consumed.

-AWS Lambda
A serverless, event-driven compute service that runs code in response to events and automatically manages underlying compute resources across multiple Availability Zones.

-Amazon API Gateway
A fully managed service that makes it easy for developers to create, publish, maintain, monitor, and secure REST, HTTP, and WebSocket APIs at any scale.

-Execution Role
An AWS IAM role that grants a service (such as AWS Lambda) temporary security credentials to access specific AWS resources and write log streams to Amazon CloudWatch.

-Event Trigger
A programmatic signal or notification from an AWS service (such as Amazon S3, EventBridge, or API Gateway) that automatically invokes a serverless function.

-AWS Step Functions
A low-code visual workflow service used to orchestrate multi-step applications, coordinate microservices, and handle complex branching logic and retries.

-Abstraction
The design principle of hiding underlying technical implementation details behind clean, standardized interfaces to reduce management overhead.
The design principle of hiding underlying technical implementation details (such as physical hardware or operating systems) behind clean, standardized interfaces to reduce management overhead.

