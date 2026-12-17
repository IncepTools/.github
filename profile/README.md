<div align="center">

<img src="https://raw.githubusercontent.com/IncepTools/brand/main/logo/lockup-sponsored-2000.png#gh-light-mode-only" alt="IncepTools — by DataDack" width="460">
<img src="https://raw.githubusercontent.com/IncepTools/brand/main/logo/lockup-sponsored-dark-2000.png#gh-dark-mode-only" alt="IncepTools — by DataDack" width="460">

**Opinionated frameworks, sharp tools, and the unglamorous infrastructure underneath.**

Open source, built in the open, sponsored by **[DataDack](https://www.datadack.com)** · [github.com/DataDack](https://github.com/DataDack)

[Website](https://www.inceptools.dev/) · [Blog](https://www.inceptools.dev/blog) · [Discussions](https://github.com/IncepTools/.github/discussions) · [Brand](https://github.com/IncepTools/brand)

</div>

---

## What we build

Most teams rebuild the same scaffolding on every service: wiring, config, auth, telemetry,
migrations, a job runner, an outbox. We think that scaffolding should be a dependency, not a
copy-paste, and that it should be opinionated enough to make the boring decisions for you.

### Frameworks

| | |
|---|---|
| **[go](https://github.com/IncepTools/go)** · Apache-2.0 | An application framework for Go services. Modules, dependency injection, guards and interceptors, typed errors, a tenant-scoped data layer, scheduling, caching, locks, idempotency and a transactional outbox — plus a CLI that scaffolds it, migrates your database, and then checks you kept to the structure. Every request, job and event handler gets an OpenTelemetry span for free. |
| **[python](https://github.com/IncepTools/python)** · Apache-2.0 | The same ideas on top of FastAPI. Modules with enforced encapsulation, typed DI, guards, interceptors, one response envelope, a tenant-scoped data layer, scheduling, locks, idempotency and an outbox. |

### Tools and libraries

| | |
|---|---|
| **[packages](https://github.com/IncepTools/packages)** · MIT | A TypeScript monorepo of backend building blocks, starting with `@inceptools/db` — one adapter across MongoDB, SQL (Sequelize) and Redis. |
| **[inceptools-cli](https://github.com/IncepTools/inceptools-cli)** · GPL-3.0 | `icpt` — a zero-dependency database migration CLI for Go. Versioned migrations, scaffolding and schema checks. |
| **[homebrew-tap](https://github.com/IncepTools/homebrew-tap)** | `brew tap inceptools/tap` — install our CLIs on macOS and Linux. |
| **[sso-ui-cdn](https://github.com/IncepTools/sso-ui-cdn)** | Versioned, CDN-ready build output for the IncepTools SSO OAuth UI. |
| **[brand](https://github.com/IncepTools/brand)** · CC BY 4.0 | Logo, colour and usage guidelines. |

### Writing

**[blog-repo](https://github.com/IncepTools/blog-repo)** — practical AI and systems engineering:
RAG, enterprise LLM architectures, modern web frameworks, real-world system design.
Published at [inceptools.dev/blog](https://www.inceptools.dev/blog).

---

## Contributing

We would rather have your bug report than your silence, and your question than your
guesswork.

- **Found something broken?** Open an issue on the repo. A failing test or a minimal
  reproduction is worth more than a paragraph of description.
- **Want to change something substantial?** Open a discussion or an issue before you write
  the code. It is a short conversation that saves a long rewrite.
- **First time here?** Look for issues labelled `good first issue`. If there are none open,
  say hello in [Discussions](https://github.com/IncepTools/.github/discussions) and we will
  find you something.

Every repository carries its own `CONTRIBUTING.md` with the setup, test and style commands
for that stack. The org-wide defaults — [code of conduct](https://github.com/IncepTools/.github/blob/main/CODE_OF_CONDUCT.md),
[security policy](https://github.com/IncepTools/.github/blob/main/SECURITY.md),
[support](https://github.com/IncepTools/.github/blob/main/SUPPORT.md) — live in
[`IncepTools/.github`](https://github.com/IncepTools/.github).

### Reporting a vulnerability

Please do **not** open a public issue. Use GitHub's private vulnerability reporting on the
affected repository — see our [security policy](https://github.com/IncepTools/.github/blob/main/SECURITY.md).

---

<div align="center">

<a href="https://github.com/DataDack">
<img src="https://raw.githubusercontent.com/IncepTools/brand/main/sponsor/sponsored-by-datadack-900.png#gh-light-mode-only" alt="Sponsored by DataDack" height="56">
<img src="https://raw.githubusercontent.com/IncepTools/brand/main/sponsor/sponsored-by-datadack-dark-900.png#gh-dark-mode-only" alt="Sponsored by DataDack" height="56">
</a>

<sub>

[datadack.com](https://www.datadack.com) · [github.com/DataDack](https://github.com/DataDack) · Apache-2.0 and MIT unless a repository says otherwise

</sub>
</div>
