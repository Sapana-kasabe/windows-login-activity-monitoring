# windows-login-activity-monitoring
Beginner-friendly cybersecurity project analysing Windows login activity using Event Viewer and Windows Security logs.
# Windows Login Activity Monitoring & Security Analysis

## Project Overview

This project focuses on analysing Windows authentication activity using Windows Event Viewer and Security logs.

The objective is to understand how failed and successful login events are recorded, identify authentication patterns, and practise basic security monitoring from a SOC L1 analyst perspective.

This is a beginner-friendly, hands-on cybersecurity project performed on a local Windows system.

## Objectives

- Understand Windows Security Event Logs.
- Identify failed login attempts using Event ID 4625.
- Examine successful login events using Event ID 4624.
- Understand different Windows Logon Types.
- Investigate authentication failure reasons.
- Examine account-lockout events using Event ID 4740.
- Practise basic security event analysis and documentation.

## Tools & Technologies

- Operating System: Windows
- Tool: Windows Event Viewer
- Log Source: Windows Security Logs
- Event IDs: 4624, 4625, 4740
- Concepts: Authentication Monitoring, Log Analysis, SOC L1 Fundamentals

## Methodology

1. Opened Windows Event Viewer.
2. Navigated to Windows Logs → Security.
3. Filtered Event ID 4625 to identify failed login attempts.
4. Examined Event ID 4624 to understand successful logon activity.
5. Analysed Logon Types and authentication failure reasons.
6. Compared event timestamps and account context.
7. Checked Event ID 4740 for recorded account-lockout activity.
8. Documented findings and prepared a preliminary security assessment.

## Key Findings

The following observations were recorded during the investigation:

| Parameter | Observation |
|---|---|
| Failed login events (4625) | 7 |
| Observation period | 31 October – 11 December 2026 |
| Account pattern | Same account appeared in all 7 events |
| Logon Type | 2 (Interactive) |
| Failure reason | Unknown username or bad password |
| Source context | Localhost |
| Account-lockout events (4740) | None found in the available logs examined |

## Analysis

- Seven failed authentication events were identified during the observation period.
- All seven events were associated with the same account.
- The events showed an interactive logon type.
- The failure reason was consistent across the examined events.
- The events were distributed across the observation period rather than demonstrating a clearly concentrated burst.
- No Event ID 4740 account-lockout event was found in the available logs examined.
- A nearby successful logon event was also investigated. However, it represented a SYSTEM service logon (Logon Type 5), so it was not treated as evidence of a successful interactive login by the same user.

## Security Assessment

The available evidence does not establish a brute-force attack or confirm malicious activity.

The repeated failed interactive login events demonstrate the importance of monitoring authentication activity and investigating unusual login patterns.

Additional context would be required to determine the exact cause of these failures.

## Learning Outcomes

Through this project, I gained practical understanding of:

- Windows authentication event logging.
- Failed and successful login event analysis.
- Event IDs 4624, 4625 and 4740.
- Windows Logon Types.
- Basic security investigation methodology.
- Evidence-based security reporting.
- Preliminary SOC L1 analysis.

## Recommendations

- Monitor repeated failed login attempts.
- Investigate unusual authentication patterns.
- Use account lockout policies where appropriate.
- Review Windows Security logs regularly.
- Correlate events carefully before classifying activity as malicious.

## Limitations

- The investigation was conducted on a local Windows system.
- The available logs provide limited context about the cause of the failed attempts.
- No confirmed attack or attacker attribution was established.
- Findings are limited to the events available during the investigation.

## Conclusion

This project provided hands-on experience with Windows Security logs and basic authentication monitoring.

It helped me understand how a SOC analyst can examine login events, identify patterns, correlate relevant evidence and document a security investigation without jumping to conclusions.

---

**Disclaimer:** This project is for educational purposes. All findings are based on sanitised observations from a local Windows environment. No real cyberattack was simulated or confirmed.
