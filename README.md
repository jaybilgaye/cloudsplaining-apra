# cloudsplaining-apra

> Run a **CPS 234 IAM least-privilege review** with [Cloudsplaining](https://github.com/salesforce/cloudsplaining)
> (Salesforce) — mapping its IAM risk findings to APRA CPS 234 paragraph 21 (access control).

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Keywords:** Cloudsplaining APRA · CPS 234 IAM review · AWS least privilege APRA · IAM policy assessment Australia

---

## What this is

Cloudsplaining scans an account's IAM policies and reports least-privilege risks. Its risk
categories aren't customisable, so this isn't a new ruleset — it's a **workflow + mapping**
that turns Cloudsplaining's output into a CPS 234 ¶21 access-control review, plus a tuned
`exclusions.yml`.

## Mapping: Cloudsplaining risk → CPS 234 ¶21 (implementation of controls — access)

| Cloudsplaining finding | What it means | CPS 234 ¶21 relevance |
|---|---|---|
| **Privilege escalation** | Policy lets a principal grant itself more access | Excessive entitlements — the core least-privilege failure |
| **Data exfiltration** | Read/exfil actions (`s3:GetObject`, etc.) on `*` | Confidentiality of information assets |
| **Resource exposure** | Can modify resource-based policies / share resources | Prevent unauthorised disclosure |
| **Infrastructure modification** | Broad write/delete on `*` | Integrity & availability of information assets |
| **Credentials exposure** | Actions that return credentials | Access-control / credential protection |
| **Privileged / wildcard policies** | `*:*` or admin-equivalent customer policies | Least privilege that "survives an audit" |

A clean Cloudsplaining report (after justified exclusions) is concrete evidence for the
access-control element of CPS 234 ¶21.

## Usage

```bash
pip install cloudsplaining

# 1. Download the account's IAM authorization details (read-only)
cloudsplaining download -o report

# 2. Scan, applying the tuned exclusions, into an HTML + JSON report
cloudsplaining scan -i report/<account>.json -e exclusions.yml -o report
```

`exclusions.yml` here excludes AWS service-linked roles and read-only auditor roles so the
report focuses on genuinely risky *customer* policies. Tune it to your environment.

> ⚠️ The generated report contains your account's IAM analysis — it is **gitignored** (`report/`).
> Do not commit it; it is account-specific evidence, not a shareable artifact.

## Status

✅ **v1 — validated.** Run live against a real account (download + scan succeed). Ships as a
workflow + exclusions config + mapping; per the scoping note, Cloudsplaining is a tool/content
play, not a code contribution (its risk categories are fixed).

## Related

- 📖 Blog: [IAM Policy Evaluation Logic — the diagram AWS should have made](https://aiopsone.com/blog/iam-policy-evaluation-logic) — how the access these findings flag is actually evaluated.
- 🌐 More at **[aiopsone.com](https://aiopsone.com)**.
