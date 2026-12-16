---
name: certificate-pinning-review
description: Verify pinning exists, fails closed, and covers all API hosts.
---

# certificate-pinning-review

## When to use

Use this skill to verify pinning exists, fails closed, and covers all API hosts. Work only on targets you are authorized to test.

## Steps

1. Proxy your own test device traffic and observe connection failures.
2. Check pinning on primary and secondary API domains.
3. Review backup pins and rotation handling in code or config.
4. Confirm error handling does not fall back to unpinned requests.

## Evidence to record

Hosts tested, pinning result per host, and fallback behavior.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
