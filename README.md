# M8.03 - Run First Compliance Scan with Security Hub

## Learning Objectives
- Enable AWS Security Hub in your account
- Run CIS AWS Foundations Benchmark compliance scan
- Interpret scan results and validate findings
- Group findings by severity and prioritize remediation

## Description
This lab demonstrates how to use AWS Security Hub to run an automated compliance scan against the CIS AWS Foundations Benchmark. Security Hub acts as an automated inspector that checks your AWS account against ~60 security controls and reports what passes and what fails.

## Architecture
```mermaid
graph LR
    A[AWS Account] --> B[Security Hub]
    B --> C[CIS Benchmark v1.4.0]
    C --> D[~60 Security Controls]
    D --> E[Findings]
    E --> F[CRITICAL]
    E --> G[HIGH]
    E --> H[MEDIUM]
    E --> I[LOW]
    F --> J[Remediation]
```

## Scan Results Summary
| Severity | Count |
|----------|-------|
| 🔴 Critical | 1 |
| 🟠 High | 19 |
| 🟡 Medium | 32 |
| 🟢 Low | 7 |
| **Total** | **59** |

## Remediation
- ✅ SSM documents block public sharing — deshabilitado via CLI
- ✅ Security groups con puerto 22 abierto a 0.0.0.0/0 — eliminados

## Files
- `compliance-report.md` — análisis completo de findings y plan de remediación
- `screenshots/security-hub-dashboard.png` — dashboard de Security Hub
- `screenshots/ssm-remediation.png` — evidencia de remediación SSM

## Commands Used
```bash
# Activar Security Hub
aws securityhub enable-security-hub

# Activar CIS Benchmark
aws securityhub batch-enable-standards \
  --standards-subscription-requests StandardsArn="arn:aws:securityhub:us-east-1::standards/cis-aws-foundations-benchmark/v/1.4.0"

# Ver findings fallidos
aws securityhub get-findings \
  --filters '{"ComplianceStatus": [{"Value": "FAILED", "Comparison": "EQUALS"}]}' \
  --max-results 100

# Remediar SSM public sharing
aws ssm