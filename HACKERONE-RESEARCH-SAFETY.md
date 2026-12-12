
HackerOne Research Safety Profile

Status: Configuration template — NOT authorization to test any asset.

Target supplied by operator: "https://travel.crypto.com"

Operating principle: Default-deny. No active testing is permitted until the current HackerOne program policy has been reviewed and the specific testing method has been confirmed as allowed.

---

1. Default-Deny Operating Mode

The default operating mode is "PASSIVE_ONLY".

While in this mode:

- No HTTP probing, crawling, fuzzing, exploitation, port scanning, or vulnerability scanning.
- No authentication attempts or account actions.
- No automated attack chains or autonomous exploitation.
- No unattended commander, worker, or watchdog loops against production targets.
- No use of "--dangerously-skip-permissions" or equivalent permission bypasses.
- No automatic report submission.
- No attempts to access or extract sensitive information.

Sapper must not initiate active network traffic while operating in "PASSIVE_ONLY" mode.

2. Scope Restrictions

The only operator-supplied hostname in this profile is:

"travel.crypto.com"

This does not independently establish that the hostname is currently eligible for testing.

Before any active testing:

1. Verify the exact asset in the official Crypto.com HackerOne program.
2. Review all excluded assets and vulnerability categories.
3. Verify permitted testing techniques.
4. Verify automation and scanner restrictions.
5. Verify the program's published request limits.

Additional restrictions:

- Do not follow redirects to other hostnames.
- Do not scan adjacent subdomains or discovered IP ranges.
- Do not test third-party infrastructure unless explicitly authorized.
- Do not interact with employees, customers, or unrelated users.
- Do not perform social engineering, phishing, malware deployment, or denial-of-service testing.

If scope is unclear, stop.

3. Network Restrictions

Application-level instructions are not sufficient security controls.

Network restrictions must be enforced independently through a default-deny firewall or egress proxy.

Required controls:

- Deny all destinations by default.
- Permit only explicitly approved hostnames and ports.
- Block direct IP connections that bypass hostname restrictions.
- Prevent DNS and redirect-based scope bypasses.
- Block access to all unapproved external destinations.
- Maintain a central record of permitted destinations.

Do not rely on an AI agent to enforce its own network boundaries.

4. Rate Limits and Concurrency

No numeric request rate is authorized by this profile.

Until the official program publishes or confirms a permitted rate:

Active request rate: ZERO.

If active testing is subsequently confirmed as permitted:

- Configure one centralized request limiter.
- Apply the limit across all workers, not separately per agent.
- Use concurrency one by default.
- Stay below the program's published maximum.
- Respect "Retry-After" responses.
- Back off on HTTP 429 and unexpected 5xx responses.
- Stop if the service becomes unstable or testing triggers blocking.

Never invent or assume a permitted request rate.

5. Human Approval Requirements

Require explicit human approval before:

- Enabling active testing.
- Sending requests beyond permitted passive collection.
- Performing authenticated testing.
- Testing a new vulnerability category.
- Performing any action that changes application state.

Use only test accounts and data that the program explicitly permits.

No destructive payloads, unauthorized transactions, or state-changing actions are allowed.

Every potential finding must be manually reviewed and reproduced safely before reporting.

6. Sensitive Data Protection

Never intentionally access, collect, store, or disclose:

- Customer personal information.
- Financial information.
- Authentication credentials.
- Session cookies or access tokens.
- Private account information.
- Other sensitive user data.

If sensitive information is unexpectedly encountered:

1. Stop testing immediately.
2. Do not explore further.
3. Do not download or retain the information.
4. Record only the minimum non-sensitive evidence necessary.
5. Follow the program's responsible disclosure instructions.

7. Kill Switch and Audit Logging

The operator must be able to stop all workers and revoke network access immediately.

Maintain an audit log containing:

- Timestamp.
- Approved hostname.
- HTTP method.
- Response status.
- Worker identity.
- Human approval reference.

Never log passwords, cookies, tokens, API keys, or sensitive request and response bodies.

Use finite execution budgets and session durations.

Immediately stop when:

- Scope becomes uncertain.
- Program policy is ambiguous.
- An unexpected redirect occurs.
- Sensitive data is encountered.
- A rate-limit response occurs.
- Service degradation is observed.
- The operator activates the kill switch.

8. Reporting Requirements

All findings must be submitted through the official HackerOne reporting process.

Reports must contain:

- Clear vulnerability description.
- Affected in-scope asset.
- Reproduction steps.
- Minimal, non-destructive proof of concept.
- Demonstrated security impact.
- Relevant screenshots or sanitized evidence.

Do not automatically submit reports.

Do not claim impact that has not been demonstrated.

9. Deployment Checklist

Before enabling any active testing, verify every applicable item:

- [ ] Current Crypto.com HackerOne policy reviewed.
- [ ] Exact target asset confirmed in scope.
- [ ] Testing techniques explicitly permitted.
- [ ] Automation and scanner permissions confirmed.
- [ ] Published request limits documented.
- [ ] Default-deny network restrictions configured.
- [ ] Redirect and DNS/IP bypass protections tested.
- [ ] Centralized rate limiter configured.
- [ ] Kill switch tested.
- [ ] No unnecessary secrets mounted into worker containers.
- [ ] Passive-only configuration reviewed.
- [ ] Human approval process documented.

---

FINAL OPERATING RULE

Until all applicable deployment checklist items are verified:

MODE = PASSIVE_ONLY

ACTIVE TESTING = DISABLED

AUTONOMOUS EXPLOITATION = DISABLED

AUTOMATIC REPORT SUBMISSION = DISABLED

This profile supplements the official HackerOne program policy. It never overrides or expands the authorization granted by Crypto.com.
