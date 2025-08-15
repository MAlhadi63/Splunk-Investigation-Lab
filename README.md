# Splunk-Investigation-Lab
# 🔍 Splunk Investigation Lab

## 📌 Overview
This project demonstrates my ability to **ingest, search, and analyze log data in Splunk** to identify suspicious activities in a simulated enterprise environment.  
The goal was to **detect a brute force attack** and create a professional **incident report** that could be shared with a SOC team.

---

## 🎯 Objective
- Set up a Splunk environment in my cybersecurity lab.
- Ingest sample enterprise log data.
- Use SPL (Search Processing Language) queries to detect suspicious events.
- Document findings in an incident report.

---

## 🛠 Tools & Technologies Used
<div>
    <img src="https://img.shields.io/badge/-Splunk-000000?&style=for-the-badge&logo=Splunk&logoColor=white" />
    <img src="https://img.shields.io/badge/-Windows_10-0078D6?&style=for-the-badge&logo=Windows&logoColor=white" />
    <img src="https://img.shields.io/badge/-Kali_Linux-557C94?&style=for-the-badge&logo=KaliLinux&logoColor=white" />
</div>

---

## 📂 Data Source
- **Dataset:** [Splunk BOTSv1 Dataset](https://github.com/splunk/botsv1)
- Includes Windows Event Logs, authentication logs, and network connection data.

---

## 🔬 Methodology

1. **Environment Setup**
   - Installed Splunk Enterprise Free in a VM.
   - Created an isolated lab network with a **Windows 10 victim machine** and a **Kali attacker machine**.
   
2. **Data Ingestion**
   - Imported BOTSv1 dataset into Splunk.
   - Configured index to store authentication and security logs.

3. **Search & Detection**
   - Wrote SPL queries to detect:
     - Multiple failed login attempts from a single IP.
     - Successful login following multiple failures.
     - Unusual login times and geolocations.
   
4. **Incident Analysis**
   - Identified the attacker IP.
   - Correlated events across multiple log sources.
   
5. **Reporting**
   - Created a PDF incident report containing:
     - Attack timeline
     - Indicators of Compromise (IOCs)
     - Suggested remediation steps

---

## 📊 Example SPL Queries

```spl
# Detect multiple failed logins
index=auth sourcetype="wineventlog: security" EventCode=4625
| stats count by Account_Name, Source_Network_Address
| where count > 5
# Detect successful login after multiple failures
index=auth sourcetype="wineventlog: security" (EventCode=4624 OR EventCode=4625)
| transaction Account_Name maxspan=5m
| search EventCode=4624 AND EventCode=4625

##📄 Deliverables

 |Incident Report PDF (attack details + recommendations)

 |SPL Query Library for brute force detection

## 🧠 Skills Demonstrated

 |Log ingestion & parsing in Splunk

 |SPL query creation & optimization

 |Threat detection & correlation

 |Incident documentation & reporting
