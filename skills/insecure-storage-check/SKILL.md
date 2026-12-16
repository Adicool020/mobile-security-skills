---
name: insecure-storage-check
description: Find sensitive data in preferences, files, and local databases.
---

# insecure-storage-check

## When to use

Use this skill to find sensitive data in preferences, files, and local databases. Work only on targets you are authorized to test.

## Steps

1. Inspect app storage on your own test device after normal use.
2. Look for tokens, passwords, and personal data in plain text.
3. Check whether storage is excluded from backups where required.
4. Verify logout and account switch clear sensitive records.

## Evidence to record

Storage locations, data types found, and clearing behavior.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
