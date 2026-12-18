[![Rahul Waskale — Java backend engineer and developer tools creator](gallery/header.svg)](https://github.com/rahulwaskale99)

I'm **Rahul Waskale** ([waskel_ji](https://github.com/rahulwaskale99)). I build Java and Spring Boot services, then build tools to see how they behave. My favorite question is *what happens when a request fails halfway through?*

[**Project directory**](https://github.com/users/rahulwaskale99/projects/2) · [Developer tools](#developer-tools) · [Java and Spring Boot](#java-and-spring-boot) · [Interactive projects](#interactive-projects)

## Developer tools

### [FlowTape](https://github.com/rahulwaskale99/flowtape) · [Open the studio ↗](https://rahulwaskale99.github.io/flowtape/)

I built FlowTape to reproduce a failed API call without waiting for the backend to fail again. Drop in a browser HAR recording, change a status or delay and export a single-file Node.js mock server. The sample checkout returns a **502** on the first payment and a **200** on retry.

[![FlowTape changes a failed payment response and exports the mock API](gallery/flowtape.gif)](https://rahulwaskale99.github.io/flowtape/)

| [RepoScope](https://github.com/rahulwaskale99/reposcope) | [Faultline](https://github.com/rahulwaskale99/faultline) |
| --- | --- |
| [![RepoScope traces a changed file to a test through its import graph](gallery/reposcope.gif)](https://rahulwaskale99.github.io/reposcope/) | [![Faultline database failover simulator](gallery/faultline.png)](https://rahulwaskale99.github.io/faultline/) |
| Trace a changed file through a 3D map to the tests that depend on it. [Review an Express pull request ↗](https://rahulwaskale99.github.io/reposcope/?demo=pr) | Take a database offline, rewind the outage and compare recovery strategies. [Run the drill ↗](https://rahulwaskale99.github.io/faultline/?view=drill) |

## Java and Spring Boot

I work with Java 17 and 21, Spring Boot, REST APIs, Kafka, PostgreSQL and AWS. These are the projects I use to explore concurrency, service behavior and testing.

| Repository | What to look for |
| --- | --- |
| [DevMind AI](https://github.com/rahulwaskale99/devmind-ai) | Follow a request through Java services, search technical documents with citations and compare changes in isolated Docker runs. Built with Spring AI and pgvector. |
| [Rate Limiter](https://github.com/rahulwaskale99/rate-limiter) | Four admission strategies, fake-clock tests and a contention test using 1,000 virtual threads. |
| [Log Analyzer](https://github.com/rahulwaskale99/log-analyzer) | A streaming Java CLI that groups similar stack traces, finds error bursts and exports JSON. |
| [Expense Tracker API](https://github.com/rahulwaskale99/expense-tracker-api) | Spring Boot validation, SQL monthly summaries, consistent error responses and MockMvc tests. |

## Interactive projects

I also build things you can explore in a browser. Click any screenshot to try it.

| [OmniSphere](https://github.com/rahulwaskale99/omnisphere) | [Pocket Universe](https://github.com/rahulwaskale99/pocket-universe) |
| --- | --- |
| [![Interactive Earth atlas](gallery/omnisphere.jpg)](https://rahulwaskale99.github.io/omnisphere/) | [![Black hole and accretion disk](gallery/universe.jpg)](https://rahulwaskale99.github.io/pocket-universe/) |
| [Explore Earth, animals and human cells ↗](https://rahulwaskale99.github.io/omnisphere/) | [Orbit a black hole and fly through a galaxy ↗](https://rahulwaskale99.github.io/pocket-universe/) |
| **[After Hours](https://github.com/rahulwaskale99/after-hours)** | **[Reunion](https://github.com/rahulwaskale99/reunion)** |
| [![After Hours city skyline](gallery/city.jpg)](https://rahulwaskale99.github.io/after-hours/) | [![Reunion childhood and adult comparison slider](gallery/reunion.jpg)](https://rahulwaskale99.github.io/reunion/) |
| [Turn a name into a city and take the night train ↗](https://rahulwaskale99.github.io/after-hours/) | [Recreate an old photo with friends ↗](https://rahulwaskale99.github.io/reunion/) |

**Have a bug or an idea?** Open an issue in the project’s repository. A small example and the behavior you expected are especially helpful.
