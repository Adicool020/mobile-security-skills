---
name: backup-exposure
description: Check cloud and local backups do not leak app secrets.
---

# backup-exposure

## When to use

Use this skill to check cloud and local backups do not leak app secrets. Work only on targets you are authorized to test.

## Steps

1. Review backup inclusion rules for databases and preferences.
2. Create a backup of your test device and inspect app data.
3. Check tokens and keys are excluded or encrypted.
4. Verify restore onto a fresh install does not revive old sessions.

## Evidence to record

Backup contents summary, excluded items, and restore behavior.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
