<img src="./assets/mohan-lal.svg" alt="Mohan Lal · Java Backend Engineer" width="100%" />

# Mohan Lal — Java Backend Engineer

Karachi, Pakistan · Remote

<p align="center">
  <a href="https://mhnuk2007.tech/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/mhnuk2007/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://finsim.mhnuk2007.tech/cockpit/">FinSim demo</a> &nbsp;·&nbsp;
  <a href="https://github.com/mhnuk2007">GitHub Profile</a> &nbsp;·&nbsp;
  <a href="https://github.com/mhnuk2007/my-contributions">Contributions</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgresql,kafka,docker,kubernetes,react,nextjs,typescript,angular,maven,gradle&theme=dark&perline=12" alt="Java, Spring, PostgreSQL, Kafka, Docker, Kubernetes, React, Next.js, TypeScript, Angular, Maven, Gradle" />
</p>

I build **Java and Spring Boot** services and write compatibility tests for **Jakarta EE**. I created and maintain [FinSim](https://github.com/mhnuk2007/finsim) to explore how payment systems recover when a bank moves money but its reply never arrives.

I’m self-taught and open to **remote Java backend roles**. [Connect on LinkedIn](https://www.linkedin.com/in/mhnuk2007/).

## Open-source work

| Project | My work |
| --- | --- |
| [FinSim](https://github.com/mhnuk2007/finsim) | I maintain the payment simulator and review contributions. **14 external contributors** authored **99 merged PRs** through December 27, 2026, excluding bots. |
| [Jakarta Data TCK Runner](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner) | I built a Maven and Arquillian runner to isolate compatibility tests and compare results across Java runtimes. |
| [Upstream contributions](https://github.com/mhnuk2007/my-contributions) | **21 merged PRs** outside my own repositories through December 27, 2026, including **19** in Eclipse, Jakarta EE and the Spring ecosystem. |

## Eclipse release recognition

**[Eclipse JNoSQL 1.1.17](https://www.eclipse.org/lists/jnosql-dev/msg00711.html)** · Otavio Santana thanked me by name in the release announcement. I added [asynchronous repository methods](https://github.com/eclipse-jnosql/jnosql/pull/764) using `CompletionStage`, improved [service discovery across class loaders](https://github.com/eclipse-jnosql/jnosql/pull/769) and fixed [access to page totals after a transaction ends](https://github.com/eclipse-jnosql/jnosql-extensions/pull/209).

**[Eclipse GlassFish 8.0.5](https://github.com/eclipse-ee4j/glassfish/releases/tag/8.0.5)** · My first GlassFish contribution was a [MongoDB smoke test for Jakarta Data repositories](https://github.com/eclipse-ee4j/glassfish/pull/26218). Both the release notes and the [OmniFish announcement](https://omnifish.ee/eclipse-glassfish-8-0-5/) credit that work.

## FinSim · What happens when a payment times out?

A bank credits a customer’s account, but its reply gets lost. **Can the sender safely retry?**

In [this simulation](https://github.com/mhnuk2007/finsim/blob/main/docs/scenarios/lost-credit-timeout-and-recovery.yaml), FinSim records the transfer as `UNKNOWN` and blocks a retry with the same key. During resolution, it checks the original debit and credit. If both banks confirm completion, FinSim closes the transfer without sending another credit.

**Try it in [Demo Mode](https://finsim.mhnuk2007.tech/cockpit/?tab=workbench&mode=demo&network=sandbox).** In a fresh tab, select **Lost Ack After Processing ($50)** once, then **Resolve Transfer**. The recipient’s balance stays at **$550** as the transfer changes from `UNKNOWN` to `COMPLETED`.

Four sample banks implement the same HTTP contract in Java, Python, TypeScript and Go.

I introduced the [Volunteer Maintainer Program](https://github.com/mhnuk2007/finsim/blob/main/docs/maintainer-program.md) to share code review and mentoring across the project. [Read the community discussion](https://github.com/mhnuk2007/finsim/issues/427) or [start contributing](https://github.com/mhnuk2007/finsim/blob/main/CONTRIBUTING.md).

<details>
<summary><strong>Inside FinSim</strong> · Replay the scenario and explore the architecture</summary>

To check that the replay produces the same trace, run this from the repository root with the FinSim CLI installed.

```sh
finsim scenario run docs/scenarios/lost-credit-timeout-and-recovery.yaml --verify-replay
```

- **Accounting.** The [double-entry ledger](https://github.com/mhnuk2007/finsim/blob/main/docs/architecture/ledger.md) keeps an append-only journal in PostgreSQL. Each entry must balance independently in every currency.
- **Card payments.** A [card authorization](https://github.com/mhnuk2007/finsim/pull/296) reserves funds. You can capture part of the amount, void the hold or advance the virtual clock to test expiry.
- **Repeatability.** [Snapshots and resets](https://github.com/mhnuk2007/finsim/blob/main/docs/architecture/simulation-lifecycle.md) let you start again from a known state. A [50-scenario test suite](https://github.com/mhnuk2007/finsim/pull/294) reuses idempotency keys across runs to detect state leaking between simulations.
- **Architecture.** Spring Boot and Spring Modulith organize the backend. ArchUnit checks module boundaries, jqwik tests balance invariants, and Testcontainers runs integration tests against PostgreSQL. The React cockpit displays the transfer trace.

</details>

## Jakarta EE · Testing across Java runtimes

I built the [Jakarta Data TCK Runner](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner) to run individual tests from the Jakarta Data 1.1 Technology Compatibility Kit (TCK) without rebuilding an application server. It uses Maven and Arquillian to launch tests and compares Surefire reports side by side.

**Why a fresh `EntityManager` matters.** During [a Jakarta Persistence review](https://github.com/jakartaee/persistence/pull/1249#discussion_r4984293750), I changed a value from `10` to `20` through JDBC. Reusing the same `EntityManager` on Hibernate hid the stale read. With a fresh one, I reproduced the same result on Hibernate and EclipseLink. A normal read returned `10`, while `CacheRetrieveMode.BYPASS` returned `20`.

<details>
<summary><strong>Runner verification</strong> · Open Liberty, GlassFish and WildFly</summary>

| Runtime | What I’ve verified |
| --- | --- |
| Open Liberty | All three async tests passed, including exceptional completion. I also verified stateful persistence tests with Derby. |
| Eclipse GlassFish 8 | Both CDI tests passed. Async and persistence testing is still in progress. |
| WildFly | The Maven module compiles. Runtime verification is pending. |

[Setup instructions and test matrix](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner/blob/main/TESTING.md)

</details>

## Selected upstream contributions

| Project | Selected merged work |
| --- | --- |
| Eclipse GlassFish | Added a [Jakarta NoSQL TCK runner](https://github.com/eclipse-ee4j/glassfish/pull/26323) for 19 suites using Arquillian and MongoDB Testcontainers. |
| Jakarta Data | Tested [async inserts with duplicate IDs](https://github.com/jakartaee/data/pull/1556) and [flush behavior for stateful deletes](https://github.com/jakartaee/data/pull/1640). |
| Jakarta Persistence | Expanded compatibility tests for [Java records as embeddables and primary keys](https://github.com/jakartaee/persistence/pull/1221). |
| Spring Lens | Added an [immutable summary of Spring bean definitions](https://github.com/sdlc-pro/spring-lens/pull/270) with validation and defensive copying. |

<details>
<summary><strong>More contributions</strong> · Class loading, query options, API design and proposed fixes</summary>

- **Eclipse JNoSQL.** After [fixing provider lookup](https://github.com/eclipse-jnosql/jnosql/pull/765), I [proposed a shared utility](https://github.com/eclipse-jnosql/jnosql/issues/766) and [migrated callers](https://github.com/eclipse-jnosql/jnosql/pull/784). See the [core](https://github.com/eclipse-jnosql/jnosql/releases/tag/1.1.17) and [extensions](https://github.com/eclipse-jnosql/jnosql-extensions/releases/tag/1.1.17) release notes.
- **Jakarta Data.** I added tests for `@QueryOptions` on [`@JakartaQuery`](https://github.com/jakartaee/data/pull/1561) and [four other repository annotations](https://github.com/jakartaee/data/pull/1567).
- **Jakarta Agentic AI.** I introduced [JSR 354 monetary amounts](https://github.com/jakartaee/agentic-ai/pull/59) in the bank transaction model and [packaged the API as an OSGi bundle](https://github.com/jakartaee/agentic-ai/pull/66).
- **Proposed fixes.** I submitted patches for [HTTP timestamp precision in Jakarta Servlet](https://github.com/jakartaee/servlet/pull/1124), [closed JAR files in GlassFish](https://github.com/eclipse-ee4j/glassfish/pull/26349) and [persistence-unit initialization in Open Liberty](https://github.com/OpenLiberty/open-liberty/pull/36370).

</details>

## More projects

- **[College Teachers Seniority & Retirement Portal](https://seniorityportal.mhnuk2007.tech/)** · An independent civic project for educators in Sindh (not an official Government of Sindh website). It brings seniority lists, retirement schedules and pension estimates into one searchable Next.js application. Source repository is private.
- **[Distributed Job Scheduler](https://github.com/mhnuk2007/jobscheduler)** · Spring Boot workers use PostgreSQL’s `FOR UPDATE SKIP LOCKED` to claim jobs concurrently. Failed jobs retry with exponential backoff and can be replayed after retries run out, supporting reliable execution across worker replicas.
- **[Online Exam & Result Management System](https://github.com/mhnuk2007/oerms)** · A Next.js interface and Spring Boot services for creating exams, submitting attempts and processing results, with Kafka for asynchronous events.

<details>
<summary><strong>Tools I use and topics I’m exploring</strong></summary>

| Area | Tools |
| --- | --- |
| Java services | Spring Boot, Spring Modulith, Spring Security, Jakarta EE, JPA, Hibernate |
| Testing | JUnit, Arquillian, Testcontainers, ArchUnit, jqwik |
| Data and messaging | PostgreSQL, MySQL, MongoDB, Flyway, Kafka, Redis |
| Frontend | TypeScript, React, Next.js, Angular, Tailwind CSS |
| Build and delivery | Maven, Gradle, Docker, GitHub Actions |

I’m also exploring Spring AI and vector search with pgvector. I keep my [Java algorithm solutions](https://github.com/mhnuk2007/leetcodepractice) organized by problem-solving pattern.

</details>

---

If you’re working on payment recovery or Jakarta EE compatibility, I’d love to compare notes.

[Connect on LinkedIn](https://linkedin.com/in/mhnuk2007/) · [Visit my portfolio](https://mhnuk2007.tech/) · [LeetCode](https://leetcode.com/u/mhnuk2007/)

## GitHub stats

<p align="center">
  <img width="49%" align="top" src="https://github-readme-stats.vercel.app/api?username=mhnuk2007&show_icons=true&hide_border=true&bg_color=0b1428&title_color=65e7d5&text_color=e6edf3&icon_color=20d8ce&ring_color=20d8ce&card_width=430" alt="GitHub statistics" />
  <img width="49%" align="top" src="https://streak-stats.demolab.com/?user=mhnuk2007&hide_border=true&background=0B1428&card_width=430&card_height=195&ring=20D8CE&fire=65E7D5&currStreakLabel=65E7D5&sideLabels=E6EDF3&dates=9FB3C8&currStreakNum=E6EDF3&sideNums=E6EDF3&stroke=1E3A52" alt="GitHub contribution streak" />
</p>

<p align="center">
  <img width="880" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mhnuk2007&layout=compact&hide_border=true&bg_color=0b1428&title_color=65e7d5&text_color=e6edf3&card_width=880&langs_count=8" alt="Most used languages" />
</p>
