# Detection Logic

## 1. Detection Methodology

✅Wazuh uses:

- Decoders (Parse logs)
- Rules (Match patterns)
- Correlation (Aggregate behavior)
- Severity Levels (Prioritize alerts)


## 2. Rule Design Framework

✅Detection rules follow:

IF - condition  
AND - frequency  
WITHIN - timeframe  
THEN - generate alert


## 3. Detection Rule Examples

### A. SSH Brute Force

✅Condition:
- 5 failed SSH logins
- Within 2 minutes

✅Logic:

IF failed_logins ≥ 5  
AND timeframe ≤ 120 seconds  
THEN Alert Level 10

### B. Windows Brute Force

Event ID: 4625

✅Rule:

- Frequency ≥ 5
- Timeframe: 120 seconds

### C. Privilege Escalation

Event ID: 4672

✅Logic:

IF admin privileges assigned  
AND user not baseline admin  
THEN Alert Level 12



### D. Suspicious Process Execution

Example:
- winword.exe → powershell.exe

✅Logic:

IF Parent Process = winword.exe  
AND Child Process = powershell.exe  
THEN Alert Level 13


## 4. Severity Classification

| Level | Description |
|--------|-------------|
| 0–3 | Informational |
| 4–7 | Low |
| 8–10 | Medium |
| 11–14 | High |
| 15 | Critical |


## 5. False Positive Reduction

- Baseline normal user activity
- Exclude trusted IPs
- Tune thresholds
- Use geo-location filtering
