---
name: ios-plist-review
description: Review Info.plist, entitlements, and URL schemes for exposure.
---

# ios-plist-review

## When to use

Use this skill to review Info.plist, entitlements, and URL schemes for exposure. Work only on targets you are authorized to test.

## Steps

1. List URL schemes and universal-link domains.
2. Check App Transport Security exceptions and their scope.
3. Review entitlements for keychain groups and app groups.
4. Look for embedded keys or endpoints in plist and config files.

## Evidence to record

Scheme list, ATS exceptions, entitlements, and embedded config notes.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
