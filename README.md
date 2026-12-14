# StellarTech — Active Directory Security & Resilience Lab

![Windows Server 2022](https://img.shields.io/badge/Windows%20Server-2022-2563EB) ![Active Directory](https://img.shields.io/badge/Active%20Directory-AD%20DS-2563EB) ![Lab status](https://img.shields.io/badge/Lab%20status-Recovery%20validation%20open-D97706)

**Hands-on cybersecurity training project | Jedha | December 2026**

Designed and implemented a departmental identity and access management environment for a fictional technology company in an isolated GNS3 lab. The project demonstrates Active Directory administration, least-privilege access, Group Policy enforcement and authentication resilience during a simulated domain controller outage.

> **Status:** Core implementation and selected access-control tests completed. Initial AD replication and authentication during a DC1 outage were demonstrated. DC1 was restarted, but post-restart replication was not restored/validated at the stopping point. Bonus drive mapping was intentionally omitted. This is not a production-ready or fully validated high-availability deployment.

## Architecture

![StellarTech lab architecture](docs/architecture.svg)

| Component | Address | Role |
|---|---|---|
| pfSense | 192.168.1.1 | Lab gateway / firewall |
| DC1 | 192.168.1.10 | AD DS, DNS, Global Catalog, FSMO roles |
| DC2 | 192.168.1.11 | Additional writable DC, DNS, Global Catalog |
| SRV1 | 192.168.1.102 (DHCP observed) | Domain member, SMB file server and user test host |

Domain: `stellar.local` · LAN: `192.168.1.0/24` · Windows Server 2022 · GNS3.

## Identity and access management

The directory was organized into seven custom OUs: Stellar Teams (parent of Engineering, Marketing and HR), Servers, Groups and Policies. The Policies OU is organizational only; GPOs are stored in the domain and linked to the appropriate scope.

| Department | Accounts | Global group | Domain-local group |
|---|---|---|---|
| Engineering | anakin, ahsoka, obiwan | GG_Engineering | DL_Share_Engineering |
| Marketing | padme, leia | GG_Marketing | DL_Share_Marketing |
| HR | monmothma | GG_HR | DL_Share_HR |

Applied AGDLP: **Accounts → Global groups → Domain Local groups → Permissions**. Permissions are assigned to role/resource groups rather than directly to individual accounts.

[Group membership evidence](evidence/01-agdlp-group-membership.png)

## File server security

Each department receives Modify at NTFS level and Change at SMB level on its own share (`share_engineering`, `share_marketing`, `share_hr`). Administrators and SYSTEM retain the necessary NTFS Full Control; the SMB ACL grants administrator Full Control and department-group Change. Inheritance is removed from departmental directories. The wallpaper share is readable by Authenticated Users.

- Engineering write test: [file created](evidence/04-engineering-write-test.png).
- Cross-department negative test: [HR access denied](evidence/05-hr-access-denied.png).
- [NTFS ACLs](evidence/02-ntfs-permissions.png) and [SMB ACLs](evidence/03-smb-permissions.png).

Only the observed Engineering positive and HR negative user tests are claimed; a complete department-by-department authorization matrix was not executed/documented.

## Group Policy

| GPO | Scope | Settings / observations |
|---|---|---|
| WallpaperPolicy | Stellar Teams | Corporate JPG from the read-only wallpaper share; displayed in user session |
| SecurityPolicy | Stellar Teams | Control Panel, interactive Command Prompt and Registry Editor restricted; batch processing left enabled |
| PasswordPolicy | Domain root, link order 1 | Minimum 8 characters, complexity enabled, lockout after 5 failed attempts, duration/reset 30 minutes |

The 8-character minimum reflects the training requirements, not a modern production password baseline. The UI restrictions are administrative controls, not a comprehensive application-control or privilege boundary. The lockout threshold was read back from AD; deliberate lockout was not tested.

[Policy evidence and user tests](evidence/README.md)

## Resilience and validation

DC2 was promoted as an additional writable controller with DNS and Global Catalog. SRV1 was configured to use DC1 and DC2 as DNS servers. Initial replication reported 0/5 failures for both source and destination controllers. DC2 passed Connectivity and Advertising checks, served DNS records and exposed SYSVOL/NETLOGON.

During a controlled shutdown of DC1, SRV1 found DC2 using the domain controller locator. A separate PowerShell session started under the domain account anakin, with a newly timestamped Kerberos TGT (AES-256). This supports continued authentication during the outage; the exact ticket-issuing KDC was not separately captured and a full interactive console sign-in was not repeated for this outage test.

| Test | Outcome |
|---|---|
| Initial AD replication | PASS — 0 failures |
| DC2 DNS / SYSVOL / NETLOGON | PASS — observed |
| DC2 Connectivity / Advertising | PASS |
| DC1 outage / DC2 discovery | PASS |
| Domain account process + new TGT during outage | PASS — observed; issuer not separately verified |
| DC1 restart, network and services | PASS |
| Post-restart AD replication | OPEN — RPC 1722 / DNS 8524 |
| Engineering P: drive bonus | Not attempted |

[Initial replication](evidence/14-replication-before-failover.png) · [Failover discovery](evidence/18-dc-locator-failover.png) · [Kerberos evidence](evidence/19-kerberos-authentication.png) · [Recovery issue](evidence/21-replication-recovery-issue.png)

## Troubleshooting and lessons learned

See [recovery incident notes](docs/recovery-incident.md) for the observed failure, diagnostic reasoning and remaining validation. Availability of a VM, network reachability, service health, DNS resolution and successful AD replication are separate checks. A successful failover does not prove successful failback.

## Skills demonstrated

Active Directory Domain Services · DNS · GPO · AGDLP · RBAC · least privilege · NTFS · SMB · PowerShell · Kerberos · Windows Server administration · resilience testing · incident documentation.

## Repository scope

- `docs/architecture.svg` — architecture diagram, not a live configuration export.
- `docs/recovery-incident.md` — technical findings and open issue.
- `evidence/` — selected lab screenshots and evidence index.

Authorized cybersecurity training environment only. This independent portfolio documents my implementation and observations; it does not redistribute the Jedha course, credentials, lab images or solution files. No live production targets were involved. All published evidence has been reviewed for sensitive information. Testing was conducted exclusively within an authorized cybersecurity training environment.
