[![ProofCommit: critical backend systems. Built, modernized, and verified.](https://raw.githubusercontent.com/proofcommit/.github/main/profile/assets/proofcommit-banner.png)](https://proofcommit.com/)

<div align="center">

[Assessment](https://proofcommit.com/assessment) · [Services](https://proofcommit.com/services) · [Articles](https://proofcommit.com/articles) · [Start a project](https://proofcommit.com/contact)

</div>

ProofCommit builds and modernizes business-critical Java, Spring, and distributed systems, and adds production AI with human oversight.

**You work directly with [Ian Dancan](https://github.com/Dancan254)**, a backend engineer in Nairobi and co-founder of the Kenya Java User Group. He leads both the assessment and the engineering.

## Public work, failures included

**[InvoiceFlow](https://github.com/proofcommit/invoiceflow)** is our own reference application, not a client project. We upgrade it in public and keep the failed checks in the record.

[![InvoiceFlow's upgrade path: Spring Boot 2.7 to 3.0 to 3.5 are done, and 4.x is next. On 3.5 the automated recipe passed but the app didn't, until two manual fixes brought back all 13 tests.](https://raw.githubusercontent.com/proofcommit/.github/main/profile/assets/upgrade-path.png)](https://proofcommit.com/proof-spring-boot-3-5)

| Spring Boot | Status | What happened |
| --- | --- | --- |
| 2.7.18 → 3.0.13 | Merged | [The Jakarta jump](https://proofcommit.com/proof): Spring Security, SpringDoc, and the `javax` to `jakarta` move |
| 3.0.13 → 3.5.16 | [In review](https://github.com/proofcommit/invoiceflow/pull/2) | [The recipe passed. The application didn’t.](https://proofcommit.com/proof-spring-boot-3-5) Two manual fixes later, all 13 tests passed |
| 3.5.16 → 4.x | Next | |

### What the scanner said

![Dependency scanner findings fell from 115 on Spring Boot 3.0 to 71 on 3.5. 62 were resolved, 53 are still there, and 18 are new, from newer libraries.](https://raw.githubusercontent.com/proofcommit/.github/main/profile/assets/scan-before-after.png)

The new findings stay listed for triage. A lower count is progress, not proof that a system is secure. [How we turn a scan into a plan](https://proofcommit.com/dependency-cve-triage)

### From our security work

[![The Keycloak lab: on version 26.8.2 the attacker becomes treasury-admin and the payout request returns 200. On the patched 26.8.3 the attacker stays the attacker and gets 403.](https://raw.githubusercontent.com/proofcommit/.github/main/profile/assets/keycloak-lab.png)](https://yourjavaguy.substack.com/p/cve-2026-127227-how-a-keycloak-session)

**[A Keycloak session-state bug becomes a treasury admin token](https://yourjavaguy.substack.com/p/cve-2026-127227-how-a-keycloak-session)** breaks down CVE-2026-127227. You can [run the lab yourself](https://github.com/Dancan254/keycloak-cve-2026-127227), locally and with synthetic accounts.

**Purple Lab** ([proofcommit/purple-lab](https://github.com/proofcommit/purple-lab), private repo) is our scoped red-and-blue security testing tool in Java 25 and Spring AI. It probes web/API, Android and LLM integrations only inside an explicit allowlist, and a finding counts as proven only when a standalone script re-exploits it twice and a benign control passes. Candidate fixes are re-tested on throwaway branches before any draft PR is opened — the same proof-over-claims rule we apply to migrations.

Our security engineering tools (private org repositories — links open for org members):

- **[Purple Lab](https://github.com/proofcommit/purple-lab)** — our one security tool (scoped AI red/blue exploit-and-defense testing across web/API, Android and LLM integrations, plus built-in deterministic Spring static scanning, CycloneDX SBOM export and Verify invariant replay). Findings require two fresh PoC runs plus a benign control, and candidate fixes are re-tested on branches before draft PRs. The static scanner and Verify engine live inside the Purple Lab monorepo rather than as separate tools to install (the earlier standalone `spring-security-scanner` and `proofcommit-verify` repos are kept for history during transition).
- **[JWT Security Lab](https://github.com/proofcommit/jwt-security-lab)** and **[Fintech Security Lab](https://github.com/proofcommit/fintech-security-lab)** — local labs comparing vulnerable and hardened modes of the same app, with JUnit and Python attack suites that require the exploit to work on `vulnerable`, fail on `hardened` and leave benign controls green in both.


## What we do

| Build | Modernize | Apply AI |
| --- | --- | --- |
| Business APIs, event-driven workflows, and integrations designed for timeouts, retries, and duplicate messages. | Java and Spring upgrades one step at a time, with dependencies fixed and every step verified. | Document processing and internal assistants with evaluations, human approval, and a fallback. |
| **You keep:** working slices, tests, telemetry, and documentation. | **You keep:** a supported system, passing tests, and before-and-after scans. | **You keep:** a measured workflow that still works when the model is wrong. |

## Know what to fix first

The **[Production Readiness and Modernization Assessment](https://proofcommit.com/assessment)** covers architecture, code, data, integrations, security, observability, and delivery. You receive:

- A map of the system and its dependencies
- Findings with evidence and practical options
- A prioritized roadmap in phases
- Quick wins, and what to leave alone for now

Scope, timeline, and a fixed price are written down before work begins. The roadmap is yours, whether or not you continue with us.

## How we work

- **You see the evidence.** Every recommendation comes with the test, scan, or code behind it.
- **No unnecessary rewrites.** Each part has to earn its place, AI included.
- **Limited access by default.** Least privilege, and written approval before any disruptive testing.

---

<div align="center">

**[Tell us what you’re running and what worries you.](https://proofcommit.com/contact?project=assessment)**

Nairobi, Kenya · Working with teams anywhere

[LinkedIn](https://www.linkedin.com/company/proofcommit) · [X](https://x.com/your_javaguy)

</div>
