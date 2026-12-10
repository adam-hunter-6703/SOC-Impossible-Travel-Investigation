# SOC-Impossible-Travel-Investigation

Investigated an impossible travel and unfamiliar sign-in alert using Splunk, OSINT, and geolocation analysis to identify suspicious authentication activity, assess account compromise risk, and document incident response recommendations.

## Overview

This project documents an investigation into an impossible travel and unfamiliar sign-in alert within a cloud environment. Splunk was used to analyze authentication activity, identify suspicious login behavior, and validate indicators of potential account compromise through threat intelligence enrichment and geolocation analysis.

## Tools Used

- Splunk
- VirusTotal
- MITRE ATT&CK

## Skills Demonstrated

- Log Analysis
- Threat Hunting
- OSINT Research
- Incident Triage
- Identity Threat Detection
- Cloud Security Investigation

## Investigation

### Alert Overview

An impossible travel and unfamiliar sign-in alert was generated after a user authenticated from a geographic location inconsistent with their normal login behavior. The objective of the investigation was to determine whether the activity was legitimate or indicative of account compromise by analyzing authentication logs, source IP addresses, and associated account activity within Splunk.


### Authentication Analysis

<img width="1900" height="971" alt="accounts" src="https://github.com/user-attachments/assets/efbc6a41-89db-40dc-bf45-0c14dfa77dd5" />

A Splunk search was used to review successful authentication events and group source IP addresses by user account. Analysis identified the account **jchan@7pd6vr.onmicrosoft.com** authenticating from multiple IP addresses, including **181.214.153.165** and **188.214.125.138**, making it a candidate for impossible travel investigation.


### Impossible Travel Investigation

<img width="1894" height="951" alt="impossible travel" src="https://github.com/user-attachments/assets/960387ce-206a-41eb-81ac-32ad96ed063f" />

Authentication events were reviewed chronologically to identify login patterns associated with the affected account. Multiple login events were observed from different source IP addresses within a short timeframe. This activity was consistent with an impossible travel scenario and warranted further investigation.



### Activity Review

<img width="1882" height="950" alt="IP count" src="https://github.com/user-attachments/assets/e965c2e2-a039-4a2e-a7bb-f3585d824b06" />

The suspicious IP address was isolated and reviewed to identify associated activity. Analysis showed UserLoggedIn events originating from the source IP during the investigation period.





### Threat Intelligence Analysis

<img width="1180" height="957" alt="Philipines" src="https://github.com/user-attachments/assets/cc16bd89-57d4-4c24-bca9-10fb0db3b87b" />

Threat intelligence and geolocation analysis were performed against the suspicious source IP address. OSINT research indicated that the login activity originated from the Philippines, a location inconsistent with the organization's normal operating region in Vancouver, Canada. This finding increased the likelihood that the authentication activity was suspicious.


## Findings

### Compromised Account

jchan@7pd6vr.onmicrosoft.com

### Login Location

The Philippines

### Login Time (UTC)

2024-02-11 20:46:39 UTC

### Activity Observed

UserLoggedIn

### Additional Accounts Identified

No additional accounts were observed authenticating from IP address 188.214.125.138 during the investigation period.


### Recommended Response Actions

- Validate the authentication activity with the user.
- Review recent account activity for additional indicators of compromise.
- Review MFA status and authentication history.
- Revoke active sessions if compromise is suspected.
- Reset credentials and monitor for additional suspicious login activity.


## Recap of Findings

- Identified a suspicious authentication event involving jchan@7pd6vr.onmicrosoft.com.
- Observed login activity from IP address 188.214.125.138.
- Determined the source IP geolocated to the Philippines.
- Confirmed the activity associated with the IP was UserLoggedIn.
- Investigated the event as a potential impossible travel scenario.
- Recommended account validation and further identity-related investigation.

## MITRE ATT&CK Mapping

### T1078.004 - Valid Accounts: Cloud Accounts


The investigation revealed successful authentication activity from an unusual geographic location using a legitimate user account. Because the activity involved the use of valid credentials to access a cloud environment, the observed behavior aligns with MITRE ATT&CK technique T1078.004 (Valid Accounts: Cloud Accounts).


## Conclusion

This investigation identified suspicious authentication activity involving the account jchan@7pd6vr.onmicrosoft.com. Analysis of authentication logs revealed successful sign-ins from IP address 188.214.125.138, which geolocated to the Philippines despite the organization operating in Vancouver, Canada. The login pattern was consistent with an impossible travel alert and aligned with MITRE ATT&CK technique T1078.004 (Valid Accounts: Cloud Accounts). Based on the findings, additional account validation and credential security review were recommended.
