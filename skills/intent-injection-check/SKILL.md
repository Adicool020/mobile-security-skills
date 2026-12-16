---
name: intent-injection-check
description: Test exported Android components for intent-based abuse.
---

# intent-injection-check

## When to use

Use this skill to test exported Android components for intent-based abuse. Work only on targets you are authorized to test.

## Steps

1. Send intents to exported activities with your own test app.
2. Check URI grants and nested intent forwarding.
3. Look for components that load URLs or files from intent extras.
4. Verify permission checks on providers and receivers.

## Evidence to record

Components tested, intent payloads, and observed behavior.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
