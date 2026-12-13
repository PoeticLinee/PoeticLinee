<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:10b981&height=220&section=header&text=Przemysław%20Wierzbicki&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Aspiring%20SOC%20Analyst%20%7C%20Detection%20Engineer&descAlignY=58&descSize=20" width="100%" alt="banner" />

<br />


<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=22&pause=1200&color=10B981&center=true&vCenter=true&width=950&lines=%F0%9F%9B%A1%EF%B8%8F+Hunting+threats+in+logs;%F0%9F%94%8D+Writing+detections+mapped+to+MITRE+ATT%26CK;%E2%98%81%EF%B8%8F+Automating+cloud+security+with+Terraform+%26+Lambda" alt="Typing SVG" />


<br /><br />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Przemysław_Wierzbicki-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/przemysław-wierzbicki-42b840424/)
[![Medium](https://img.shields.io/badge/Medium-SOC_Write--ups-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@przemyslaw.wierzbicki)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Poeticline-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/Poeticline)

</div>

---

## 👋 About me

```yaml
name:      Przemysław Wierzbicki
role:      Aspiring SOC Analyst | Detection Engineer
studying:  Technical Computer Science @ Wrocław University of Science and Technology
location:  Wrocław, Poland 🇵🇱
focus:     network security · log analysis · threat detection · detection-as-code
building:  home SOC lab (Splunk + Wazuh) and self-healing AWS infrastructure
```

---

## 🎓 Certifications

<div align="center">

![CCNA](https://img.shields.io/badge/Cisco-CCNA-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![CyberOps](https://img.shields.io/badge/Cisco-CyberOps_Associate-049FD9?style=for-the-badge&logo=cisco&logoColor=white)

</div>

---

## 🧰 Tech Stack

**🛡️ SIEM, EDR & Monitoring**

![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=for-the-badge&logo=wazuh&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Suricata](https://img.shields.io/badge/Snort%2FSuricata-EF3B2D?style=for-the-badge&logo=suricata&logoColor=white)

**💻 Scripting & Queries**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![SPL](https://img.shields.io/badge/SPL-FF6A00?style=for-the-badge&logo=splunk&logoColor=white)
![KQL](https://img.shields.io/badge/KQL-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Regex](https://img.shields.io/badge/Regex-8B5CF6?style=for-the-badge&logo=regex&logoColor=white)

**☁️ Cloud & Infrastructure**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)

**🎯 Frameworks**

![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-E4002B?style=for-the-badge)
![Cyber Kill Chain](https://img.shields.io/badge/Cyber-Kill_Chain-1E293B?style=for-the-badge)

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ [Home SOC & Threat Detection Lab](https://github.com/PoeticLinee/soc-detection-lab)

End-to-end SOC lab: **Splunk + Wazuh** fed by the same Windows 10 endpoint with **Sysmon** telemetry.

- ⚔️ 5 MITRE ATT&CK techniques simulated as a full kill chain
- 🔎 5 custom SPL alerts + multi-stage **correlation search**
- 🦅 Wazuh: built-in vs. custom MITRE-mapped rules
- 🤖 SOAR-lite: VirusTotal enrichment → auto firewall block → webhook
- 📄 Full incident report (IR-001)

![Splunk](https://img.shields.io/badge/Splunk-000?style=flat-square&logo=splunk&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat-square)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D6?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-E4002B?style=flat-square)

</td>
<td width="50%" valign="top">

### ☁️ [Self-Healing Cloud Infrastructure](https://github.com/PoeticLinee/aws-self-healing-cloud)

Event-driven **cloud security remediation**: open SSH to the world or disable S3 protection and the infrastructure fixes itself in seconds.

- 🕵️ CloudTrail → EventBridge → Lambda pipeline
- 🐍 Python 3.12 + boto3 remediation engine
- ♻️ Anti-loop protection & idempotent fixes
- 🔑 Least-privilege IAM
- 📜 100% Infrastructure as Code

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CloudTrail](https://img.shields.io/badge/CloudTrail-232F3E?style=flat-square&logo=amazonaws&logoColor=white)

</td>
</tr>
</table>

---

## ✍️ Writing & Practice

<div align="center">

[![Medium](https://img.shields.io/badge/✍️_Read_my_SOC_Write--ups-Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@przemyslaw.wierzbicki)
[![TryHackMe](https://img.shields.io/badge/🎯_View_my_profile-TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/Poeticline)

</div>


---

## 🎯 Currently

- 🔭 Expanding detection coverage across more MITRE ATT&CK techniques
- 🌱 Learning detection-as-code (Sigma) and cloud security
- 📝 Writing SOC investigation write-ups on Medium
- 💼 Looking for a **SOC Analyst / Junior Detection Engineer** role

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:10b981,50:1e3a8a,100:0f172a&height=100&section=footer" width="100%" alt="footer"/>

</div>
