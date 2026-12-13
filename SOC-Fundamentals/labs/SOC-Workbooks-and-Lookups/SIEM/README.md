# Introduction to SIEM – Alert Investigation

**Platform:** TryHackMe  
**Path:** SOC Level 1 → Core SOC Solutions → Introduction to SIEM  
**Category:** SIEM / Security Monitoring  
**Lab Type:** Alert Investigation

---

## Overview

Completed a practical SIEM investigation involving a simulated security alert. The exercise focused on moving from an initial alert to the underlying event, examining process execution information, identifying the associated user and host, reviewing the detection rule, and determining whether the activity represented a true or false positive.

---

## Scenario

The SIEM generated an alert for **potential cryptominer activity**.

The investigation required examining the event responsible for triggering the alert and using the available event data and detection rule to understand why the activity had been flagged.

---

## Investigation Process

### 1. Alert Triage

Reviewed the SIEM dashboard after suspicious activity was generated.

The dashboard identified a **Potential CryptoMiner Activity Observed** alert and provided access to the event responsible for triggering the detection.

### 2. Process Investigation

Reviewed the process information associated with the alert.

The dashboard highlighted:

- **Process:** `cudominer.exe`
- **Observed Count:** `1`

This process stood out from other processes visible in the dashboard because it was directly associated with the generated alert.

### 3. Event Analysis

Investigated the underlying Windows event data.

The event table contained **Process Creation** activity using:

- **Windows Event ID:** `4688`
- **Log Source:** `WindowsEventLogs`

The suspicious process execution was then correlated with the relevant Windows event.

### 4. User and Host Identification

Examined the event responsible for the alert and recorded the associated:

- `UserName`
- `HostName`

These fields provided additional context about the account responsible for the process execution and the system on which the activity occurred.

### 5. Detection Rule Analysis

Reviewed the SIEM detection rule and compared its condition with the suspicious process.

The purpose was to identify which part of the process information matched the rule and caused the event to generate an alert.

### 6. Alert Classification

After reviewing the process, event context, user, host, and rule match, the alert was classified as either:

- **True Positive**
- **False Positive**

This reinforced the importance of validating an alert rather than assuming every SIEM detection represents confirmed malicious activity.

---

## Investigation Workflow

**SIEM Alert → Triggering Event → Process → User/Host → Detection Rule → Classification → Analyst Action**

---

## Key Skills Practised

- SIEM dashboard navigation
- Security alert triage
- Windows Event Log analysis
- Windows Event ID `4688` investigation
- Process creation analysis
- User and hostname correlation
- Detection rule analysis
- True-positive vs false-positive classification
- Evidence-based alert investigation

---

## Key Takeaways

This lab demonstrated that a SIEM alert is the **starting point of an investigation rather than the final conclusion**.

The investigation required working from the initial detection down to the underlying event and its associated context.

A structured investigation workflow can be represented as:

> **Detect → Investigate → Correlate → Validate → Classify → Respond**

The lab reinforced the importance of examining the underlying evidence before determining whether a security alert represents genuine suspicious activity.

---

## Evidence

Supporting screenshots from the lab are stored in the `Evidence/` directory.

> **Note:** Challenge flags and complete answer keys are intentionally excluded. This repository focuses on investigation methodology, evidence analysis, and the practical SOC skills developed during the lab.
