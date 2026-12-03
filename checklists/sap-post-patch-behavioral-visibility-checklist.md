# Post-Patch SAP Behavioral Visibility Checklist (ICM2SHELL / PROXYGATE / SAML2)

Companion checklist for **TraceSecure™** (A Product of SAPSOL Technologies LLC):
- **Blog:** [After ICM2SHELL and PROXYGATE: Why SAP Behavioral Visibility Matters Beyond Patch Day](https://www.tracesecure.ai/blogs/after-icm2shell-proxygate-sap-behavioral-visibility?utm_source=github&utm_medium=distribution&utm_campaign=TRACESECURE-2026-W49)
- **16-Page Whitepaper:** [SAP Behavioral Visibility Beyond Patch Day](https://www.tracesecure.ai/whitepapers/sap-behavioral-visibility-beyond-patch-day-whitepaper?utm_source=github&utm_medium=distribution&utm_campaign=TRACESECURE-2026-W49)

## Checklist
- [ ] Apply kernel and Web Dispatcher updates for ICM2SHELL (Notes 3778530 / 3778556).
- [ ] Apply PROXYGATE Note 3798345 and verify SAP Gateway `secinfo` / `reginfo` ACLs.
- [ ] Apply SAML2 Service Provider Note 3849308 and monitor privileged/off-hours sessions.
- [ ] Enable real-time behavioral telemetry on `XK02`, `LFBK`, `F110`, and external RFC calls.
