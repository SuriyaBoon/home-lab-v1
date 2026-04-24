\# Home Lab v1 — Windows Server 2025 Active Directory



A complete Active Directory home lab built with VMware Workstation Pro, featuring a domain controller, client workstation, Group Policy configuration, and end-to-end verification.



\## Objective



Simulate a small-business IT environment to practice:

\- Active Directory Domain Services deployment

\- User, group, and OU management at scale

\- Group Policy Object design, linking, and troubleshooting

\- Domain client workstation onboarding

\- Real-world troubleshooting scenarios



\## Architecture



\### Infrastructure



| Component | Role | IP Address | OS |

|-----------|------|------------|-----|

| DC01 | Domain Controller, DNS | 192.168.50.10 | Windows Server 2025 |

| PC01 | Domain-joined client | DHCP | Windows 11 Enterprise |



\### Network



\- \*\*VMnet1 (Host-only)\*\* `192.168.50.0/24` — Internal lab LAN (AD + clients)

\- \*\*VMnet8 (NAT)\*\* — DC01 internet access for updates only



!\[VMware Library](screenshots/01-infrastructure/01-vmware-library.png)



!\[Server Manager on DC01](screenshots/01-infrastructure/02-server-manager.png)



\## Domain Structure



Forest: \*\*corp.local\*\* | NetBIOS: \*\*CORP\*\*



corp.local

└── Corp

├── Finance   (Users, Groups)

├── HR        (Users, Groups)

├── IT        (Users, Groups)

├── Marketing (Users, Groups)

├── Sales     (Users, Groups)

├── Disabled Users

├── Servers

└── Workstations



\- \*\*10 test users\*\* distributed across 5 departments

\- \*\*5 security groups\*\* (`grp-\[Dept]-All`) with automated membership

\- \*\*AGDLP-ready\*\* structure for future permission delegation



!\[Corp OU Overview](screenshots/02-active-directory/01-corp-ou-overview.png)



\### Users by Department



| Department | Users |

|------------|-------|

| IT | Somchai Jaidee, Suda Kaewthong |

| Sales | Anan Srisuk, Natcha Wongsa |

| HR | Kritsada Boonmee, Pim Lertpong |

| Finance | Ploy Suksan, Tanawat Pongsak |

| Marketing | Mana Rakdee, Nong Thongchai |



!\[IT Department Users](screenshots/02-active-directory/02-it-department.png)



!\[Sales Department Users](screenshots/02-active-directory/03-sales-department.png)



\### Client Workstation Joined



PC01 successfully joined the domain and appears in the Computers container:



!\[PC01 Joined Domain](screenshots/02-active-directory/07-computers-pc01-joined.png)



\## Group Policy Objects



Three GPOs linked to the `Corp` OU, applying to all department users:



| Link Order | GPO Name | Purpose |

|:----------:|----------|---------|

| 1 | GPO-LockScreen-10min | Auto-lock screen after 10 minutes idle with password protection |

| 2 | GPO-MapDrive-S | Map `S:\\` drive to `\\\\dc01\\Company` shared folder |

| 3 | GPO-Wallpaper | Corporate standardized desktop wallpaper |



!\[GPO Links to Corp OU](screenshots/03-group-policy/01-gpo-links-to-corp-ou.png)



\### GPO #1 — Lock Screen Policy



Enforces screen saver with password protection after 600 seconds of inactivity:



!\[Lock Screen Settings](screenshots/03-group-policy/02-gpo-lockscreen-settings.png)



\### GPO #2 — Mapped Drive



Uses Group Policy Preferences to map `\\\\dc01\\Company` as drive `S:` for all domain users:



!\[Map Drive Properties](screenshots/03-group-policy/03-gpo-mapdrive-properties.png)



\### GPO #3 — Desktop Wallpaper



Uses UNC path (`\\\\dc01\\Company\\wallpaper.jpg`) so all domain clients can fetch the file:



!\[Wallpaper UNC Path](screenshots/03-group-policy/05-gpo-wallpaper-unc-path.png)



\## Verification



All GPOs verified from PC01 using domain user `corp\\nwongsa` (Natcha Wongsa, Sales Manager):



\### Domain Login



!\[whoami output](screenshots/04-verification/01-whoami-domain-user.png)



\### Applied Group Policies



`gpresult /r` confirms all three GPOs applied successfully, and the user is a member of the expected `grp-Sales-All` security group:



!\[gpresult output](screenshots/04-verification/02-gpresult-applied-gpos.png)



\### Mapped Drive Working



The `S:` drive labeled "Company Share" is automatically mapped at logon:



!\[Mapped Drive Success](screenshots/04-verification/03-mapped-drive-success.png)



\## Troubleshooting — Real Issues Solved



This lab produced several real-world problems that are valuable IT Support experience:



\### 1. Multi-homed DC causing DNS registration issues



\*\*Symptom:\*\* PC01 could not authenticate to the domain even though ping worked.



\*\*Root cause:\*\* DC01 had two network adapters (NAT + Host-only) and registered both IPs in DNS. Clients on the Host-only network sometimes tried to reach the DC via the unreachable NAT IP.



\*\*Fix:\*\*

```powershell

\# On DC01 — disable DNS auto-registration on the NAT adapter

Set-DnsClient -InterfaceAlias "Ethernet0" -RegisterThisConnectionsAddress $false



\# Remove stale DNS records

Get-DnsServerResourceRecord -ZoneName "corp.local" -RRType A |

&#x20;   Where-Object { $\_.RecordData.IPv4Address.IPAddressToString -ne "192.168.50.10" } |

&#x20;   ForEach-Object { Remove-DnsServerResourceRecord -ZoneName "corp.local" -InputObject $\_ -Force }

```



\*\*Lesson:\*\* Domain controllers should be single-homed or have DNS registration carefully managed per adapter.



\### 2. GPO Wallpaper not applying — local path vs UNC path



\*\*Symptom:\*\* Wallpaper GPO was enabled, linked correctly, but clients did not receive the wallpaper.



\*\*Root cause:\*\* Wallpaper path was set to `C:\\Shares\\Company\\wallpaper.jpg` (a local path on DC01). When PC01 processed the GPO, it looked for that file on its own `C:\\` drive — which did not exist.



\*\*Fix:\*\* Changed path to UNC format: `\\\\dc01\\Company\\wallpaper.jpg`



\*\*Lesson:\*\* Any GPO that references a file (wallpaper, logon script, MSI, folder redirection) must use a UNC path so every client can reach it over the network.



\### 3. Hidden file extensions created silent `.jpg.png` failure



\*\*Symptom:\*\* Wallpaper file existed at the correct UNC path, but GPO still did not work.



\*\*Root cause:\*\* Windows hides file extensions by default. The file was actually named `wallpaper.jpg.png` — a PNG with `.jpg` in the middle of the name. GPO was looking for `wallpaper.jpg`.



\*\*Fix:\*\* Enabled "Show file extensions" in File Explorer, then re-verified with PowerShell:

```powershell

Get-ChildItem "C:\\Shares\\Company"

```



\*\*Lesson:\*\* Always show file extensions when managing files referenced by scripts or policies.



\### 4. Built-in Administrator not receiving GPOs



\*\*Symptom:\*\* Logged in as `corp\\Administrator` on PC01 but wallpaper did not change. Same GPO worked for regular users.



\*\*Root cause:\*\* The built-in Administrator account lives in `CN=Users` (a default Active Directory container), not in an Organizational Unit. GPOs linked to `OU=Corp` do not apply to objects in `CN=Users`.



\*\*Fix:\*\* Tested using `corp\\nwongsa` (located in `OU=Users,OU=Sales,OU=Corp,...`) — GPOs applied immediately.



\*\*Lesson:\*\* Understand the difference between `CN=` containers (built-in, cannot link GPOs) and `OU=` organizational units (GPOs apply here). This is one of the most common GPO troubleshooting scenarios.



\## Tech Stack



\- \*\*Hypervisor:\*\* VMware Workstation Pro

\- \*\*Server OS:\*\* Windows Server 2025 Evaluation

\- \*\*Client OS:\*\* Windows 11 Enterprise Evaluation

\- \*\*Automation:\*\* PowerShell 5.1 / 7

\- \*\*Services:\*\* Active Directory Domain Services, DNS, SMB file share, Group Policy



\## What I Learned



\- AD forest and domain architecture, and the critical role of DNS

\- OU design strategies for GPO scoping and future delegation

\- GPO processing order (LSDOU: Local → Site → Domain → OU) and why it matters

\- PowerShell for bulk AD operations (users, groups, OUs, password management)

\- Virtual networking concepts (NAT vs Host-only) and multi-homed server pitfalls

\- Practical troubleshooting using `gpresult`, `nslookup`, `Get-DnsServerResourceRecord`, and Event Viewer



\## Next Steps



\- \[ ] PowerShell automation library (`powershell-it-toolkit`) — onboarding, offboarding, password reset, stale account cleanup

\- \[ ] File server VM with DFS namespaces

\- \[ ] WSUS deployment for centralized patch management

\- \[ ] Monitoring with Zabbix or PRTG

\- \[ ] Integrate with Microsoft 365 tenant (hybrid identity)

\- \[ ] Backup strategy using Veeam Community Edition



\---



Built as part of my IT Support portfolio. Feedback welcome — feel free to open an Issue.

