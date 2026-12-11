# Windows Login Activity Investigation Workflow

## Investigation Process

The following workflow represents the steps followed during the Windows authentication log investigation.

```mermaid
flowchart TD
    A([Start Investigation]) --> B[Open Windows Event Viewer]
    B --> C[Windows Logs - Security]
    C --> D[Filter Event ID 4625]
    D --> E[Analyse Failed Login Events]
    E --> F[Check Logon Type and Failure Reason]
    F --> G[Filter Event ID 4624]
    G --> H[Examine Successful Logon Context]
    H --> I[Correlate Relevant Event Details]
    I --> J[Filter Event ID 4740]
    J --> K[Check Available Account Lockout Events]
    K --> L[Document Findings]
    L --> M[Prepare Security Assessment]
    M --> N([End Investigation])
```

## Investigation Stages

| Stage | Activity |
|---|---|
| 1 | Open Windows Security logs |
| 2 | Identify failed logins (4625) |
| 3 | Examine failure reason and Logon Type |
| 4 | Inspect successful logons (4624) |
| 5 | Correlate relevant events carefully |
| 6 | Check account-lockout events (4740) |
| 7 | Document findings and limitations |

## Analyst Reminder

A failed login event alone does not prove malicious activity.

Always investigate the account context, Logon Type, source information, event frequency and available supporting evidence before classifying an event as suspicious.
