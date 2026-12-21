# Enterprise Active Directory Home Lab

**Carlos Toro · Systems Administration | Networking | Cybersecurity**

A hands-on enterprise infrastructure project built from the ground up using Windows Server 2025, Windows 11 Pro, and Oracle VirtualBox. The environment simulates a small organization's centralized identity management, network services, file access, administrative automation, backup and recovery, and security hardening.

| Project period | Infrastructure | Platform | Status |
|---|---|---|---|
| November 29 – December 20, 2026 | 4 virtual machines | Windows Server 2025 / Windows 11 Pro | 12 infrastructure phases completed |

> This is an independent, isolated learning lab, not a production network. The infrastructure build is complete; additional help desk simulations and ongoing validation are future practice.

## Contents

- [Project highlights](#project-highlights)
- [Network architecture](#network-architecture)
- [Technologies](#technologies)
- [Implementation phases](#implementation-phases)
- [Access control and Group Policy](#access-control-and-group-policy)
- [PowerShell automation](#powershell-automation)
- [Backup and recovery](#backup-and-recovery)
- [Security hardening](#security-hardening)
- [Troubleshooting case studies](#troubleshooting-case-studies)
- [Validation and limitations](#validation-and-limitations)
- [Skills demonstrated](#skills-demonstrated)

## Project highlights

| Infrastructure | Identity & access | Operations & security |
|---|---|---|
| 1 Active Directory domain | 4 departmental organizational structures | 9 PowerShell automation scripts |
| 2 Windows servers | 5 SMB network shares | 3 scheduled administrative tasks |
| 2 Windows workstations | 10 resource-specific domain local groups | 2 dedicated backup volumes |
| 1 isolated virtual LAN | Centralized Group Policy administration | DHCP, endpoint protection and security auditing |

## Network architecture

The lab uses an isolated VirtualBox internal network. Servers retain static addresses, while clients use DHCP reservations.

```mermaid
flowchart TD
    LAN["AD-LAB · 192.168.56.0/24"]
    DC["DC01<br/>Windows Server 2025<br/>AD DS · DNS · DHCP<br/>192.168.56.10"]
    FS["FS01<br/>Windows Server 2025<br/>SMB · NTFS · FSRM<br/>192.168.56.20"]
    P1["PC01<br/>Windows 11 Pro<br/>DHCP: 192.168.56.110"]
    P2["PC02<br/>Windows 11 Pro<br/>DHCP: 192.168.56.111"]
    LAN --- DC
    LAN --- FS
    LAN --- P1
    LAN --- P2
    DC -. "System state backup" .-> B1["80 GB backup disk"]
    FS -. "Shared file backup" .-> B2["80 GB backup disk"]
```

| Device | Operating system | Role | IPv4 address | Assignment |
|---|---|---|---|---|
| DC01 | Windows Server 2025 | Domain controller, DNS and DHCP | `192.168.56.10` | Static |
| FS01 | Windows Server 2025 | Domain-joined enterprise file server | `192.168.56.20` | Static |
| PC01 | Windows 11 Pro | Domain-joined workstation | `192.168.56.110` | DHCP reservation |
| PC02 | Windows 11 Pro | Domain-joined workstation | `192.168.56.111` | DHCP reservation |

| Network parameter | Configuration |
|---|---|
| Active Directory domain | `corp.example.test` |
| Virtual network | `AD-LAB` |
| Network / subnet mask | `192.168.56.0/24` / `255.255.255.0` |
| DHCP allocation range | `192.168.56.100–192.168.56.199` |
| Exclusion range | `192.168.56.190–192.168.56.199` |
| DNS server supplied to clients | `192.168.56.10` |
| Lease duration | 8 days |
| Default gateway | None — isolated lab |

## Technologies

| Area | Technologies and tools |
|---|---|
| Virtualization | Oracle VirtualBox, VDI disks, VM snapshots |
| Operating systems | Windows Server 2025, Windows 11 Pro |
| Identity management | AD DS, Active Directory Administrative Center, ADUC, Kerberos |
| Networking | IPv4, TCP/IP, ICMP, DNS, DHCP |
| Policy management | Group Policy Management Console, Group Policy Preferences, item-level targeting |
| File services | SMB, NTFS, FSRM, access-based enumeration |
| Automation | Windows PowerShell 5.1, ActiveDirectory module, CSV, Task Scheduler, CIM |
| Recovery | Windows Server Backup, wbadmin, AD Recycle Bin |
| Endpoint security | Microsoft Defender Antivirus, Windows Defender Firewall, Windows LAPS |
| Diagnostics | dcdiag, nltest, nslookup, Resolve-DnsName, gpresult, ipconfig, Test-NetConnection, Event Viewer |

## Implementation phases

The phase numbering follows the original project documentation.

| Phase | Objective | Key implementation |
|---|---|---|
| 01 | Virtual machine deployment | Installed Windows Server and Windows client systems; configured virtual hardware and operating systems. |
| 02 | Network configuration | Built the isolated LAN, assigned IPv4 addressing, configured DNS clients and validated ICMP connectivity. |
| 03 | Active Directory and DNS | Promoted DC01, established the domain, configured forward and reverse lookup zones, and verified A, PTR and SRV records. |
| 04 | Domain integration and identity management | Joined workstations to the domain; created users, departmental OUs and global security groups; verified authentication. |
| 05 | Group Policy administration | Applied standard-user restrictions and department-specific policies; reviewed policy scope and application. |
| 06 | File sharing and access control | Practiced SMB and NTFS permission management and group-based resource access. |
| 07 | File server and storage administration | Deployed FS01, implemented AGDLP, created five shares and automatic drive maps, and tested FSRM quotas and screening. |
| 08 | PowerShell administration and automation | Automated onboarding, group assignments, account reporting, service monitoring, and security event reporting. |
| 09 | Backup and disaster recovery | Provisioned dedicated backup volumes, implemented system state and file backups, practiced file and AD object recovery, and scheduled backups. |
| 10 | DHCP configuration | Installed and authorized DHCP, configured a scope, exclusions, DNS options and reservations; migrated both clients from static to reserved dynamic addressing. |
| 11 | Windows Update management | Deployed workstation update policies, audited installed hotfixes and generated patch inventory reports. |
| 12 | Advanced security hardening | Configured domain authentication policies, centralized audit settings, Defender, firewall logging, delegated administration and Windows LAPS. |

<details>
<summary><strong>Infrastructure build and identity management (Phases 1–6)</strong></summary>

- Installed server and workstation operating systems and isolated their network adapters from production networks.
- Validated IPv4 configuration, ICMP connectivity, DNS records and domain controller discovery.
- Organized departmental users and groups for Finance, HR, IT and Sales.
- Joined PC01 and PC02 to the domain and verified standard-user authentication.
- Applied user restrictions and departmental security policies through GPOs.
- Used security groups rather than individual user permissions to manage shared resources.

</details>

<details>
<summary><strong>Enterprise file services (Phase 7)</strong></summary>

- Deployed FS01 as a dedicated Windows Server 2025 file server in the Servers OU.
- Installed File Server and File Server Resource Manager (FSRM).
- Implemented the AGDLP permission model with ten read/write and read-only domain local groups.
- Configured SMB share permissions, NTFS permissions and access-based enumeration.
- Deployed departmental network drive mappings with Group Policy Preferences and item-level targeting.
- Configured auto-applied 500 MB hard quotas with 85% event-log warning thresholds.
- Configured active file screening for selected executable and media file types.
- Verified allowed file creation, blocked file extensions and quota enforcement.

</details>

<details>
<summary><strong>Administration, automation and resilience (Phases 8–11)</strong></summary>

- Provisioned five sample employees from CSV input using PowerShell, including duplicate detection and error handling.
- Automated departmental group assignment and corrected malformed CSV input.
- Generated AD account, security event, service health and patch inventory reports.
- Created scheduled reporting and backup tasks, and verified backup creation.
- Practiced restoring a deleted file and an AD test account using the Recycle Bin.
- Confirmed both workstation DHCP reservations became active.
- Applied a dedicated Windows Update GPO to the Workstations OU rather than the entire domain.

</details>

<details>
<summary><strong>Security baseline (Phase 12)</strong></summary>

- Configured domain password length, password history and account lockout requirements.
- Centralized advanced auditing for authentication, account management, policy changes, privilege use and process creation.
- Configured endpoint protection and performed antivirus verification.
- Enabled all Windows Firewall profiles and validated logging of allowed and dropped traffic.
- Created a separate privileged-account OU and delegated password-reset permissions without granting Domain Admins membership.
- Configured native Windows LAPS for workstation password management.
- Revalidated domain services, mapped drives and departmental resource access.

</details>

## Access control and Group Policy

### Organizational structure

```text
corp.example.test
├── Domain Controllers
│   └── DC01
├── Servers
│   └── FS01
├── Workstations
│   ├── PC01
│   └── PC02
├── Finance
│   ├── Users
│   └── Groups
├── HR
│   ├── Users
│   └── Groups
├── IT
│   ├── Users
│   └── Groups
├── Sales
│   ├── Users
│   └── Groups
├── Security Groups
└── Privileged Accounts
```

### AGDLP: Accounts → Global Groups → Domain Local Groups → Permissions

```mermaid
flowchart LR
    A["Finance user"] --> G["Finance_Security<br/>Global"]
    G --> D["DL_Finance_RW<br/>Domain local"]
    D --> P["Finance share<br/>SMB Change + NTFS Modify"]
    G --> PUB["DL_Public_RW"]
    PUB --> PS["Public share"]
```

This approach allows employees to inherit access through their departmental roles. Resource permissions are assigned to domain local groups instead of individual user accounts.

| Resource | UNC path | Drive | Authorized read/write group |
|---|---|---|---|
| Finance | `\\FS01\Finance` | F: | `DL_Finance_RW` |
| HR | `\\FS01\HR` | H: | `DL_HR_RW` |
| IT | `\\FS01\IT` | I: | `DL_IT_RW` |
| Sales | `\\FS01\Sales` | S: | `DL_Sales_RW` |
| Public | `\\FS01\Public` | P: | `DL_Public_RW` |

Each resource also has a corresponding `_RO` group configured for read-only access. The Public read/write group includes all four departmental global groups.

| Permission tier | SMB | NTFS |
|---|---|---|
| Administrators | Full Control | Full Control |
| Department RW group | Change | Modify |
| Department RO group | Read | Read & Execute |
| SYSTEM | Not required for remote share access | Full Control |

### Group Policy design

| Policy | Intended scope | Purpose |
|---|---|---|
| Standard User Restrictions | Standard users | Limit administrative tools and unauthorized access |
| Departmental security policies | Relevant department OUs | Apply department-specific restrictions |
| Corporate Drive Mapping | Departmental user OUs | Map authorized departmental and Public drives using item-level targeting |
| Corporate Windows Update Policy | Workstations OU | Schedule automatic updates and configure active hours |
| Corporate Advanced Security Auditing | Domain | Centralize advanced audit settings |
| Corporate Endpoint Protection | Domain | Enforce endpoint antivirus protection |
| Corporate Firewall Security | Domain | Enable firewall profiles and traffic logging |
| Corporate Windows LAPS | Workstations OU | Manage workstation local administrator passwords |

## PowerShell automation

Nine scripts were developed within the lab, with reporting kept separate from account-modifying operations.

| Script | Host | Function |
|---|---|---|
| `New-Employees.ps1` | DC01 | Bulk AD user provisioning from CSV input |
| `Assign-Groups.ps1` | DC01 | Automated departmental group assignment |
| `Generate-ADReports.ps1` | DC01 | User, disabled-account and inactive-account reports |
| `Server-HealthCheck.ps1` | DC01 | Operating system, CPU, memory, disk and critical service checks |
| `Security-EventReport.ps1` | DC01 | Event ID and date-based security log reporting |
| `Daily-AdminTasks.ps1` | DC01 | Centralized administrative reporting orchestration |
| `SystemState-Backup.ps1` | DC01 | Scheduled domain controller system state backup |
| `FileServer-Backup.ps1` | FS01 | Scheduled departmental file backup |
| `Patch-Report.ps1` | DC01 | Local hotfix, OS version and update-service inventory |

### Daily administrative workflow

```mermaid
flowchart TD
    T["Task Scheduler · 8 AM"] --> M["Daily-AdminTasks.ps1"]
    M --> A["AD account reports"]
    M --> S["Security event report"]
    M --> H["Server health report"]
    A --> R["C:/Automation/Reports"]
    S --> R
    H --> R
```

### Report inventory

| Report | Administrative use |
|---|---|
| AD-Users.csv | Review accounts, departmental attributes and account status |
| Disabled-Accounts.csv | Identify disabled user accounts |
| Inactive-Accounts.csv | Review potentially inactive accounts |
| Security-Events.csv | Investigate authentication and account changes |
| Server-Health.txt | Review resource utilization and critical service status |
| Installed-Patches.csv | Inventory locally installed hotfixes |
| Windows-Version.csv | Track operating system and build |
| Update-Services.csv | Review Windows Update-related service status |

### Implementation details

- CSV input and `foreach` loops support repeatable bulk operations.
- Duplicate-account checks prevent creating the same employee twice.
- SecureString prompts avoid storing onboarding passwords in plaintext.
- Input trimming prevents trailing spaces from producing incorrect group names.
- Error handling and task result checks identify execution problems.
- Reporting scripts do not modify employee accounts or group memberships.
- Reports contain sensitive operational data and are kept within the lab rather than published here.

## Backup and recovery

Both servers have an additional dynamically allocated 80 GB NTFS backup disk, mounted as `E:` and labeled **Backup**.

| Host | Scheduled task | Daily schedule | Scope |
|---|---|---|---|
| DC01 | Daily Admin Health Check | 8:00 AM | Administrative reports |
| DC01 | Daily System State Backup | 10:00 PM | Active Directory, SYSVOL, registry and system state |
| FS01 | Daily File Server Backup | 11:00 PM | `C:\CompanyShares` |

Recovery exercises included restoring a deleted text file from Windows Server Backup and recovering a deleted AD test user with its group memberships using Active Directory Recycle Bin.

The FS01 scheduled task returned a successful result and a new recoverable backup version was confirmed. Backup availability is also reviewed with `wbadmin get versions`. The virtual disks and snapshots are hosted on the same physical computer, so they do not replace independent or off-site backups.

## Security hardening

| Security control | Lab configuration |
|---|---|
| Domain password policy | 14-character minimum, 24-password history, complexity enabled |
| Account lockout | 5 failed attempts, 15-minute duration and observation window |
| Advanced auditing | Centralized success/failure auditing for selected security events |
| Microsoft Defender | Real-time protection, behavior monitoring and file/attachment scanning |
| Host firewall | All profiles enabled; default inbound block and outbound allow; existing service exceptions preserved |
| Firewall logging | Allowed and dropped traffic, 16 MB log size |
| Privileged administration | Separate delegated help desk account and password-reset permissions scoped to departmental Users OUs |
| Windows LAPS | Workstation-only policy; 20-character password, 30-day rotation and encrypted AD backup configured |
| Storage policy | 500 MB hard quotas, warning thresholds and active file screening |
| Windows Update | Workstation GPO with Sunday 3 AM installation schedule and 8 AM–6 PM active hours |

Security event logs were queried by event ID, time range and severity. Examples include successful/failed logon events (4624/4625), account lockouts (4740), Kerberos pre-authentication failures (4771), process creation (4688), and audit policy changes (4719).

## Troubleshooting case studies

| Incident | Investigation and resolution | Outcome |
|---|---|---|
| APIPA address during initial deployment | Reviewed adapter settings, corrected IPv4 configuration and verified the address. | Restored valid network configuration. |
| ICMP connectivity failure | Identified firewall restrictions and enabled appropriate ICMPv4 rules without disabling the firewall. | Verified connectivity. |
| VM installation boot failure | Reviewed UEFI settings, installation media and boot order. | Completed operating system installation. |
| Domain discovery / DNS failure | Checked server DNS settings, A/SRV records and domain controller discovery. | Verified domain resolution and discovery. |
| Missing Group Policy settings | Reviewed OU placement, GPO scope and applied policy results. | Confirmed intended policy application. |
| Missing Finance/Public drives | Tested share availability and identified that FS01 was powered off. Started the server and signed in again. | Both assigned drives appeared automatically. |
| Bulk employee group assignment failure | Found a trailing space in a CSV department value that produced an invalid group name. Applied `.Trim()` and verified membership. | All five sample users assigned to the intended groups. |
| Missing failed-authentication events | Reviewed effective audit policy and enabled failure auditing for Kerberos Authentication Service and Credential Validation. | Confirmed failed authentication event reporting. |
| Scheduled task lookup error | Compared the registered task name with the command being run. | Corrected the task name and verified execution. |
| Storage quota enforcement | Compared rejected file size with free physical disk space and the configured hard quota. | Verified the 500 MB departmental quota blocked the oversized test file. |
| File screening path / restriction | Corrected the selected folder path and tested renaming an empty text file to a prohibited extension. | Active screening rejected the rename; a warning was recorded. |
| DHCP authorization and client addressing | Reviewed authorization, security groups, active leases and scope statistics; completed MAC-based reservations and renewed the clients. | PC01 and PC02 reached active reservations. |
| Firewall log not created | Verified the logging policy, created the missing log directory, granted the firewall service write permissions and restarted DC01. | Confirmed live ALLOW and DROP entries in pfirewall.log. |

## Validation and limitations

### Verified outcomes

- DC01 successfully advertised core Active Directory services and resolved internal DNS records.
- Both DHCP reservations became active at their intended IP addresses.
- Departmental Finance and Public drive mappings worked after file server availability was restored.
- Standard Finance access and isolation from an unauthorized department share were confirmed during security validation.
- Five sample employees were provisioned and assigned to the correct departmental groups.
- The onboarding script successfully skipped all five accounts when rerun.
- Administrative reports were generated, and the file server's automated backup returned a successful task result and produced a new backup version.
- A 600 MB test file was rejected by the 500 MB hard quota; the server had over 63 GB free.
- Defender's real-time protection and behavior monitoring were verified as active.
- Firewall logging produced actual allowed and dropped DNS traffic entries.

### Known limitations and follow-up

- Intermittent DNS query delays were observed. Later internal A/SRV and DNS diagnostic tests passed; root cause was not conclusively established.
- DCDIAG recorded a recurring SAM/KDC SystemLog event. Core AD tests passed afterwards, but its underlying cause remains unconfirmed.
- One Authentication Policy Change audit setting could not be configured in the editor.
- Earlier Defender preference values differed from the active protection status; effective protection was confirmed, but the preference discrepancy should be reviewed.
- Windows LAPS was configured, but additional evidence of PC02 password backup and delegated password retrieval should be captured. No secrets should be published.
- Windows Update policies and local patch inventory were validated; actual external patch deployment and enterprise-wide compliance were not tested on the isolated network.
- Same-host backup disks and VM snapshots do not provide independent disaster recovery.
- Formal help desk ticket simulations are intentionally deferred as ongoing practice. They are not presented as completed work.

## Skills demonstrated

**Systems administration:** Active Directory, Windows Server, domain integration, Group Policy, DHCP, DNS, file services, administrative delegation, backup and recovery.

**Networking:** IPv4 subnetting, static and dynamic addressing, DNS record validation, DHCP reservations, SMB connectivity, network service troubleshooting.

**Cybersecurity:** Role-based access control, AGDLP, least privilege, security auditing, endpoint protection, firewall management, authentication policies, Windows LAPS and security event analysis.

**Automation:** PowerShell scripting, CSV processing, loops, conditional logic, error handling, account provisioning, monitoring, reporting and scheduled execution.

**Operational troubleshooting:** Reproduce issues, collect diagnostic evidence, identify the root cause where possible, apply targeted corrections, verify the result and document remaining risks.

---

This lab was designed and configured as an independent technical learning project to develop practical skills for systems administration, IT infrastructure and cybersecurity roles. It remains available for future troubleshooting exercises and further security improvements.
