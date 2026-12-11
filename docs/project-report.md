# Windows Login Activity Monitoring & Security Analysis
## Sanitised Project Investigation Report

### 1. Introduction

This project explores Windows authentication monitoring using Windows Event Viewer and Windows Security logs.

The investigation focuses on identifying failed login attempts, understanding authentication event details, examining successful logon events and checking account-lockout activity.

### 2. Objective

- Understand Windows authentication logging.
- Analyse failed login attempts.
- Examine successful logon events.
- Identify Windows Logon Types.
- Investigate repeated authentication failures.
- Practise evidence-based SOC L1 investigation and reporting.

### 3. Tools Used

- Windows operating system
- Windows Event Viewer
- Windows Security Logs

### 4. Event IDs Investigated

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4740 | Account locked out |

### 5. Investigation Methodology

1. Opened Windows Event Viewer.
2. Navigated to Windows Logs → Security.
3. Filtered Event ID 4625.
4. Recorded the number and date range of failed login events.
5. Examined failure reasons and Logon Types.
6. Filtered Event ID 4624 to inspect successful logon activity.
7. Compared relevant event details and account context.
8. Investigated Event ID 4740 for account-lockout activity.
9. Documented the observations and security assessment.

### 6. Findings

| Parameter | Observation |
|---|---|
| Failed logon events | 7 |
| Observation period | 31 October – 11 December 2026 |
| Account pattern | Same account in all 7 events |
| Logon Type | 2 – Interactive |
| Failure reason | Unknown username or bad password |
| Source context | Localhost |
| Account-lockout events | None found in the available logs examined |

### 7. Event Correlation

A successful logon event occurring near one of the failed logon events was examined.

The successful event represented a SYSTEM account service logon with Logon Type 5.

Therefore, it was not considered proof of a successful interactive login by the account associated with the failed attempts.

### 8. Security Analysis

The investigation identified repeated failed interactive authentication events associated with the same account.

However, the events were spread across the observation period. The available evidence does not establish a brute-force attack or confirm malicious activity.

The absence of an account-lockout event in the examined logs also does not prove that no other authentication or lockout activity occurred outside the available records.

### 9. Recommendations

- Monitor repeated authentication failures.
- Investigate unusual login patterns.
- Review account security and password policies.
- Correlate authentication events before escalating an alert.
- Maintain regular reviews of Windows Security logs.

### 10. Learning Outcomes

This project provided practical exposure to:

- Windows Security Event Logs.
- Authentication monitoring.
- Event IDs 4624, 4625 and 4740.
- Windows Logon Types.
- Event correlation.
- Basic SOC L1 investigation methodology.
- Security documentation and reporting.

### 11. Limitations

- Investigation was performed on a local Windows system.
- Only available Security log records were examined.
- The exact reason behind the failed login attempts could not be confirmed.
- No actual cyberattack was confirmed or attributed to an attacker.

### 12. Conclusion

This project helped develop practical knowledge of Windows authentication monitoring and security event analysis.

It demonstrated the importance of examining event details, correlating evidence and making careful conclusions during a security investigation.

**Project Type:** Beginner Cybersecurity / Blue Team / SOC L1 Learning Project

**Disclaimer:** This report contains sanitised findings for educational and portfolio purposes. No real cyberattack was simulated or confirmed.
