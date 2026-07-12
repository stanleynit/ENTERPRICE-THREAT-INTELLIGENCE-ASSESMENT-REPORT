# ENTERPRICE-THREAT-INTELLIGENCE-ASSESMENT-REPORT
## OPEN SOURCE INTELLIGENCE (OSINT) EXPOSURE ASSESSMENT
**Target Organization:** NIIT Port Harcourt
**Assessment Type:** Passive Open-Source Intelligence (OSINT)
**Prepared by:** Stanley Gibson Okraku
**Classification:** Internal / Academic Assessment
# Executive Summary
-This report summarizes a passive Open-Source Intelligence (OSINT) assessment of NIIT Port Harcourt. The assessment aimed to identify publicly available information that attackers could use during the reconnaissance phase of a cyberattack.
-Only publicly accessible sources were used. No penetration testing, vulnerability scanning, exploitation, or unauthorized access was performed. The assessment focused on external information exposure, not internal security controls.
-The assessment found publicly exposed employee email addresses. No evidence of exposed systems, vulnerabilities, data breaches, or cybersecurity incidents was identified.
-While the exposed email addresses could be used in phishing or social engineering attacks, there is no evidence that NIIT Port Harcourt has been attacked or is currently compromised.
# 1. Introduction
-Open-Source Intelligence (OSINT) is the process of gathering and analyzing publicly available information to identify potential security risks. Organizations use OSINT to understand what information about them is publicly visible and how it could be used by cyber attackers.
-This assessment reviews the publicly available information about NIIT Port Harcourt using passive OSINT techniques. The goal is to evaluate the organization's visible digital footprint from an external perspective without performing any intrusive or unauthorized activities.
# 2. Assessment Overview
-The assessment aimed to identify what information about NIIT Port Harcourt is publicly available and how it could be used during the reconnaissance phase of a cyberattack.
-The investigation focused only on publicly available information. No evidence of unauthorized access, exploitation, or system compromise was found during the assessment.
# 3. Assessment Objectives
-The objectives of the assessment were to:
* Identify publicly available organizational information.
* Assess employee and organizational exposure.
* Discover publicly accessible digital assets and online footprints.
* Investigate publicly available infrastructure.
* Correlate collected intelligence into meaningful relationships.
* Assess potential security risks based on the collected intelligence.
* Produce a professional intelligence assessment.
# 4. Scope
-The assessment was limited to passive Open-Source Intelligence collection using publicly available information.
-The following activities were explicitly outside the scope of this engagement:
* Penetration testing
* Active vulnerability scanning
* Exploitation of systems
* Credential attacks
* Social engineering
* Unauthorized access
* Any intrusive interaction with organizational assets
-The assessment relied solely on information that was publicly available at the time of collection.
# 5. Intelligence Collection Tools
-The following OSINT tools were used during the assessment:

| Tool              | Purpose                                         |
| ----------------- | ----------------------------------------------- |
| Google Dorking    | Advanced search of publicly indexed information |
| WHOIS             | Domain information                              |
| theHarvester      | Email and subdomain discovery                   |
| Maltego           | Relationship mapping                            |
| Wayback Machine   | Historical website analysis                     |
| HTTrack           | Offline website analysis                        |
| Shodan            | Internet-facing asset discovery                 |
| Have I Been Pwned | Public data breach checking                     |
-The report does not provide individual outputs from these tools; therefore, no tool-specific conclusions can be drawn beyond the documented findings.
# 6. Intelligence Collection Methodology
-The assessment followed the Intelligence Cycle methodology comprising the following stages:
1. Planning
2. Collection
3. Processing
4. Analysis
5. Dissemination
-This methodology provides a structured framework for gathering, organizing, analyzing, and communicating intelligence findings.
# 7. Intelligence Findings
## Finding 1: Public Exposure of Employee Email Addresses
### Observation
-The assessment identified that employee email addresses are publicly exposed.
### Intelligence Source
-Publicly available information collected during passive OSINT activities.
### MITRE ATT&CK Mapping
**Technique ID:** T1589
**Technique Name:** Gather Victim Identity Information
### Intelligence Assessment
-Making employee email addresses public can help attackers gather information about a company. They may use these email addresses to plan phishing or social engineering attacks.
-The assessment does **not** include evidence demonstrating that the exposed email addresses have been abused, compromised, or used in malicious activity.
### Evidence
-The report found that employee email addresses are publicly visible. No other technical evidence or screenshots were included.
# 8. Intelligence Correlation
-Based on the available information, the issue is that employee identity information is publicly accessible.
-No additional intelligence was provided to establish relationships between:
* Active exploitation
* Malware activity
* Credential compromise
* Unauthorized access
* Command-and-control infrastructure
* Threat actor attribution
* Data exfiltration
* Persistence mechanisms
  #The available information shows that this is an opportunity for attackers to gather information, not proof of an active cyberattack.
# 9. Threat Intelligence Assessment
-The assessment identified limited publicly available organizational information in the form of exposed employee email addresses.
-Within the context of the MITRE ATT&CK framework, this information aligns with adversary reconnaissance activities involving the collection of victim identity information (T1589).
-No evidence was provided indicating:

* Active exploitation
* Malware activity
* Credential compromise
* Unauthorized access
* Command-and-control infrastructure
* Threat actor attribution
* Data exfiltration
* Persistence mechanisms
  -Consequently, the available intelligence supports the conclusion that the observed exposure represents a reconnaissance opportunity rather than evidence of an active cyberattack.

# 10. Risk Analysis
## Identified Risk
-The primary risk identified during this assessment is the public availability of employee email addresses.
### Potential Security Implications
-Publicly available employee email addresses may increase organizational exposure to:

* Phishing attempts
* Spear-phishing campaigns
* Social engineering attacks

-These represent potential risks based on the nature of the exposed information and should not be interpreted as confirmed incidents.
### Overall Risk Assessment
-Based solely on the information provided, the available evidence supports an assessment of **Moderate Risk**.

-This assessment reflects the existence of publicly available employee identity information and does not imply that organizational systems have been compromised.
# 11. Recommendations
-Based on the findings documented during this assessment, the following security improvements are recommended:

* Enable Multi-Factor Authentication (MFA) for organizational accounts.
* Deploy a Web Application Firewall (WAF) to enhance protection of internet-facing applications.
* Reduce unnecessary public disclosure of organizational and employee information.
* Provide regular phishing and social engineering awareness training for staff.
* Restrict administrative access using secure remote-access methods such as Virtual Private Networks (VPNs).
* Conduct periodic monitoring of publicly available information to identify changes in the organization's external exposure.

-These recommendations are consistent with reducing the organization's external attack surface and strengthening resilience against reconnaissance-driven attacks.
# 12. Assessment Limitations
-This assessment is limited to the information contained within the provided documentation.

-The report does **not** include:

* WHOIS results
* Shodan findings
* theHarvester output
* Google Dork results
* Maltego relationship graphs
* Wayback Machine findings
* HTTrack analysis
* Have I Been Pwned results
* Screenshots or supporting evidence beyond the documented finding

-Accordingly, no conclusions have been drawn regarding these areas.

# 13. Conclusion

-This assessment evaluated the publicly observable exposure of NIIT Port Harcourt using passive Open-Source Intelligence techniques.
-The documented evidence identifies publicly exposed employee email addresses as the primary intelligence finding. While this information may assist adversaries during reconnaissance and support phishing or social engineering campaigns, the assessment found no evidence of system compromise, malicious activity, or unauthorized access.
-Based solely on the information provided, the organization demonstrates a measurable level of external information exposure that warrants continued monitoring and implementation of appropriate security controls. Additional technical evidence would be required to support any broader conclusions regarding infrastructure exposure, threat activity, or organizational compromise.

