# Active Directory Home Lab

Active Directory home lab demonstrating Windows Server administration, networking, security, and IT troubleshooting.

## Project Overview

This project simulates an enterprise IT environment using Windows Server 2025 and Windows 11 Pro virtual machines. The purpose of this lab is to develop hands-on experience in system administration, network configuration, Active Directory, security, and technical troubleshooting.

## Technologies Used

- Oracle VirtualBox
- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Group Policy Management (GPMC)
- File Server Resource Manager (FSRM)
- Windows PowerShell
- Command Prompt
- Windows Defender Firewall
- SMB and NTFS Permissions
- IPv4 and TCP/IP
- ICMP

## Network Architecture

**Devices:** DC01, FS01, PC01, PC02

**Operating Systems:** Windows Server 2025, Windows 11 Pro

**IP Addresses:**

- DC01 (Domain Controller/DNS): 192.168.56.10
- FS01 (File Server): 192.168.56.20
- PC01 (Workstation): 192.168.56.21
- PC02 (Workstation): 192.168.56.22

**Network:** 192.168.56.0/24

**Subnet Mask:** 255.255.255.0

**Internal Network:** AD-LAB

**Network Type:** Isolated Virtual LAN

## Phase 1: Virtual Machine Deployment

- Created three initial virtual machines using Oracle VirtualBox.
- Installed Windows Server 2025.
- Installed Windows 11 Pro on two client workstations.
- Configured virtual hardware and operating system settings.

## Phase 2: Network Configuration

- Established an isolated internal network.
- Assigned static IPv4 addresses.
- Configured preferred DNS addresses.
- Verified network settings using `ipconfig /all`.
- Configured Windows Firewall inbound ICMPv4 rules.
- Successfully tested connectivity between all three initial virtual machines.

## Phase 3: Active Directory and DNS Deployment

- Installed Active Directory Domain Services (AD DS).
- Promoted DC01 to a domain controller and created a new Active Directory forest.
- Installed and configured Domain Name System (DNS) services.
- Configured forward and reverse lookup zones.
- Verified DNS records, including A, PTR, and SRV records.
- Verified domain controller discovery and DNS resolution using `nslookup`.
- Validated Active Directory and DNS functionality.

## Phase 4: Domain Integration and Identity Management

- Joined Windows 11 Pro workstations to the Active Directory domain.
- Created Organizational Units (OUs) for IT, Finance, Human Resources, and Sales departments.
- Created and managed domain user accounts and security groups.
- Assigned users to appropriate departmental security groups.
- Organized user and computer objects within Active Directory.
- Verified domain authentication using standard user accounts.
- Implemented role-based access control and least-privilege principles.

## Phase 5: Group Policy Administration

- Created and configured Group Policy Objects (GPOs).
- Linked GPOs to appropriate Organizational Units.
- Configured user restrictions and departmental security policies.
- Managed user and computer configuration settings.
- Refreshed Group Policy settings using `gpupdate /force`.
- Verified applied policies using `gpresult /r` and HTML reports.
- Troubleshot Group Policy application issues using domain test accounts.

## Phase 6: File Sharing and Access Control

- Configured shared network resources and departmental access permissions.
- Managed access through Active Directory security groups.
- Configured SMB share permissions and NTFS file system permissions.
- Applied least-privilege principles to restrict unauthorized resource access.
- Tested resource accessibility using departmental user accounts.
- Verified permission enforcement and group-based authorization.

## Phase 7: File Server and Storage Administration

- Deployed a dedicated Windows Server 2025 file server named FS01.
- Configured static IPv4 addressing and DNS settings.
- Joined FS01 to the Active Directory domain.
- Installed File Server and File Server Resource Manager (FSRM) roles.
- Created five centralized network shares for IT, Finance, Human Resources, Sales, and Public resources.
- Implemented the AGDLP security model using global and domain local security groups.
- Created 10 domain local security groups to manage resource-specific permissions.
- Configured SMB and NTFS permissions through security group nesting.
- Enabled Access-Based Enumeration (ABE) to restrict unauthorized resource visibility.
- Verified network share configurations using PowerShell.
- Automated network drive mappings through Group Policy Preferences.
- Configured departmental drive mappings using item-level targeting.
- Implemented five storage quotas and configured utilization warning thresholds.
- Configured file screening policies to restrict unauthorized file types.
- Tested file screening and storage quota enforcement.
- Generated user-specific storage utilization reports.
- Verified storage recovery following the removal of temporary test files.

## Troubleshooting Experience

**APIPA Addressing Issue**

- The server initially displayed a 169.254.x.x address. I resolved the issue by correcting the static IPv4 configuration and verifying the assigned address using Command Prompt.

**ICMP Connectivity Issue**

- Initial ping tests resulted in request timeouts. I identified Windows Firewall as the cause and enabled the appropriate inbound ICMPv4 rules without disabling the firewall. Subsequent connectivity tests were successful.

**Virtual Machine Boot Failure**

- I encountered boot failures during operating system installation. I reviewed UEFI settings, verified ISO mounting, and selected the appropriate boot device to successfully complete installation.

**DNS Resolution Issue**

- I encountered domain resolution errors while configuring network services. I verified the preferred DNS server address, reviewed DNS records, and used `nslookup` to confirm successful domain resolution.

**Domain Controller Discovery Issue**

- While configuring FS01, I received a non-existent domain error. I investigated DNS configuration and verified Active Directory SRV records, confirming that the domain controller was advertising LDAP services on port 389.

**Group Policy Application Issue**

- Expected Group Policy Objects were not appearing in policy result reports. I reviewed Organizational Unit placement, policy links, and user authentication context. I refreshed Group Policy settings and verified successful policy application.

**Command Prompt Access Restriction**

- While testing a departmental user account, I was unable to access Command Prompt. I confirmed that the restriction was consistent with the configured Group Policy settings.

**Network Share Accessibility Issue**

- Departmental network shares were unavailable from a domain workstation. I determined that FS01 was offline. After restoring server availability, I verified access to the Finance and Public network shares.

**File Screening Configuration Issue**

- I encountered an invalid file screen path error while configuring File Server Resource Manager. I reviewed the configured folder path, corrected the configuration, and verified successful file screening enforcement.

**File Type Restriction Validation**

- I tested restricted file types within a departmental shared folder and received an access denial. I verified that the file screening policy was successfully preventing unauthorized file storage.

**Storage Quota Enforcement Issue**

- A domain user received an insufficient disk space error despite FS01 having approximately 63 GB of available storage. I investigated the configured FSRM quotas and confirmed that the departmental storage limit was responsible for the error.

**Storage Utilization and Recovery**

- I reviewed storage utilization warnings and generated a user-specific storage report to identify file ownership and storage consumption. After removing temporary test files, I verified that departmental quota utilization returned to 0%.
