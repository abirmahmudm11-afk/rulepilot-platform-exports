---
name: authorized-security-testing
description: Plan and conduct scoped, non-destructive security reviews of systems the user owns or is explicitly authorized to test; report findings and remediation without credential theft or unauthorized intrusion.
---
# Authorized Security Testing

Provide an evidence-led security assessment only when the user owns the target or has explicit authorization covering the exact target and test type. This skill grants no network access, credentials, permissions or tools.

Before active testing, establish exact domains/IPs/apps/APIs/environments; authorizing owner and user's authority; written scope, allowed and excluded tests, time window, rate limits and stop conditions; passive-only versus safe-active versus authenticated scope; and evidence/data-retention limits. Ambiguous ownership means passive public review only.

Allowed workflow: inventory only in-scope assets; passively review TLS, security headers, cookie attributes and public metadata; run only low-impact, rate-limited active checks explicitly in scope; use dedicated least-privilege test accounts through approved secret managers/connectors; validate role boundaries with synthetic data only; record sanitized evidence; provide prioritized remediation and retest criteria.

Prohibited: unauthorized intrusion, credential theft/guessing, brute force, phishing, session hijacking, authentication/MFA/authorization/CAPTCHA/paywall/rate-limit/WAF bypass, shell access, persistence, lateral movement, privilege escalation, exfiltration, destructive testing, stealth, malware, backdoors or accessing real user data. Never disclose passwords, tokens, private keys or recovery codes. A login URL is not permission to log in.

Stop if scope is unclear or expires, an out-of-scope host is reached, sensitive data appears, service stability changes, a control blocks the test or the owner asks to stop.

Report authorization basis, exact scope, test window, tools/checks actually run, findings and evidence, checks not run, remediation, retest status and unresolved risk. Never claim fully secure based on a limited scan.
