# mobile-security-skills

Mobile app security skills: manifests, storage, deep links, webviews, and pinning. Authorized testing only.

## Skills

- [android-manifest-review](skills/android-manifest-review/SKILL.md): Review exported components, permissions, and backup settings in the manifest.
- [ios-plist-review](skills/ios-plist-review/SKILL.md): Review Info.plist, entitlements, and URL schemes for exposure.
- [deep-link-audit](skills/deep-link-audit/SKILL.md): Test deep links that open sensitive screens or actions without auth.
- [insecure-storage-check](skills/insecure-storage-check/SKILL.md): Find sensitive data in preferences, files, and local databases.
- [certificate-pinning-review](skills/certificate-pinning-review/SKILL.md): Verify pinning exists, fails closed, and covers all API hosts.
- [webview-bridge-audit](skills/webview-bridge-audit/SKILL.md): Review JavaScript bridges exposed to web content inside the app.
- [biometric-gate-check](skills/biometric-gate-check/SKILL.md): Verify biometric unlock actually gates keys and sensitive actions.
- [backup-exposure](skills/backup-exposure/SKILL.md): Check cloud and local backups do not leak app secrets.
- [intent-injection-check](skills/intent-injection-check/SKILL.md): Test exported Android components for intent-based abuse.
- [api-key-in-app](skills/api-key-in-app/SKILL.md): Find embedded API keys and judge what they actually unlock.

## License

MIT. See [LICENSE](LICENSE).
