
# SOC Metrics and SLAs

**Platform:** TryHackMe  
**Learning Area:** SOC Fundamentals  
**Focus:** SOC Performance & Alert Management  
**Status:** ✅ Completed

## 🎯 Objective

Understand how SOC teams measure detection, triage and response performance, and how L1 analysts can recognise operational problems affecting those metrics.

## 📊 Metrics Practised

| Metric | Investigation Focus |
|---|---|
| FPR | Alert noise and detection quality |
| MTTD | Detection speed |
| MTTA | Analyst acknowledgement/triage speed |
| MTTR | Incident response speed |
| AER | L1 escalation frequency |
| TDR | Threat detection effectiveness |

## 🛠️ Practical Exercise

I worked through three simulated SOC performance problems and identified the metric contributing to each issue.

### Slow Incident Response

A compromised account took too long to contain.

**Identified issue:** MTTR  
**Improvement approach:** Improve documented response procedures so analysts can respond consistently and efficiently.

### Delayed Threat Detection

A ransomware simulation experienced a significant delay before alerts were generated.

**Identified issue:** MTTD  
**Improvement approach:** Review SIEM/detection execution frequency and detection engineering processes.

### Excessive Alert Noise

Analysts were processing a very high volume of alerts, with most activity representing system noise.

**Identified issue:** False Positive Rate  
**Improvement approach:** Tune detection rules and implement false-positive remediation to reduce known noise.

## 🧠 Key Analyst Takeaway

SOC metrics should not simply be viewed as management statistics. They can reveal weaknesses in detection engineering, analyst workflows and incident-response processes.

As an L1 analyst, recognising patterns such as excessive false positives, delayed detection or slow escalation can help identify where the SOC workflow needs improvement.

## 🔗 Connection to Previous Learning

My previous SOC Workbooks and Lookups lab focused on **how to investigate an alert consistently**.

This lab added another perspective:

**How effectively is the SOC detecting, triaging and responding to those alerts?**

Together, the two labs strengthened my understanding of both individual alert investigation and wider SOC operational performance.

## Skills Developed

`SOC Operations` `Alert Triage` `MTTD` `MTTA` `MTTR` `False Positive Analysis` `Detection Tuning Concepts` `SLA Awareness`
