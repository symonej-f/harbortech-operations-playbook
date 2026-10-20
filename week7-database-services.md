 Week 7: Managed Database Services
 
 HarborTech Ticket Summary
HarborTech received ticket TKT-2026-0007 concerning an independent café business currently hosting its transactional MySQL database on a self-managed Amazon EC2 virtual machine. Although the application functions normally during day-to-day operations, the client’s internal staff is heavily burdened by recurring operational maintenance, including guest operating system updates, manual patch installations, and unverified backup routines. The client requested an evidence-based recommendation to evaluate whether they should keep running MySQL on EC2 or modernize their infrastructure by migrating to an AWS managed database service.

Client Impact
Continuing to run on an unmanaged EC2 instance poses significant operational and commercial risks to the café. If the underlying host fails or an operating system update corrupts the server, the database experiences downtime that directly interrupts point-of-sale transactions and damages customer trust. In addition, relying on manual, unverified backup routines puts the business at risk of permanent data loss in the event of an outage. Making an ill-informed architecture decision could also harm the business, as switching needlessly to NoSQL would require costly application rewrites, while adopting Aurora prematurely could inflate the monthly cloud bill unnecessarily.

AWS Services Involved
- Amazon RDS provides fully managed relational database instances that automate administrative tasks such as provisioning, engine patching, and backups.
- Amazon Aurora delivers an enterprise-grade relational database engine compatible with MySQL and PostgreSQL that features cloud-native distributed storage replicated across three Availability Zones.
- Amazon DynamoDB is a serverless, non-relational key-value and document database built for predictable single-digit millisecond latency at any operational scale.
- Relational Databases structure data into rigid tables linked by primary and foreign keys, relying on standard SQL queries to enforce ACID transactional consistency.
- NoSQL Databases provide flexible, non-tabular schemas optimized for horizontal scale and high-velocity key-value lookups.
- Multi-AZ Deployments enhance database availability by continuously replicating data synchronously to a standby instance in a separate Availability Zone to provide automatic failover.
- Database Migration Service facilitates secure, minimal-downtime database migrations between on-premises systems, EC2 instances, and managed cloud endpoints.
- Schema Conversion Tool assists during database refactoring by automatically converting source schemas and code objects into target database formats.
- Security Groups and Virtual Private Clouds establish isolated virtual networks and strict firewall rules to govern port 3306 database connectivity.

 Virtualization Connection
Running a database directly on an EC2 instance only virtualizes physical hardware, meaning the client is still fully responsible for managing the guest operating system, applying security updates, and configuring disk volumes. Managed database platforms such as Amazon RDS push virtualization further by abstracting the operating system and underlying storage into managed services. Under this managed paradigm, AWS assumes responsibility for OS updates, hardware failovers, and automated snapshot management, which frees technical staff to concentrate entirely on schema design, query performance, and customer software features.

Evidence Reviewed
The café application utilizes structured, relational tables with strict foreign keys and transactional SQL statements running on a MySQL engine. The primary challenge reported by the client is operational overhead rather than application performance, as their staff spends excessive hours on OS maintenance and backup verification. Because the application depends on relational queries, retaining a MySQL-compatible engine on Amazon RDS allows the team to eliminate maintenance pain points while preserving total code compatibility. Furthermore, nothing in the client's current traffic patterns suggests a need for the high throughput and added expense of Amazon Aurora.

AWS Academy Activity: Actions and Results
During the AWS Academy Module 6 activity, I first launched a managed Amazon RDS MySQL instance using the management console and confirmed that it reached an available status with automated backups enabled. Next, I logged into the source EC2 server and used the native mysqldump utility to generate a complete logical export of the café database without locking production tables. Finally, I used the MySQL client command line to stream the SQL dump file directly into the new Amazon RDS endpoint, and validation queries confirmed that all tables, customer records, and transaction entries transferred with complete integrity.

 Operational Analysis
The collected evidence demonstrates that the client’s operational difficulties stem from the hosting model rather than the database engine itself. The café’s transactional ordering system fits a relational database structure cleanly, meaning that migrating to a NoSQL database like DynamoDB would be an expensive mistake. Migrating from self-managed EC2 to Amazon RDS for MySQL resolves every operational headache the client described while allowing the core application code to remain entirely unchanged.

Recommendation
I recommend that the client migrate their transactional MySQL database from EC2 to Amazon RDS for MySQL in a Multi-AZ configuration. This shift allows AWS to manage guest operating system updates, automated backups, and physical hardware resilience, while the client simply maintains ownership over table schemas, queries, and security permissions. The actual migration should be executed during a planned maintenance window using a reliable logical export and import process after all testing is complete.

Escalation Notes
Because I am serving in an intern capacity, I have not authorized or initiated a production database cutover. The recommended migration strategy, along with the proposed Multi-AZ target configuration and scheduled downtime window, must be formally reviewed and approved by the lead cloud architect and client leadership. In addition, the team must confirm formal recovery objectives and gather peak performance metrics before committing to the change.

Lessons Learned
This evaluation highlighted that managed cloud services provide enormous business value by taking care of routine, undifferentiated maintenance tasks. I learned that database architecture choices should always be guided by actual data access patterns and staff constraints rather than defaulting to the newest or most expensive technology. Most importantly, I observed that practical laboratory testing and methodical metric validation are essential steps before recommending any cloud migration to a supervisor.

 Professional Vocabulary
- A Relational Database is a structured system that arranges data into formal rows and columns, enforcing relationships across tables and ensuring transactional consistency through SQL queries.
- A NoSQL Database is a flexible, non-relational database engine tailored for horizontal scalability and fast key-value or document queries without strict schema constraints.
- Amazon RDS is an AWS managed service that takes care of the setup, routine patching, snapshot management, and scaling of traditional relational database engines.
- Amazon Aurora is a cloud-optimized relational database built by AWS that offers high throughput and automatic storage replication across multiple Availability Zones.
- Amazon DynamoDB is a fully managed, serverless NoSQL database that delivers fast and consistent single-digit millisecond latency across unpredictable traffic loads.
- A Multi-AZ Deployment is an AWS high-availability architecture that synchronously replicates database transactions to a standby instance in another Availability Zone to enable automatic failover.
- Database Migration Service is an AWS tool designed to migrate databases efficiently between various source and target platforms with minimal operational downtime.
- Schema Conversion is the process of translating database definitions, views, and stored procedures from one database engine into a format compatible with another.
- A Managed Service is a cloud operating model where the vendor assumes operational responsibility for hardware, software patching, and routine maintenance so customers can focus on application logic.
- Workload Fit describes the degree to which an application’s technical requirements, data structures, and access patterns align with the capabilities of a specific database service.
