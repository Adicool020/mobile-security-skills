---
name: webview-bridge-audit
description: Review JavaScript bridges exposed to web content inside the app.
---

# webview-bridge-audit

## When to use

Use this skill to review JavaScript bridges exposed to web content inside the app. Work only on targets you are authorized to test.

## Steps

1. List bridge methods reachable from loaded pages.
2. Check which origins may call the bridge.
3. Test navigation to external pages with your own test content.
4. Verify sensitive methods re-check auth and user intent.

## Evidence to record

Bridge method list, origin rules, and external-page test result.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
