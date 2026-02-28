# Incident Scenarios & Response Steps

## Scenario 1: SSH Brute Force Attack

✅Detection
Multiple failed SSH login attempts.

✅Investigation
- Extract source IP
- Check if login succeeded
- Review authentication logs

✅Response
1. Block source IP
2. Enable Fail2Ban
3. Enforce SSH key authentication
4. Reset user passwords


## Scenario 2: Windows Privilege Escalation

✅Detection
Unexpected admin privilege assignment.

✅Investigation
- Verify legitimacy
- Check user activity logs
- Confirm group membership

✅Response
1. Remove admin privileges
2. Audit user activity
3. Apply least privilege principle
4. Notify SOC lead

## Scenario 3: Malware Simulation (EICAR)

✅Detection
Malicious hash match.

✅Investigation
- Confirm file location
- Check process execution
- Review network connections

✅Response
1. Isolate endpoint
2. Remove malicious file
3. Run full antivirus scan
4. Reset credentials

## Scenario 4: Data Exfiltration Attempt

✅Detection
Unusual outbound data spike.

✅Investigation
- Check firewall logs
- Identify destination IP
- Review file access logs

✅Response
1. Block outbound connection
2. Disable compromised account
3. Preserve logs
4. Conduct forensic review
