# Laravel Skills

Claude Skills for Laravel + Vue codebases.

A **Skill** is a folder of instructions that Claude Code loads when a task matches its description. Instead of re-explaining your architecture standards in every prompt, you install the skill once and Claude applies it consistently.

---

## Skills in this repo

| Skill | What it does |
| --- | --- |
| [`laravel-vue-refactorer`](./laravel-vue-refactorer) | Restructures existing, working Laravel + Vue code into clean layers with accurate SOLID — aggressively improving structure while keeping behavior identical. |

---

## `laravel-vue-refactorer`

Most "clean architecture" advice assumes a compiler. PHP doesn't have one, so a refactor that looks correct can break production silently — a renamed job class sitting as a plain string in a `jobs` row, a `find` quietly swapped for `findOrFail`, a moved query that lost its `orderBy`.

This skill is built around that gap.

**It refactors. It does not rewrite.** Behavior is frozen: response shapes, status codes, validation messages, dispatched events, query results, and log lines all come out identical. Structure, meanwhile, is fair game — split the god controller, extract the service, kill the duplication, rename decisively.

### What it covers

- **A target layout for `app/`** — what belongs in `Controllers`, `Requests`, `Resources`, `Services`, `Models`, `Clients`, `Jobs`, `Providers`, and `Support`, with one question each folder answers.
- **An honest position on repositories** — Eloquent *is* your data layer. The skill tells Claude to earn a repository, not to generate one per model.
- **A safety net that works without types** — baseline the PHPStan/Larastan error count, snapshot `route:list --json`, record which tests already fail, and diff endpoint responses. Re-check after every move.
- **The string-resolution trap** — static analysis can't see a class name stored as text in a route name, a `config()` key, a `morphMap` alias, or a queued job row. The skill makes grepping for those mandatory after any rename.
- **A silent-drift checklist** — model events that don't fire on `Model::insert()`, timezone shifts when a `Carbon` call crosses a boundary, `null` vs `''` through a new DTO, eager vs lazy loading, exception type changes.
- **Real definitions of SOLID**, used as a diagnostic rather than as permission to add abstraction — with a guardrail that keeps single-implementation interfaces out.
- **Vue coverage too** — god components, `axios` scattered across SFCs, missing `onUnmounted` teardown, over-broad watchers.

### Install

**Per project** — commit it alongside your code so the whole team gets it:

```bash
mkdir -p .claude/skills
git clone https://github.com/<you>/laravel-skills /tmp/laravel-skills
cp -r /tmp/laravel-skills/laravel-vue-refactorer .claude/skills/
```

**Globally** — available in every project you open:

```bash
cp -r laravel-vue-refactorer ~/.claude/skills/
```

Restart Claude Code. It triggers on its own; no command to remember.

### Using it

Just describe the work. The skill's description handles the rest:

```
This CampaignController is 600 lines. Clean it up.
```

```
Refactor app/Services/ReportBuilder.php — the business logic and the
Eloquent queries are tangled together.
```

```
Split UserDashboard.vue. It fetches, transforms, paginates, and renders.
```

Claude reports back with `smell → principle → fix` per change, the specific check that proved behavior is unchanged, and the smells it deliberately left alone with a reason.

### Scope

**In:** restructuring code that already works.

**Out:** new features, bug fixes, writing test suites, schema changes. If Claude spots a bug it notes it and moves on. Behavior fixes — a missing transaction, an `env()` call outside `config/` — land as separate, clearly labeled commits so they never hide inside a refactor diff.

---

## Adapting it

The skill is repo-agnostic on purpose, but it reads better when it knows your conventions. Fork it and edit `SKILL.md` directly — the sections worth customizing first are **§1** (swap in your actual folder names and multi-tenancy pattern) and **§11** (your real commands for static analysis, tests, and build).

---

## Contributing

Issues and PRs welcome — especially real refactors where the skill led Claude somewhere wrong. Those are worth more than feature requests.

## License

MIT
