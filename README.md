# Hi, I’m Andy Ohanson

I’m studying **Computer Programming and Analysis at Humber** and expect to graduate in **April 2027**. I’m available for a **May 2027 internship or co-op** as a SOC analyst or in cybersecurity, cloud security, cloud engineering or DevOps.

My IT support experience taught me to reproduce problems, trace changes and verify fixes. In coursework, I’ve applied that approach to security investigations and cloud deployments in controlled lab environments.

## Featured projects

### [Azure SQL Database Security](https://github.com/andy-ohanson/database-security)

- **Security auditing.** I used Azure SQL auditing and KQL in Azure Monitor Log Analytics to trace **three controlled event types** in `AzureDiagnostics`. I distinguished a failed login from unsuccessful SQL batches, verified a permission change and traced a classified read. I confirmed **four classified columns** and **zero remaining temporary test principals** after cleanup. [Lab 8 investigation](https://github.com/andy-ohanson/database-security/tree/main/labs/azure-sql-security-auditing)
- **Dynamic Data Masking.** Column-level `UNMASK` revealed only phone numbers to reception. Nursing received table-level `UNMASK`. Query predicates revealed a masked risk score despite the display mask. [Lab 7 masking and sensitivity classification](https://github.com/andy-ohanson/database-security/tree/main/labs/azure-sql-data-masking-classification)
- **SQL injection prevention.** Static SQL and typed parameters reduced the same injected search from three rows to zero. [Before and after results](https://github.com/andy-ohanson/database-security/blob/main/labs/05-stored-procedures-sql-injection/README.md#evidence-checklist)
- **Identity and permissions.** I verified a Microsoft Entra identity and tested role permissions. Support staff could read pay bands through a stored procedure but were denied direct salary access. [Entra evidence](https://github.com/andy-ohanson/database-security/blob/main/labs/02-logins-users-entra/README.md#external-principal) · [Permission tests](https://github.com/andy-ohanson/database-security/blob/main/labs/03-permissions-and-roles/README.md#documented-results)
- **Row-level security.** Restoring the policy reduced one doctor’s view from all 20 fictional appointments to 12 assigned rows. [Policy comparison](https://github.com/andy-ohanson/database-security/blob/main/labs/azure-sql-row-level-security/README.md#policy-comparison-and-final-state)

### [AWS Cloud Labs](https://github.com/andy-ohanson/aws-cloud-labs)

- [**Lab 1 · EC2 and Django**](https://github.com/andy-ohanson/aws-cloud-labs/tree/main/labs/01-ec2-django) — I used SSH to deploy a Django course app and checked the home page through an Elastic IP.
- [**Lab 2 · Amazon S3**](https://github.com/andy-ohanson/aws-cloud-labs/tree/main/labs/02-s3-static-website) — I uploaded 14 files, configured a bucket policy and static website hosting, and recorded CORS changes.
- [**Lab 3 · Elastic Load Balancing**](https://github.com/andy-ohanson/aws-cloud-labs/tree/main/labs/03-elastic-load-balancing) — Two targets became healthy in one zone. The Auto Scaling group was still updating with zero instances and a desired capacity of two.
- [**Lab 4 · Infrastructure as Code**](https://github.com/andy-ohanson/aws-cloud-labs/tree/main/labs/04-cloudformation) — My CloudFormation stack reached `CREATE_COMPLETE` with two healthy Apache targets. I reviewed request counts in CloudWatch.

**14 offline tests passed** in GitHub Actions, seven each for the Lab 3 snapshot reviewer and the Lab 4 reconstructed template. CloudFormation lint reported zero diagnostics. [Combined CI run](https://github.com/andy-ohanson/aws-cloud-labs/actions/runs/52659979195)

### [AWS ECS Fargate and Docker](https://github.com/andy-ohanson/aws-ecs-fargate-django#readme)

I deployed a course app from Docker Hub and checked startup logs in CloudWatch. The Application Load Balancer routed traffic to **two healthy tasks across two Availability Zones**. [Target health](https://github.com/andy-ohanson/aws-ecs-fargate-django/blob/main/evidence/target-health.png) · [Zone placement](https://github.com/andy-ohanson/aws-ecs-fargate-django/blob/main/evidence/zones.png) · [CloudWatch logs](https://github.com/andy-ohanson/aws-ecs-fargate-django/blob/main/evidence/startup.png)

My independent Django demo passed **10 unit tests**. CI validated Docker Compose, built the image and verified non-root execution as UID 10001, container health and HTTP responses. [CI run](https://github.com/andy-ohanson/aws-ecs-fargate-django/actions/runs/52368153717)

### [Network Security Labs](https://github.com/andy-ohanson/network-security-labs)

- **Cisco ASA firewall.** In Packet Tracer, ICMP inspection restored all four workstation ping replies. Server-initiated pings timed out until I added an inbound ACL entry. I also flagged a stale permit that could expose another client. [Cisco ASA case study](https://github.com/andy-ohanson/network-security-labs/tree/main/labs/cisco-asa-firewall)
- **SHA-256 file integrity.** In Kali Linux, a trusted baseline flagged a modified configuration and a missing policy. Comparing filenames revealed an untracked file. [Terminal results](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/evidence/verification.png) · [Inventory comparison](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/evidence/inventory.png)
- **Python automation.** My verifier classifies unchanged, modified, missing and untracked files. **16 tests passed on each platform.** [Python verifier](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/scripts/file_integrity.py) · [Verified findings](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/results/findings.md) · [Windows run](https://github.com/andy-ohanson/network-security-labs/actions/runs/52314510997/job/161793187772) · [Ubuntu run](https://github.com/andy-ohanson/network-security-labs/actions/runs/52314510997/job/161793188379)

## Technical skills

- **Security and monitoring** — Azure Monitor, Log Analytics, KQL, Microsoft Entra, role-based access control, file integrity, Kali Linux, Windows, Cisco ASA, VLANs, static routing, ICMP inspection and ACLs
- **Cloud and DevOps** — EC2 networking, Amazon S3, CloudFormation (IaC), Auto Scaling, ECS Fargate, Application Load Balancer, CloudWatch, Docker, Docker Compose, Docker Hub and GitHub Actions
- **Databases** — Azure SQL Database, T-SQL, Dynamic Data Masking, sensitivity classification, row-level security, stored procedures, SQL injection testing and SQLite
- **Development** — Python, Django, Java, Spring Boot, JavaScript, React, REST APIs and `unittest`
