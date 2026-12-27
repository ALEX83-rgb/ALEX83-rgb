<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&color=0:0d1117,50:00ff9c,100:0d1117&height=260&section=header&text=JAINAM%20SHAH&fontSize=70&fontColor=00ff9c&animation=twinkling&fontAlignY=38&desc=%5B%20DFIR%20%C2%B7%20SOC%20%C2%B7%20NETWORK%20%26%20CLOUD%20SECURITY%20%5D&descAlignY=60&descSize=20" />

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&duration=2800&pause=700&color=00FF9C&background=0D111700&center=true&vCenter=true&width=820&height=50&lines=%3E+INITIALIZING+ANALYST+PROFILE...;%3E+Detect+%E2%86%92+Investigate+%E2%86%92+Contain+%E2%86%92+Document;%3E+Hunting+persistence+in+Windows+startup+artifacts;%3E+Building+zero-trust+VPN+tunnels+with+WireGuard;%3E+Hardening+AWS+IAM%2C+VPC+%26+Cloud+Security+labs;%3E+STATUS%3A+AVAILABLE+FOR+INTERNSHIP+%F0%9F%9F%A2)](https://git.io/typing-svg)

![Visitors](https://komarev.com/ghpvc/?username=ALEX83-rgb&label=CASE+FILE+VIEWS&color=00ff9c&style=for-the-badge&labelColor=0d1117)
![Status](https://img.shields.io/badge/STATUS-OPEN_TO_WORK-00ff9c?style=for-the-badge&labelColor=0d1117)
![Clearance](https://img.shields.io/badge/ROLE-CYBER_%7C_CLOUD_SECURITY_TRAINEE-00ff9c?style=for-the-badge&labelColor=0d1117)

</div>

```text
╔══════════════════════════════════════════════════════════════════════╗
║  CASE FILE  : JS-2027-CYBER                                          ║
║  SUBJECT    : Jainam Shah                                            ║
║  BASE       : Ahmedabad, Gujarat, India                              ║
║  EDUCATION  : B.Sc. Cyber Security, Indus University (exp. 2027)    ║
║  MISSION    : Network Security · Cloud Security (AWS) · SOC & DFIR   ║
║  CLASS      : Internship / Trainee                                   ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

## `[01]` BOOT SEQUENCE

```console
jainam@dfir-lab:~$ ./load_profile.sh

[ OK ] Loaded module: incident_response_lifecycle  (NIST SP 800-61)
[ OK ] Loaded module: evidence_handling            (order of volatility, chain of custody)
[ OK ] Loaded module: windows_persistence_hunting  (Run keys, tasks, services)
[ OK ] Loaded module: network_defense              (iptables, WireGuard, tcpdump)
[ OK ] Loaded module: cloud_security_aws           (IAM, VPC, GuardDuty, CloudTrail)
[ OK ] Loaded module: devsecops_and_iac            (Docker, ECS/EKS, Terraform, CI/CD)
[ OK ] Loaded module: mitre_attack_mapping
[WARN] Curiosity level: CRITICAL
[ OK ] Ready for deployment.
```

I learn security by **building realistic labs, breaking them on purpose, and writing up reproducible defenses.** Hands-on in network security, AWS cloud security, Linux administration, firewalls, packet analysis, DevSecOps, and Windows persistence investigation.

---

## `[02]` INCIDENT RESPONSE LIFECYCLE

```mermaid
flowchart LR
    A([Preparation]) --> B([Detection & Analysis])
    B --> C([Containment<br/>Eradication<br/>Recovery])
    C --> D([Post-Incident<br/>Activity])
    D -.lessons learned.-> A
    style A fill:#0d1117,stroke:#00ff9c,color:#00ff9c
    style B fill:#0d1117,stroke:#00ff9c,color:#00ff9c
    style C fill:#0d1117,stroke:#00ff9c,color:#00ff9c
    style D fill:#0d1117,stroke:#00ff9c,color:#00ff9c
```

---

## `[03]` OPERATIONS LOG: PROJECTS

### 🕵️ OP-01 · DFIR: Detecting Windows Startup Persistence
`Windows` `DFIR` `MITRE ATT&CK`

> Investigated the autostart locations attackers abuse to survive a reboot, then reported findings like a real incident.

| Hunted location | What I looked for | ATT&CK mapping |
|---|---|---|
| Registry Run / RunOnce keys | Unusual paths, unsigned or randomly named binaries | `T1547.001` |
| Startup folders | Unexpected user-writable locations | `T1547.001` |
| Scheduled Tasks | Suspicious task actions and triggers | `T1053.005` |
| Services | Unexpected service binaries | `T1543.003` |

- ✅ Preserved evidence and documented every finding
- ✅ Built a simple **timeline of events**
- ✅ Wrote an **incident-style report**: what, where, why it is suspicious, and recommended remediation

---

### 🛡️ OP-02 · Containerized Zero-Trust VPN Gateway
`Docker` `WireGuard` `iptables` `tcpdump` · [**View repo →**](https://github.com/ALEX83-rgb/zero-trust-wireguard-vpn-lab)

```text
   ┌─────────── SITE A (Docker net) ───────────┐        ┌─────────── SITE B (Docker net) ───────────┐
   │   [ client ] ──▶ [ WireGuard gateway ] ═══╪════════╪═══ [ WireGuard gateway ] ◀── [ server ]    │
   └────────────────────────────────────────────┘  UDP   └────────────────────────────────────────────┘
                         iptables: DEFAULT DENY  ·  tcpdump: verify packets are encrypted
```

- Built isolated Docker networks simulating enterprise sites, with a WireGuard gateway and peer routing
- Wrote **least-privilege iptables rules** following a zero-trust approach
- Captured WireGuard UDP traffic with **tcpdump** to validate the tunnel at packet level

---

### 🌐 OP-03 · Linux Network Namespaces & Enterprise Routing
`Linux` `Namespaces` `veth` `iptables` · [**View repo →**](https://github.com/ALEX83-rgb/linux-namespace-enterprise-network-lab)

```text
   [ HQ namespace ] ══ veth ══ [ ROUTER namespace ] ══ veth ══ [ BRANCH namespace ]
        10.x.x.x          forwarding + static routes + iptables           10.x.x.x
```

- Built isolated **Head Office and Branch** topology with namespaces and veth pairs
- Configured IP addressing, packet forwarding and static routes
- Filtered traffic with iptables and verified behaviour with ping and Linux networking tools

---

## `[04]` ARSENAL

<div align="center">

![AWS](https://img.shields.io/badge/AWS-0d1117?style=for-the-badge&logo=amazonwebservices&logoColor=00ff9c)
![Terraform](https://img.shields.io/badge/Terraform-0d1117?style=for-the-badge&logo=terraform&logoColor=00ff9c)
![Python](https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=00ff9c)
![Linux](https://img.shields.io/badge/Linux-0d1117?style=for-the-badge&logo=linux&logoColor=00ff9c)
![Windows](https://img.shields.io/badge/Windows-0d1117?style=for-the-badge&logo=windows&logoColor=00ff9c)
![Kali](https://img.shields.io/badge/Kali_Linux-0d1117?style=for-the-badge&logo=kalilinux&logoColor=00ff9c)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=for-the-badge&logo=docker&logoColor=00ff9c)
![WireGuard](https://img.shields.io/badge/WireGuard-0d1117?style=for-the-badge&logo=wireguard&logoColor=00ff9c)
![Wireshark](https://img.shields.io/badge/Wireshark-0d1117?style=for-the-badge&logo=wireshark&logoColor=00ff9c)
![Cisco](https://img.shields.io/badge/Cisco_Packet_Tracer-0d1117?style=for-the-badge&logo=cisco&logoColor=00ff9c)
![Bash](https://img.shields.io/badge/Bash-0d1117?style=for-the-badge&logo=gnubash&logoColor=00ff9c)
![Git](https://img.shields.io/badge/Git-0d1117?style=for-the-badge&logo=git&logoColor=00ff9c)

</div>

| Domain | Capabilities |
|---|---|
| ☁️ **Cloud Platform (AWS)** | EC2, S3, IAM, VPC, EBS, EFS, Lambda, RDS, DynamoDB, API Gateway, Route 53, CloudFront, Global Accelerator, EventBridge, AWS Backup, Athena, Glue, AWS Organizations, Systems Manager (SSM) |
| 🔐 **Cloud Security & IAM** | IAM Policies, Least Privilege Access, MFA, AWS STS, IAM Federation & SSO, Permissions Boundaries, IMDSv2 Hardening, Security Hub, Amazon Inspector, GuardDuty, KMS, Secrets Manager, WAF, Shield, Data Encryption, Cloud Security Auditing, Misconfiguration Assessment, Privilege Escalation Analysis |
| 🌍 **AWS Networking** | VPC, Public/Private Subnets, Security Groups, Network ACLs, Internet Gateway, Route Tables, VPN, VPC Flow Logs, AWS PrivateLink, AWS Transit Gateway |
| 📡 **Monitoring & Response** | Amazon CloudWatch, AWS CloudTrail, AWS Config, Log Analysis, Threat Detection, Incident Response, Network Monitoring, Incident Investigation Basics |
| ⚙️ **DevSecOps, Containers & IaC** | Docker, Amazon ECS, Amazon EKS, AWS CloudFormation, Terraform (CloudGoat labs), AWS CodePipeline, AWS CodeBuild, AWS CodeDeploy, CI/CD Security, IaC Security |
| ⚔️ **Cloud Offensive & Audit Tools** | Pacu, CloudGoat, Prowler, Principal Mapper (PMapper), Stratus Red Team, TruffleHog, AWS CLI |
| 🧬 **DFIR** | Incident response lifecycle (NIST SP 800-61), order of volatility, chain of custody, evidence preservation, triage, timeline analysis, IOCs, persistence techniques |
| 🪟 **Windows Forensics** | Registry Run/RunOnce, Startup folders, Scheduled Tasks, Services, Windows Event Logs, basic artifact analysis |
| 🎯 **Threat & Offensive Security** | Offensive Cloud Security, Vulnerability Assessment, Cloud Penetration Testing Fundamentals, Secret Scanning, IAM Privilege Escalation Testing, Misconfiguration Remediation, MITRE ATT&CK, Cyber Kill Chain, Threat Intelligence Fundamentals |
| 🔥 **Network Security** | Firewall configuration, iptables, traffic filtering, WireGuard VPN, traffic inspection |
| 🔌 **Networking** | TCP/IP, DNS, DHCP, VLANs, OSPF, IP addressing, routing and switching |
| 💻 **Programming & Tools** | Python, JSON, YAML · Wireshark, tcpdump, Cisco Packet Tracer, Docker, WireGuard |

---

## `[05]` CREDENTIALS UNLOCKED

```text
[✔] Getting Started with Threat Intelligence and Hunting ....... IBM SkillsBuild
[✔] Cybersecurity Fundamentals ................................. IBM SkillsBuild
[✔] Network Fundamentals ....................................... Fortinet
[✔] Cyber Security and Privacy ................................. NPTEL SWAYAM
[✔] Intro to Dark Web, Anonymity & Cryptocurrency .............. EC-Council
[✔] Introduction to Cyber Security ............................. Simplilearn SkillUp
[✔] Introduction to Cyber Security (72%) ....................... SWAYAM / Uttarakhand Open University
```

---

## `[06]` CURRENT MISSION

- 🎯 Seeking a **Cybersecurity, Network Security, or Cloud Security Internship / Trainee** role to build practical detection, hardening, and investigation skills
- 🛰️ Building **DigiRakshak**, a scam-awareness and fraud-response platform
- 📝 Documenting every lab so anyone can reproduce it

---

## `[07]` OPEN A SECURE CHANNEL

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jainammmshah-0d1117?style=for-the-badge&logo=linkedin&logoColor=00ff9c)](https://www.linkedin.com/in/jainammmshah)
[![Email](https://img.shields.io/badge/Email-jainammm2312@gmail.com-0d1117?style=for-the-badge&logo=gmail&logoColor=00ff9c)](mailto:jainammm2312@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ALEX83--rgb-0d1117?style=for-the-badge&logo=github&logoColor=00ff9c)](https://github.com/ALEX83-rgb)

<br>

**🌐 Languages:** Gujarati · Hindi · English

<br>

<img height="170" src="https://github-readme-stats.vercel.app/api?username=ALEX83-rgb&show_icons=true&theme=chartreuse-dark&hide_border=true&bg_color=0d1117&title_color=00ff9c&icon_color=00ff9c" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ALEX83-rgb&layout=compact&theme=chartreuse-dark&hide_border=true&bg_color=0d1117&title_color=00ff9c" />

```text
"Attackers only need to be right once. Defenders document everything."
```

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:00ff9c,100:0d1117&height=110&section=footer" />
