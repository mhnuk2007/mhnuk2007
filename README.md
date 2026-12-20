<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,20&height=180&section=header&text=Mohan%20Lal&fontSize=70&fontAlignY=35&animation=fadeIn&fontColor=FFFFFF" alt="Mohan Lal" />

<img src="https://readme-typing-svg.herokuapp.com/?font=Fira+Code&weight=600&size=24&pause=1000&color=6366F1&center=true&vCenter=true&width=900&lines=Java+Full-Stack+Developer;Spring+Boot+%C2%B7+Jakarta+EE+%C2%B7+React;Distributed+Systems+%C2%B7+Open+Source" alt="Java full-stack developer working with Spring Boot, Jakarta EE and React" />

[Portfolio](https://mhnuk2007.tech/) · [LinkedIn](https://linkedin.com/in/mhnuk2007/) · [LeetCode](https://leetcode.com/u/mhnuk2007/) · [FinSim demo](https://finsim.mhnuk2007.tech/cockpit/)

</div>

I’m Mohan Lal, a self-taught **Java full-stack developer**. I build payment simulations with **Spring Boot** and **React**, and I write compatibility tests for **Jakarta EE**. I’m especially interested in what happens when two services disagree about whether a transaction succeeded.

## [FinSim](https://github.com/mhnuk2007/finsim) · Financial network simulator

**What if a bank credits $50 but its reply never arrives?** In [this replayable scenario](https://github.com/mhnuk2007/finsim/blob/main/docs/scenarios/lost-credit-timeout-and-recovery.yaml), FinSim marks the transfer as `UNKNOWN`. Once the transfer reaches `COMPLETED`, the test checks both balances to confirm that the $50 moved only once.

I built FinSim with Spring Boot and Spring Modulith so developers can reproduce payment failures using synthetic money. Four sample banks implement the same API in Java, Python, TypeScript and Go.

- [Card authorizations](https://github.com/mhnuk2007/finsim/pull/296) let you place a hold, capture part of it or advance the virtual clock until it expires.
- [A 50-scenario integration test](https://github.com/mhnuk2007/finsim/pull/294) uses PostgreSQL and Testcontainers to check that one simulation’s state doesn’t leak into the next.

**[Try the Simulation Cockpit](https://finsim.mhnuk2007.tech/cockpit/)** · [Read the docs](https://finsim.mhnuk2007.tech/) · [Contribute a sample bank](https://github.com/mhnuk2007/finsim/blob/main/CONTRIBUTING.md)

## [Jakarta Data TCK Runner](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner)

When a Jakarta Data test fails, I want to know whether it fails on other servers too. My Maven and Arquillian runner lets me pick individual tests from the Jakarta Data 1.1 Technology Compatibility Kit (TCK) and compare Surefire reports side by side without rebuilding each server.

I’ve verified async and persistence tests on **Open Liberty** and CDI tests on **GlassFish 8**. The **WildFly** module is integrated and still needs verification.

[See the test matrix and setup guide](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner/blob/main/TESTING.md)

## Open-source contributions

| Project | Merged changes |
| --- | --- |
| Eclipse GlassFish | Built the [Jakarta NoSQL TCK runner](https://github.com/eclipse-ee4j/glassfish/pull/26323) and added a [MongoDB smoke test](https://github.com/eclipse-ee4j/glassfish/pull/26218) for Jakarta Data repositories. |
| Jakarta Data | Tested [duplicate IDs in async inserts](https://github.com/jakartaee/data/pull/1556) and [flush behavior for stateful `@Delete` methods](https://github.com/jakartaee/data/pull/1640). |
| Jakarta Persistence | Expanded coverage for [Java records as embeddables and primary keys](https://github.com/jakartaee/persistence/pull/1221). |
| Eclipse JNoSQL | Added [`CompletionStage` return types](https://github.com/eclipse-jnosql/jnosql/pull/764) and fixed [access to page totals after a transaction ends](https://github.com/eclipse-jnosql/jnosql-extensions/pull/209). |
| Spring Lens | Implemented an [immutable summary of Spring bean definitions](https://github.com/sdlc-pro/spring-lens/pull/270) with validation and unit tests. |

[Browse my public issues, pull requests and reviews](https://github.com/mhnuk2007/my-contributions)

## More of my work

- **[Distributed Job Scheduler](https://github.com/mhnuk2007/jobscheduler)** uses Spring Boot and PostgreSQL’s `SKIP LOCKED` to let multiple workers claim jobs concurrently.
- **[Seniority & Retirement Portal](https://seniorityportal.mhnuk2007.tech/)** helps college teachers in Sindh explore seniority lists, retirement dates and pension estimates. Built with Next.js, TypeScript and PostgreSQL.
- I organize my **[Java solutions to LeetCode problems](https://github.com/mhnuk2007/leetcodepractice)** by data structure and algorithm.

---

I’m open to **Java backend and full-stack roles** and **open-source collaboration**. [Connect with me on LinkedIn](https://linkedin.com/in/mhnuk2007/).
