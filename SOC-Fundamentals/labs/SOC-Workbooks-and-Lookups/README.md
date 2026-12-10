
# SOC Workbooks and Lookups

**Platform:** TryHackMe  
**Learning area:** SOC Fundamentals  
**Status:** In progress



Objective

Develop a better understanding of how SOC analysts enrich security alerts using organisational context before deciding whether activity is legitimate or suspicious.
This lab focuses on using identity inventories, asset inventories, network diagrams, threat intelligence and SOC workbooks during L1 alert triage.

Skills Practised
- Alert enrichment and triage
- Identity and user lookups
- Asset investigation
- Network diagram analysis
- True Positive (TP) vs False Positive (FP) classification
- SOC workbooks/playbooks
- Evidence-based investigation
  
Practical Learning:

Identity & Asset Enrichment
I investigated how user and asset information can provide important context around an alert.
For example, before treating access to sensitive financial data as suspicious, I considered:

- Who performed the activity?
- What is the user's role?
- What system was accessed?
- What is the server used for?
- Does the user's role justify the activity?
- 
Key takeaway:

An event that initially appears suspicious may be legitimate once business and asset context is considered.
Network Investigation
I analysed a scenario involving:
External IP → VPN Access → Internal IP → Network Scanning
Using the provided network information helped connect separate events into an investigation timeline and identify suspicious behaviour following VPN access.
This exercise reinforced the importance of correlating multiple events instead of analysing each alert in isolation.
SOC Workbooks
I learnt how structured SOC workbooks help L1 analysts follow a consistent investigation process.
My simplified workflow from this lab is:
Alert → Enrichment → Investigation → Evidence → Verdict → Escalation
The goal is to gather sufficient evidence before deciding whether an alert should be closed or escalated for further investigation.

Analyst Mindset:

This lab reinforced several questions I should ask during future investigations:
User

- Who performed the activity?
- Does it match the user's role and expected access?
Asset

- What is the affected system?
- What is its purpose and location?
Network

- Where did the connection originate?
- Which networks or services were involved?
Evidence

- What events support my hypothesis?
- Is there contradictory evidence?
- Do I have enough evidence to make a verdict?
- 
Key Takeaways:

1. Context matters: Raw alerts rarely tell the complete story.
2. Enrich before judging: User, host, network and threat intelligence context can change the meaning of an alert.
3. Correlate events: Multiple events can reveal an attack sequence when viewed together.
4. Follow a process: Workbooks help make investigations consistent and repeatable.
5. Support conclusions with evidence: A verdict should be explainable from the evidence collected.

1. Context matters: Raw alerts rarely tell the complete story.
2. Enrich before judging: User, host, network and threat intelligence context can change the meaning of an alert.
3. Correlate events: Multiple events can reveal an attack sequence when viewed together.
4. Follow a process: Workbooks help make investigations consistent and repeatable.
5. Support conclusions with evidence: A verdict should be explainable from the evidence collected.

