# AWS Cloud Security Incident Response Runbook

An incident response runbook for a simulated AWS environment, with a CloudFormation stack that provisions alerting and two Lambda auto-remediation playbooks. Mapped to the NIST SP 800-61 lifecycle.

> **Sandbox only.** The template creates intentionally vulnerable resources (a publicly readable S3 bucket and a security group open to the internet). Use fake data and delete the stack when done.

## What's inside

| File | Purpose |
|---|---|
| `ir-stack.yaml` | CloudFormation template: vulnerable resources, SNS topic, alert Lambda, 2 remediation playbooks |
| `incident-response-runbook.pdf` | Runbook: detection, analysis, containment, eradication, recovery, manual procedures |

## Architecture

```
API call -> CloudTrail -> EventBridge
   |-- Alert rule  -> AlertFunction (Lambda)        -> SNS -> email
   |-- S3 rule     -> Playbook 1: S3 remediation    -> SNS notice
   |-- SG rule     -> Playbook 2: SG remediation    -> SNS notice
Lambda failure -> SNS ("automation failed, use manual runbook")
```

## Playbooks

1. **S3 public exposure:** enables all four Block Public Access settings, resets public ACLs, tags the bucket, emails the previous policy as evidence.
2. **Open security group:** revokes inbound rules open to `0.0.0.0/0` / `::/0` (except TCP 80/443), tags the group, emails the revoked rules.

Both playbooks are idempotent, ignore their own actions (no loops), and have failure notifications.

## Deploy

```bash
aws cloudformation deploy \
  --template-file ir-stack.yaml \
  --stack-name ir-runbook-lab \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides AlertEmail=you@example.com VpcId=vpc-xxxxxxxx AutoRemediate=false
```

Confirm the SNS subscription email. Account-level S3 Block Public Access must be off in the sandbox.

`AutoRemediate=false` = alert only. `AutoRemediate=true` = alert and auto-fix.

##
