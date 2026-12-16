---
name: biometric-gate-check
description: Verify biometric unlock actually gates keys and sensitive actions.
---

# biometric-gate-check

## When to use

Use this skill to verify biometric unlock actually gates keys and sensitive actions. Work only on targets you are authorized to test.

## Steps

1. Check what unlocks after biometric success: UI only or real keys.
2. Test fallback to device PIN and its strength requirements.
3. Review enrollment-change invalidation of stored keys.
4. Confirm sensitive actions re-prompt where the design claims they do.

## Evidence to record

Gate points, fallback behavior, and key invalidation result.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
