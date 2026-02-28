# Incident Response Workflow

## 1. SOC Operational Model

✅Alert → Triage → Escalation → Containment → Eradication → Recovery → RCA → Closure

## 2. Alert Triage Process

### Step 1: Alert Validation

- Check rule ID
- Verify timestamp
- Confirm affected host

### Step 2: Severity Assessment

✅Based on:
- Business impact
- Threat type
- Asset criticality

## 3. Analyst Roles

| Role | Responsibility |
|------|---------------|
| L1 | Initial validation |
| L2 | Deep investigation |
| L3 | Advanced response |
| SOC Lead | Decision making |

## 4. Containment Actions

- Block IP
- Isolate endpoint
- Disable account
- Kill malicious process

## 5. Post-Incident Activities

- Root Cause Analysis
- Documentation
- Lessons learned
- Rule tuning
- SLA review

## 6. SLA Matrix

| Severity | Response Time |
|-----------|--------------|
| Critical | Immediate |
| High | < 1 hour |
| Medium | < 4 hours |
| Low | 24 hours |
