# Raposza

Open-source development, testing and operational tooling for Canton and Splice.

Raposza builds tools for working with Canton and Splice on a workstation and in realistic network environments: reproducible, aware of versions, open to inspection, and able to run where containers are not an option. Everything runs on Java 21, on Linux and Windows.

## Development tools

### Raposza Tools

Local development and ledger tooling, as ordinary processes.

- **Sandbox** — a Canton participant with its PostgreSQL, or a complete Splice LocalNet through LabNet, with fixtures, snapshots, DAR management and authentication.
- **Workbench** — parties, packages, templates, contracts and their history, read from the participant's Daml-LF. No codegen.
- **CaQL** — Raposza's declarative ledger language: create, exercise and query ledger data.

→ [raposza/tools](https://github.com/raposza/tools)

### LabNet

The Splice LocalNet topology run natively, without Docker, in one Java process. It also runs a whole application setup from one description file — participants, validators, app servers, web fronts and their users — and takes and restores snapshots. Formerly LocalNetND. A library on Maven Central.

→ [raposza/labnet](https://github.com/raposza/labnet)

### Raposza OIDC

A small OpenID Provider for development and test systems: discovery, authorization code, refresh and client credentials grants, a user list, token minting and a web UI. A mock and insecure by design — not for production. A relying party configured against it moves to a real provider by changing settings only.

→ [raposza/OIDC](https://github.com/raposza/OIDC)

### raposza-runtime

The base library under Raposza Tools and LabNet: process supervision, the embedded PostgreSQL, free ports and the settings root. On Maven Central.

→ [raposza/runtime](https://github.com/raposza/runtime)

## Networks

### BaseNet

A private, production-like Canton Network for one Splice release, on Kubernetes: a local super validator and the members you add to it. For upgrade-test automation and onboarding rehearsal. Insecure by design so that it can be monitored and managed easily; what it builds for DevNet, TestNet and MainNet is secure.

→ [raposza/BaseNet](https://github.com/raposza/BaseNet)

### Network Operations Feed

A public, machine-readable feed of the Canton Network's operational state and releases.

→ [raposza/net](https://github.com/raposza/net)<br>
→ [raposza/net_data](https://github.com/raposza/net_data)

## Learning

### Raposza Skills

Training on Daml and Canton at skills.raposza.com, mobile first, no login: learning paths of five-minute lessons, and flashcards for Essentials, Daml 3 Foundations and Daml 3 Application Developer.

→ [raposza/skills](https://github.com/raposza/skills)

## Publishing security classes

Every Raposza release is published from one build server under the owner's control, never from a developer's workstation. Each place a release goes — a public repository, a Maven repository, a server — has a release class. The class says which checks must have passed on exactly the committed tree that is released, and how recent each pass must be. The server refuses a release whose class is not met; a requirement that is waived is recorded, with its reason, in the release record.

The checks run on the build server in a sandbox without network, except a download proxy:

- **build** — the product builds from the committed tree, in a clean directory.
- **test** — its tests pass, including analysis of the built code.
- **verify** — no secret anywhere in the workspace (gitleaks), every shell script parses, and the project's own checks of its structure and content.
- **deps** — every dependency and build plugin is listed with its hashes, checked against the advisories of OSV.dev and the checksums of Maven Central, and the owner approves exactly that set.
- **review** — every change since the last review is accounted for, claim by claim, and SECURITY.md states the version it was reviewed for.
- **probe** — the build server's own sandbox is tested as installed.
- **external check** — a check by something the build server does not control.

| Class | What it is for | Checks required | Public repository | Oldest pass accepted |
| --- | --- | --- | --- | --- |
| A | Private utilities, on the owner's machines only | build, test, verify | no | 720 h |
| B | Private servers that face a network, never published | build, test, verify, deps | no | 168 h |
| C | Public tools and source that end users run | build, test, verify, deps | yes | 72 h |
| D | Public libraries, and tools others run in restricted environments | build, test, verify, deps, review | yes | 24 h |
| E | The trust root: what enforces these checks for everything else | build, test, verify, deps, review, probe, external check | yes | 24 h |

A commit to anything a check covers makes every pass stale: the checks run again, in order, before the next release.

---

Raposza is independent open-source tooling and is not affiliated with Digital Asset or the Canton Network.
