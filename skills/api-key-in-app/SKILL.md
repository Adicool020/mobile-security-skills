---
name: api-key-in-app
description: Find embedded API keys and judge what they actually unlock.
---

# api-key-in-app

## When to use

Use this skill to find embedded API keys and judge what they actually unlock. Work only on targets you are authorized to test.

## Steps

1. Search strings, resources, and config for key-like values.
2. Identify the service and restrictions on each key.
3. Test key scope only against your own accounts or harmless endpoints.
4. Record key type and restrictions without publishing the value.

## Evidence to record

Key locations, service, restriction status, and impact summary.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
