# Making telemetry pipelines more reliable
**Individual open-source contributor fellowship proposal · Nishant Agarwal**

**Requested support:** INR 100,000 (one-time) · **Proposed period:** 1 March–31 May 2027 · **Commitment:** approximately 20 hours/week (260 hours over 13 weeks) · **Primary upstream:** OpenTelemetry Collector (core and contrib)

## Why this work matters

Reliable telemetry is fundamental to operating software: when a collector silently loses data, mishandles failures, or stops accepting data, engineers may lose visibility precisely when their systems need it most. OpenTelemetry provides vendor-neutral observability infrastructure. Small, well-tested fixes to shared collection components benefit downstream users without requiring them to purchase a proprietary service.

I propose to spend three months extending my existing contributions to the Collector, concentrating on failure recovery, data correctness and regression protection in Go. I am requesting support for my own contributor time, not for the OpenTelemetry project as an organization. I am not claiming maintainer status, endorsement or permission to solicit funds on its behalf.

As an Indian undergraduate at Bennett University, I want to turn intermittent open-source contributions into sustained, review-driven engineering work. This fellowship would reserve consistent time for reproducing reported problems, writing maintainable fixes, responding to upstream review, and publicly documenting the work. It would also provide a pathway to bring more Indian students into infrastructure-focused FOSS contributions.

## Evidence of readiness

My public contribution record, as audited on 27 December 2026, includes **20 merged pull requests across 19 external repositories**, including two merged Go contributions to the OpenTelemetry Collector ecosystem. Those merged PRs comprise 51 commits. My relevant work includes:

| Upstream contribution | What I delivered |
|---|---|
| [OpenTelemetry Collector Contrib #53100](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53100) | Fixed synchronization of shared rate counters and preservation of the newest sample; added three regression tests, including a concurrent test with 64 goroutines. |
| [OpenTelemetry Collector #16144](https://github.com/open-telemetry/opentelemetry-collector/pull/16144) | Masked literal environment-variable defaults in configuration snapshots. |
| [ClickHouse #114003](https://github.com/ClickHouse/ClickHouse/pull/114003) | Corrected Raft log rewrite ordering that could cause a Keeper restart failure after a crash; included in the 26.8 release series. |
| [Nethermind #12739](https://github.com/NethermindEth/nethermind/pull/12739) | Corrected Ethereum sync reporting and added regression coverage for a large gap between local and target heights. |
| [Mastra #20518](https://github.com/mastra-ai/mastra/pull/20518) and [#20487](https://github.com/mastra-ai/mastra/pull/20487) | Added eight tests across workflow restart and tool-approval fixes. |

[GitHub profile](https://github.com/nishant-uxs) · [All public merged external PRs](https://github.com/search?q=author%3Anishant-uxs+is%3Apr+is%3Amerged+is%3Apublic+-user%3Anishant-uxs&type=pullrequests)

The record demonstrates relevant experience with upstream review, concurrent state, failure recovery and regression tests. The test conditions above are not production-performance claims.

## Technical scope

Work will prioritize existing upstream issues affecting correctness or recoverability, rather than proposing a separate product. Initial candidates (open and unassigned when checked on 28 December 2026; not reserved or endorsed) include:

- [Collector #16705](https://github.com/open-telemetry/opentelemetry-collector/issues/16705): Investigate queue recovery and shutdown behavior when a destination is unavailable; use a controlled reproducer to protect backlog retention.
- [Collector #16761](https://github.com/open-telemetry/opentelemetry-collector/issues/16761): Investigate the appropriate error classification when a request exceeds the configured queue capacity.
- [Collector #12495](https://github.com/open-telemetry/opentelemetry-collector/issues/12495): Reproduce reported component status-reporting concurrency problems and evaluate a regression test.

These issues are examples of the proposed work, not a promise that every example will be fixed by me. Before implementation, I will check current status and existing PRs, seek maintainer input on the scope, and substitute comparable open work if an issue has already been resolved or claimed. No change will bypass normal code ownership, review or security-reporting processes.

The engineering workflow will be: reproduce the failure with minimal configuration or a focused Go test; isolate the root cause; agree on the expected semantics in the upstream discussion; submit a scoped change with regression coverage; respond to review; and record verifiable results. Where appropriate, use targeted race-detector runs and deterministic test fixtures rather than relying on flaky timing tests.

## Milestones and evidence

| Milestone | Deliverables and evidence |
|---|---|
| March 2027 — Reproduction and scope | Confirm a maintainer-aligned backlog of at least three candidate issues; publish at least two reproducible cases or test harnesses; submit at least one tested upstream fix. Publish a monthly progress update with issue, PR and test links. |
| April 2027 — Implementation and review | Submit at least two further substantive, scoped upstream PRs, accompanied by regression tests; run relevant package tests and race checks where appropriate; address outstanding review feedback and publish the second update. |
| May 2027 — Consolidation and knowledge transfer | Submit at least one additional substantive PR (four in total), complete a public reliability troubleshooting guide or reproducible test walkthrough, and publish a final report and one community-facing technical walkthrough, talk or article. Continue driving open PRs through review. |

**Acceptance evidence:** four substantive upstream PR submissions as a target, at least three documented reproducible cases, regression tests with each applicable change, three monthly public progress reports and one reusable technical learning resource. Merged PRs are desirable but dependent on independent maintainers; the fellowship will measure delivered patches, evidence and review responsiveness, not guarantee merges or inflate PR counts. If work reveals a sensitive security issue, follow the upstream coordinated disclosure process and report only what can be safely disclosed.

## Funding and accountability

| Item | INR |
|---|---:|
| Contributor stipend (approximately 260 hours of engineering, testing, review and knowledge transfer) | 100,000 |
| Additional infrastructure, travel or equipment requested | 0 |
| **Total one-time fellowship request** | **100,000** |

This represents approximately INR 385/hour for the proposed commitment. Existing development equipment will be used. The grant would support contributor time rather than a new proprietary service, paid API credits or an unrelated product. I am willing to agree on the funder's reporting and disbursement schedule, and to rescope the work if the available award is smaller.

All submitted upstream code and tests will follow the respective project's license and contribution requirements. Public technical reports will link to the actual upstream issue, PR, tests and outcomes. I will disclose overlap with any other award for the same work before accepting overlapping funding.

## Community and sustainability

I will make the learning reusable for Indian students by sharing a practical, publicly accessible guide to reproducing and testing reliability bugs in the Collector. I will offer a technical walkthrough to a university or local FOSS community and post a project update on an appropriate public forum. After the grant period, I intend to continue responding to outstanding upstream reviews, helping reproduce related issues, and contributing to the same ecosystem.

I am seeking a focused individual fellowship for work in an existing FOSS ecosystem. The scope and schedule are proposed, subject to the funder's eligibility and review and to upstream maintainer coordination. I would welcome advice on whether the individual-grant route or a maintainer-supported Season of Commits arrangement is the appropriate mechanism.

**Contact:** agarwalnishant812@gmail.com
