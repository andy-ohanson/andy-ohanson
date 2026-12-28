# Hi, I’m Andy Ohanson

I’m studying **Computer Programming and Analysis at Humber** and looking for a **May 2027 internship or co-op** in cybersecurity, cloud security or software development. **April 2027 - expected graduation**

My previous IT support experience shapes how I investigate security issues. I reproduce the problem, check what changed and verify the fix. My recent labs focus on file integrity and database access controls.

## Featured projects

### [Network Security Labs](https://github.com/andy-ohanson/network-security-labs)

- **SHA-256 file integrity.** In Kali Linux, I verified four files against a baseline. After a simulated incident, the checksum check flagged a modified configuration and a missing policy. Comparing filenames revealed a new file the checksum check skipped. [Terminal results](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/evidence/verification.png) · [Inventory comparison](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/evidence/inventory.png)
- **Python automation.** The portfolio scripts reproduce the hash experiments and classify files as unchanged, modified, missing or untracked. [Python verifier](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/scripts/file_integrity.py) · [Verified findings](https://github.com/andy-ohanson/network-security-labs/blob/main/labs/03-hash-functions-file-integrity/results/findings.md)
- **Automated testing.** All **16 unit tests passed** on both Windows and Ubuntu in GitHub Actions. [Windows run](https://github.com/andy-ohanson/network-security-labs/actions/runs/52314510997/job/161793187772) · [Ubuntu run](https://github.com/andy-ohanson/network-security-labs/actions/runs/52314510997/job/161793188379)

### [Azure SQL Database Security](https://github.com/andy-ohanson/database-security)

- **SQL injection prevention.** I replaced string concatenation with static SQL and typed parameters. The same injected name search returned three rows before the fix and zero afterward. [Before and after results](https://github.com/andy-ohanson/database-security/blob/main/labs/05-stored-procedures-sql-injection/README.md#evidence-checklist)
- **Microsoft Entra and least privilege.** I verified an external database identity and tested role permissions. Support users could retrieve pay bands through a stored procedure while direct salary queries were denied. [Entra evidence](https://github.com/andy-ohanson/database-security/blob/main/labs/02-logins-users-entra/README.md#external-principal) · [Permission tests](https://github.com/andy-ohanson/database-security/blob/main/labs/03-permissions-and-roles/README.md#documented-results)
- **Row-level security.** I tested a policy on 20 fictional clinic appointments. One doctor could see all 20 rows with the policy off and only 12 assigned rows after I restored it. [Policy comparison](https://github.com/andy-ohanson/database-security/blob/main/labs/azure-sql-row-level-security/README.md#policy-comparison-and-final-state)

## Technical skills

- **Security** — File integrity monitoring, access auditing, role-based access control and SQL injection testing
- **Development** — Python, T-SQL, stored procedures, AWS, Docker, Java, Spring Boot, JavaScript, Django and React, unit testing with `unittest` and GitHub Actions
- **Platforms** — Kali Linux, Windows, Azure SQL Database and Microsoft Entra
