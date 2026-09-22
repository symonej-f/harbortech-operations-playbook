Operational Analysis
Dana's maintenance bottleneck was an operational design failure rather than a system defect[span_76](start_span)[span_76](end_span). Performing updates sequentially via manual logins scales poorly and introduces configuration divergence[span_77](start_span)[span_77](end_span)[span_78](start_span)[span_78](end_span)[span_79](start_span)[span_79](end_span). Transitioning the fleet to AWS Systems Manager Run Command and Patch Manager allows maintenance to execute simultaneously and predictably[span_80](start_span)[span_80](end_span)[span_81](start_span)[span_81](end_span)[span_82](start_span)[span_82](end_span).

Storing environment-specific values in local configuration files creates configuration drift[span_83](start_span)[span_83](end_span)[span_84](start_span)[span_84](end_span). Storing the endpoint in AWS Systems Manager Parameter Store under `/brightpath/production/database/endpoint` decouples code from configuration[span_85](start_span)[span_85](end_span)[span_86](start_span)[span_86](end_span). Applications reading this parameter at startup ensure that configuration changes can be made centrally without modifying local files[span_87](start_span)[span_87](end_span)[span_88](start_span)[span_88](end_span).

Hosting static HTML, CSS, and downloadable PDFs on a dedicated EC2 instance is an anti-pattern that creates needless patching overhead[span_89](start_span)[span_89](end_span). Amazon S3 static website hosting provides reliable, low-cost delivery with zero OS maintenance[span_90](start_span)[span_90](end_span)[span_91](start_span)[span_91](end_span)[span_92](start_span)[span_92](end_span).

## Recommendation
HarborTech recommends the following operational improvements:

1. **Attach IAM Instance Profiles:** Assign an IAM role with the `AmazonSSMManagedInstanceCore` managed policy to all five EC2 instances to enable Systems Manager communication[span_93](start_span)[span_93](end_span)[span_94](start_span)[span_94](end_span).
2. **Implement Automated Patching:** Define an SSM Maintenance Window for Monday off-peak hours and associate an automated Patch Baseline task targeting the fleet[span_95](start_span)[span_95](end_span)[span_96](start_span)[span_96](end_span)[span_97](start_span)[span_97](end_span).
3. **Migrate Configurations to Parameter Store:** Store the database endpoint at `/brightpath/production/database/endpoint` and refactor the application bootstrap scripts to fetch it dynamically at launch, removing the hardcoded values from local files[span_98](start_span)[span_98](end_span)[span_99](start_span)[span_99](end_span).
4. **Deploy S3 Static Web Hosting:** Host public informational assets in Amazon S3, configuring `index.html` as the index document and fronting the bucket with Amazon CloudFront and Origin Access Control (OAC) for secure content delivery[span_100](start_span)[span_100](end_span)[span_101](start_span)[span_101](end_span).

## Escalation Notes
All IAM role assignments and SSM Maintenance Window schedules must be submitted to the Tier 2 lead systems engineer for review prior to execution in production environments[span_102](start_span)[span_102](end_span)[span_103](start_span)[span_103](end_span). Junior consultants should verify script behavior in a staging environment and avoid manual changes to live production routes or policies[span_104](start_span)[span_104](end_span)[span_105](start_span)[span_105](end_span)[span_106](start_span)[span_106](end_span).

## Professional Vocabulary

### Systems Manager Run Command
An AWS Systems Manager capability that allows administrators to safely run scripts and administrative commands across multiple EC2 instances simultaneously without opening inbound ports or using SSH/RDP[span_107](start_span)[span_107](end_span)[span_108](start_span)[span_108](end_span)[span_109](start_span)[span_109](end_span).

### Systems Manager Patch Manager
An AWS capability that automates patching operating systems and applications against defined baselines across managed instance fleets[span_110](start_span)[span_110](end_span)[span_111](start_span)[span_111](end_span).

### Parameter Store
A capability of AWS Systems Manager that provides centralized, secure storage for configuration data, strings, and secrets management[span_112](start_span)[span_112](end_span)[span_113](start_span)[span_113](end_span).

### Static Website Hosting
An Amazon S3 feature that allows a storage bucket to serve static web content (HTML, CSS, JavaScript, media files) directly to clients without requiring a web server or backend compute[span_114](start_span)[span_114](end_span)[span_115](start_span)[span_115](end_span).

### Configuration Drift
The unintended divergence between the actual state of deployed infrastructure instances and their approved configuration baselines, often caused by undocumented manual changes[span_116](start_span)[span_116](end_span)[span_117](start_span)[span_117](end_span).

