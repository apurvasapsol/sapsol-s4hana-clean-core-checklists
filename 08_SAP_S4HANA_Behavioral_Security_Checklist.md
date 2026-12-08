# SAP S/4HANA & BTP Behavioral Security Checklist

**Maintained by:** [SAPSOL Technologies LLC](https://sapsol.com/) & [TraceSecure™](https://sapsol.com/tracesecure-ai/) ([tracesecure.ai](https://www.tracesecure.ai/))  
**Regional Delivery:** [SAP Consulting Services in Mississauga, Ontario](https://sapsol.com/sap-consulting-mississauga/) & Santa Clara, California

---

## 1. Post-Patch & Perimeter Assumptions
- [ ] Verify SAP Security Notes and kernel/ICM patches are applied on schedule, while recognizing patch-day controls do not detect valid-credential misuse or post-patch behavioral anomalies.
- [ ] Monitor RFC, OData, HTTP/ICM, and BTP destination endpoints for unusual outbound calls, mass table exports, or off-hours batch execution.
- [ ] Pair perimeter WAF/Turnstile controls with internal behavioral telemetry inside SAP S/4HANA and ECC.

## 2. Role Governance & Privilege Drift
- [ ] Audit `SAP_ALL`, `SAP_NEW`, debug-with-replace (`S_DEVELOP`), and table-maintenance (`S_TABU_DIS` / `S_TABU_NAM`) assignments quarterly.
- [ ] Detect dormant user IDs, emergency Firefighter/EAM sessions outside change windows, and privilege escalation sequences.
- [ ] Enforce Segregation of Duties (SoD) across FI/CO, MM, SD, and Basis administration.

## 3. Clean Core & BTP Integration Security
- [ ] Keep custom extensions side-by-side on SAP BTP rather than modifying standard SAP core objects.
- [ ] Migrate legacy SAP PI/PO channels to governed SAP Integration Suite APIs with mutual TLS / OAuth2 scopes.
- [ ] Validate data access permissions before enabling SAP Joule or enterprise AI agents on ERP datasets.

## 4. Continuous Behavioral Visibility (TraceSecure™)
- [ ] Baseline normal user, RFC, and background-job execution patterns across production S/4HANA and ECC systems.
- [ ] Alert in real time on anomalous transaction sequences, sensitive table reads, and unusual download volumes.
- [ ] Correlate behavioral telemetry with change tickets and identity governance logs.

---

## Related Resources
- [SAPSOL + TraceSecure™ Enterprise Security](https://sapsol.com/tracesecure-ai/)
- [Zero Trust for SAP S/4HANA: Behavioral Defense](https://sapsol.com/zero-trust-sap-s4hana-behavioral-defense/)
- [After ICM2Shell & ProxyGate: SAP Behavioral Visibility (TraceSecure.ai)](https://www.tracesecure.ai/blogs/after-icm2shell-proxygate-sap-behavioral-visibility)
- [SAP Behavioral Visibility Beyond Patch Day Whitepaper (TraceSecure.ai)](https://www.tracesecure.ai/whitepapers/sap-behavioral-visibility-beyond-patch-day-whitepaper)
- [SAP Security & Compliance Assessment Tool](https://sapsol.com/sap-security-compliance-assessment/)
- [Request a Free Live SAP Proof of Concept](https://sapsol.com/free-sap-poc/)
