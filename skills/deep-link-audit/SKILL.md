---
name: deep-link-audit
description: Test deep links that open sensitive screens or actions without auth.
---

# deep-link-audit

## When to use

Use this skill to test deep links that open sensitive screens or actions without auth. Work only on targets you are authorized to test.

## Steps

1. Enumerate schemes and link patterns from the app and docs.
2. Open links for account, payment, and settings screens while logged out.
3. Check parameters that select users, orders, or redirect targets.
4. Verify links re-check session and ownership before acting.

## Evidence to record

Link patterns tested, auth state, and screen/action reached.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
