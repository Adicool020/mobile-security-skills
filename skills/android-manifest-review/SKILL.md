---
name: android-manifest-review
description: Review exported components, permissions, and backup settings in the manifest.
---

# android-manifest-review

## When to use

Use this skill to review exported components, permissions, and backup settings in the manifest. Work only on targets you are authorized to test.

## Steps

1. List exported activities, services, receivers, and providers.
2. Check each exported component for caller validation.
3. Review requested permissions against actual features.
4. Verify backup, debuggable, and cleartext-traffic flags.

## Evidence to record

Exported component table, permission notes, and flag values.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
