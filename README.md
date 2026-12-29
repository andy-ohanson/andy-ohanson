# Hi, I’m Andy Ohanson

I’m studying **Computer Programming and Analysis at Humber** and expect to graduate in **April 2027**. I’m looking for a **May 2027 internship or co-op** in cybersecurity, cloud security, cloud engineering, DevOps or software development.

My previous IT support experience shapes how I investigate security issues. I reproduce the problem, check what changed and verify the fix. My recent projects cover cloud deployment, firewall rules, file integrity and database access controls.

## Featured projects

### [AWS ECS Fargate and Docker](https://github.com/andy-ohanson/aws-ecs-fargate-django#readme)

- **AWS deployment.** In a December 2026 lab, I deployed a course application from Docker Hub to AWS ECS Fargate. An Application Load Balancer routed traffic to **two healthy tasks across two Availability Zones**. I checked startup and migration logs in CloudWatch. [Target health](https://github.com/andy-ohanson/aws-ecs-fargate-django/blob/main/evidence/target-health.png) · [Zone placement](https://github.com/andy-ohanson/aws-ecs-fargate-django/blob/main/evidence/zones.png) · [CloudWatch logs](https://github.com/andy-ohanson/aws-ecs-fargate-django/blob/main/evidence/startup.png)
- **Independent Django demo.** The portfolio includes a separate movie catalog and read-only API. In GitHub Actions, **all 10 Django unit tests passed**. The workflow validated Docker Compose, built the image and verified that the container ran as **non-root UID 10001**. Container health checks and HTTP smoke tests for the homepage, API and `/health/` passed. [CI run](https://github.com/andy-ohanson/aws-ecs-fargate-django/actions/runs/52368153717)

### [AWS Cloud Labs](https://github.com/andy-ohanson/aws-cloud-labs)

- **Infrastructure as Code (IaC).** In Lab 4, I used CloudFormation to provision EC2 instances in an Auto Scaling group behind an Application Load Balancer. The stack reached `CREATE_COMPLETE` and the load balancer reported **two healthy Apache targets**. I checked request counts in CloudWatch. [Lab 4 case study](https://github.com/andy-ohanson/aws-cloud-labs/tree/main/labs/04-cloudformation)
- **Offline validation.** I reconstructed the template for the portfolio. GitHub Actions passed **all seven offline tests** with **zero `cfn-lint` diagnostics**. [Final CI run](https://github.com/andy-ohanson/aws-cloud-labs/actions/runs/52444869890)

### [Network Security Labs](https://github.com/andy-ohanson/network-security-labs)

- **Cisco ASA firewall.** In the original Packet Tracer lab, I configured VLAN 10 and static routes. Connectivity tests showed that ICMP inspection restored **4/4 ping replies** to the workstation. Server-initiated pings still timed out until I added an outside access control list (ACL) entry for the workstation. My least-privilege review identified an obsolete permit that could expose another client. [Cisco ASA case study](https://github.com/andy-ohanson/network-security-labs/tree/main/labs/cisco-asa-firewall)
- **SHA-256 file integrity.** In Kali Linux, I verified four files against a baseline. After a simulated incident, the checksum check flagged a modified configuration and a missing policy. Comparing filenames revealed a new file the checksum check skipped. [Terminal results](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/evidence/verification.png) · [Inventory comparison](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/evidence/inventory.png)
- **Python automation.** The portfolio scripts reproduce the hash experiments and classify files as unchanged, modified, missing or untracked. [Python verifier](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/scripts/file_integrity.py) · [Verified findings](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/results/findings.md)
- **Automated testing.** All **16 unit tests passed** on both Windows and Ubuntu in GitHub Actions. [Windows run](https://github.com/andy-ohanson/network-security-labs/actions/runs/52314510997/job/161793187772) · [Ubuntu run](https://github.com/andy-ohanson/network-security-labs/actions/runs/52314510997/job/161793188379)

### [Azure SQL Database Security](https://github.com/andy-ohanson/database-security)

- **SQL injection prevention.** I replaced string concatenation with static SQL and typed parameters. The same injected name search returned three rows before the fix and zero afterward. [Before and after results](https://github.com/andy-ohanson/database-security/blob/main/labs/05-stored-procedures-sql-injection/README.md#evidence-checklist)
- **Microsoft Entra and least privilege.** I verified an external database identity and tested role permissions. Support users could retrieve pay bands through a stored procedure while direct salary queries were denied. [Entra evidence](https://github.com/andy-ohanson/database-security/blob/main/labs/02-logins-users-entra/README.md#external-principal) · [Permission tests](https://github.com/andy-ohanson/database-security/blob/main/labs/03-permissions-and-roles/README.md#documented-results)
- **Row-level security.** I tested a policy on 20 fictional clinic appointments. One doctor could see all 20 rows with the policy off and only 12 assigned rows after I restored it. [Policy comparison](https://github.com/andy-ohanson/database-security/blob/main/labs/azure-sql-row-level-security/README.md#policy-comparison-and-final-state)

## Technical skills

- **Security** — Cisco ASA, VLANs, static routing, ICMP inspection, ACLs, file integrity monitoring, access auditing, role-based access control, Microsoft Entra and SQL injection testing
- **Cloud and DevOps** — AWS CloudFormation, IaC, EC2, Auto Scaling, ECS Fargate, Application Load Balancer, CloudWatch, Docker, Docker Compose, Docker Hub, GitHub Actions, Kali Linux and Windows
- **Software Development** — Python, Django, Java, Spring Boot, JavaScript, React, REST APIs and unit testing with `unittest`
- **Databases** — Azure SQL Database, T-SQL, stored procedures, row-level security and SQLite
