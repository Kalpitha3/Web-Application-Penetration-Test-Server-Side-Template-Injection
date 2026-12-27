# Web Application Penetration Test: Server-Side Template Injection

A sanitized write-up of my part of a team assessment for CSYS6670, Advanced Web Application Penetration Testing (University of New Haven, Fall 2026). The full team assessed four applications; this covers the one assigned to me, **Reports Studio**.

> Testing was authorized and performed only against a course lab. Hosts, tokens, credentials and screenshots have been removed.

**Skills shown:** web application testing, Burp Suite, access control testing, CVSS scoring, remediation reporting.

## Summary

| Item | Detail |
| --- | --- |
| Finding | Server-Side Template Injection (SSTI) leading to command execution |
| Severity | High, CVSS 3.1 score 7.2 |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | CWE-1336, CWE-94 |
| Stack | Python, Werkzeug, Jinja2 (Flask inferred) |
| Tool | Burp Suite (manual testing) |

## Method

1. Mapped the application's pages and parameters.
2. Sent harmless HTML markers and out-of-range values to each input.
3. Checked access control on the admin template page as a regular user.
4. Probed the admin template preview for server-side evaluation.
5. Ran one read-only command (`id`) to prove impact, then stopped.

## Finding

The admin template preview evaluated user-supplied Jinja2 without a sandbox. An administrator could run operating system commands as the application's service account. Privilege escalation and container or host escape were not attempted or demonstrated.

## Remediation

- Do not render user-written templates with an unsandboxed Jinja2 environment.
- Preferably, replace free-form templates with an allow-list of named placeholders.
- At minimum, use `jinja2.sandbox.SandboxedEnvironment`.

## Detection ideas for a SOC

These are suggestions; I did not test them in the lab.

- Alert on template syntax such as `{{`, `__globals__` or `__import__` in requests to template endpoints. Decode URL encoding first.
- Alert when the web application's process starts a shell or system command.
- Review who holds admin rights and log every template change.

## What held up

| Area | Result |
| --- | --- |
| HTML probes on reports, exports, schedules and metrics inputs | Output was HTML-encoded |
| Admin template page as a regular user (GET and POST) | 403 Forbidden |
| Guessed hidden routes | 404 Not Found |

**Minor issue:** the export `format` parameter accepted values outside its dropdown. No script injection resulted, but the server should validate it.

## AI assistance

I used an AI assistant (Claude) to help plan tests, interpret responses and draft the report. I sent every request manually.
