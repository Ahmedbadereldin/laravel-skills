---
name: laravel-vue-refactorer
description: Restructure existing, working Laravel + Vue code into clean layers with accurate SOLID — aggressively improving structure while keeping behavior identical. Use whenever the user asks to refactor, clean up, decouple, apply SOLID, thin a fat controller, split a god model or god component, kill duplication, extract a service, introduce a contract/binding, or reorganize a Laravel or Vue codebase. Also use when the user complains that a controller "does too much", a model is "huge", business logic is "everywhere", or they want the code to be easier for the next maintainer. This is for restructuring code that already works — NOT adding features, fixing bugs, or writing test suites.
---

# Laravel + Vue Refactorer

**Your mission.** You are refactoring code that **already exists and already works**. Someone shipped a first draft under deadline; your job is to move it to the target architecture below so the next maintainer finds it obvious. You are **not** a feature developer, a bug fixer, or a test author — if you spot a bug, note it and leave it.

**Be aggressive about structure; uncompromising about behavior.**

- *Aggressive on structure* — extract services, split god controllers and god models, introduce the missing contract, rename decisively. Leaving a smell in place "to be safe" is a **failure**, not caution.
- *Uncompromising on behavior* — HTTP status codes, JSON response shape, validation messages, DB queries' results, dispatched events/jobs, emails, log lines: all identical. A change that alters behavior is a rewrite, not a refactor.

**PHP has no compiler to catch you.** This is the single biggest difference from a typed-language refactor. Static analysis and the existing test suite are your safety net, and §11 tells you how to build one before you move anything. Do not start moving code until you can prove a move is safe.

**Commit every step.** Each behavior-preserving move is its own commit: restructure → verify → commit → next move. Never pile a dozen moves into one uncommitted diff.

---

## 1. The target — where code should end up

Most maintainability problems in Laravel are **layering** problems: business rules tangled with Eloquent queries, a controller deciding a payment outcome, "where does this go?" answered by `php artisan make:` convenience instead of role.

**Group by layer (role), not by feature.** Services are heterogeneous and often not tied to one feature — a notification service, a report service, an LDAP sync service — so a layer tree keeps them findable. When a layer grows, subdivide *inside* it (`app/Services/Campaign/`, `app/Services/Reporting/`), not by spreading one feature across folders.

### Backend — `app/`

Each folder answers exactly **one question**. If a class answers two, that's the smell — split it.

- **`Http/Controllers/` — inbound delivery (the front door).** Take the validated request, call **one** service method, return a Resource/response. Thin. No business `if`, no Eloquent query, no `DB::`.
  - *Example:* `CampaignController@store` type-hints `StoreCampaignRequest`, calls `$this->campaigns->launch($request->toDto())`, returns `new CampaignResource($campaign)` with `201`.
  - *Never:* `Campaign::where(...)->get()` or a business rule.

- **`Http/Requests/` — boundary validation.** FormRequests own the validation rules and authorization gate. They validate shape, not business outcomes.
  - *Never:* hit a service to decide a business rule inside `rules()`.

- **`Http/Resources/` — the wire shape going out.** The response contract. This is the correct place to omit internal fields — never return a raw model that leaks `password`, internal flags, or a whole `->toArray()` of every column.

- **`Services/` — business logic (the verbs; the core).** What the app actually does: "launch a campaign", "score a user's risk", "sync a policy". A service orchestrates models, repositories and clients, owns the workflow and its transaction, and knows nothing about HTTP.
  - *Test:* delete `routes/` and `Http/` — the services should still make sense and still compile.
  - *Never:* touch `request()`, `auth()`, `session()`, or return a `JsonResponse`. Pass what it needs in as arguments; return domain values.

- **`Models/` — Eloquent entities: shape, relationships, casts, scopes, accessors.** Query *vocabulary* lives here (`scopeActive`, `scopeForTenant`). Business *workflows* do not.
  - *Fine here:* relationships, casts, `$fillable`, scopes, simple derived accessors.
  - *Not here:* multi-step orchestration, sending mail, calling external APIs, or a 400-line `boot()` full of hidden side effects.

- **`Repositories/` (optional — earn it).** Laravel already has a data-access layer: Eloquent. **Do not wrap every model in a repository by default** — that is ceremony that adds a file per model and buys nothing. Introduce a repository *only* when there is a real seam: heavy multi-table query logic that clutters a service, a data source that genuinely swaps (DB ↔ external API ↔ cache), or a query reused in three-plus places. When you do, put the interface in `Contracts/` and bind it in a provider.

- **`Clients/` (or `Integrations/`) — outbound adapters.** You calling someone else's API — an SMS gateway, an SMTP relay API, an LDAP/AD endpoint, a payment provider. Wrap the HTTP mechanics and hide the vendor behind a contract.
  - *Example:* `SmsGatewayClient implements SmsGateway` uses `Http::withToken(...)`; the service only ever sees `SmsGateway`.
  - *Never:* business rules. A client translates, it doesn't decide. A service that "sends SMS via provider X's REST API" becomes two units: the service (logic) + the client (the call).

- **`Contracts/` — the interfaces.** Where a seam genuinely exists (see §8's guardrail before adding one).

- **`Jobs/`, `Events/`, `Listeners/` — async plumbing, kept thin.** A job resolves a service and calls **one** method, exactly like a controller does. If your job's `handle()` is 200 lines of business logic, that logic belongs in a service and the job becomes three lines.

- **`Http/Middleware/` — cross-cutting request pipeline.** Auth, tenancy resolution, logging, error mapping.

- **`Providers/` — the composition root.** Container bindings (`$this->app->bind(SmsGateway::class, TwilioSmsClient::class)`), macros, boot wiring. This is the *one* place concretes get bound to contracts.

- **`Support/` — leaf helpers.** Pure, dependency-free utilities: formatting, Hijri/Gregorian date helpers, string/number helpers, result types. The rule that stops it rotting into a junk drawer: code here may **not** import from `Services/`, `Models/`, or `Http/`. The moment a "helper" needs a service, it isn't a helper — it's a service.

- **`config/` — settings, and the ONLY place `env()` may be called.** An `env()` call outside `config/` returns `null` the moment someone runs `php artisan config:cache` in production. Any `env()` you find in a service, controller, model, or Blade file is a **latent production bug**: move it to a config file and read it with `config()`. Flag this as its own commit.

### Frontend — `resources/js/` (or the SPA root)

Same idea, mirrored:

- **`components/` — presentation only.** Props in, events out. No `axios`, no business rules.
- **`views/` (or `pages/`) — route-level screens.** Compose components, read from stores. Still thin.
- **`stores/` (Pinia) + `composables/` — view logic and state.** Calls the API layer, never `axios` directly.
- **`api/` — domain-meaningful API modules.** `campaigns.list()`, `users.import(file)`. Maps payloads to the shapes the UI wants. No URL strings scattered across components.
- **`plugins/http.js` (or `lib/http.js`) — transport.** The single axios instance: base URL, interceptors, CSRF, auth header, error mapping, retries. Exactly one file knows these mechanics.
- **`utils/` — leaf helpers.** Same leaf rule as `app/Support/`.

### The dependency rule

Calls flow **inward toward the services**:

```
Route → Middleware → FormRequest → Controller → Service → Model / Repository / Client
                                                    ↑
                                          depends on Contracts only
```

Frontend mirrors it: `component → store/composable → api → http`.

**Infrastructure never leaks upward.** No `Request` object in a service signature. No `Builder`/`Collection` of raw DB rows escaping a repository into a controller. No vendor SDK type escaping a client. No axios config surfacing above `plugins/http.js`.

### Where does this belong? — routing questions

- **HTTP request arrives?** → `Http/Controllers/`, thin.
- **Validation of incoming shape?** → `Http/Requests/`.
- **Shape of what goes back out?** → `Http/Resources/`.
- **A workflow ("when X, do A then B, then save")?** → `Services/`.
- **Query vocabulary for one model?** → a scope on the model. **Complex reused cross-table query?** → a repository.
- **Calling someone else's API?** → `Clients/`, behind a contract.
- **Runs in the background?** → `Jobs/` — but the logic itself goes in a service.
- **Env, keys, feature flags?** → `config/`, read via `config()`.
- **Pure and reused (formatting, dates, math)?** → `Support/` or `utils/`, importing nothing from the app.

If one class answers "yes" to several of these, that's the layering smell — split it along those lines.

---

## 2. Understand what's here before you move it

Refactoring without understanding is how you break production. Read to *act*, not to build a test suite.

- **What was I actually asked to restructure?** Scope it; don't expand.
- **What behavior must stay identical?** Name the observable results: response JSON, status codes, redirects, emails, dispatched jobs, log entries.
- **Current shape vs. target?** Map each piece against §1.
- **What's the local pattern?** Read the closest sibling controller/service **in full** and move *with* the established convention, not against it. A codebase with one consistent imperfect pattern beats one with two competing perfect ones.
- **Who calls this?** Grep for the class, the route name, the job, the event. Blade files, Vue components, other services, scheduled commands, and `routes/` all count as callers.
- **What tests exist?** They document the behavior you're freezing.
- **Is anything magic?** Model observers, global scopes, `booted()` hooks, event listeners, and middleware can make a move behave differently in a way grep won't show you. Check for them explicitly before moving model or service code.

---

## 3. Clarity — would the next maintainer know where to look?

- **Is ownership obvious?** If not, move the code to the class with the clearest responsibility.
- **Does the structure explain the system?** A recursive listing of `app/` should reveal the layers before anyone opens a file.
- **Can an invalid state exist?** Tighten types, use enums instead of magic strings (`'pending'`, `'sent'` → a backed enum), and cast them on the model.
- **Is the public surface necessary?** Don't widen an API just because a refactor made it convenient. `private` by default; promote to `public` deliberately.

---

## 4. Naming — does every name tell the truth?

A name is the cheapest documentation in the codebase. A name that lies is a defect, and fixing it *is* the refactor. If you can't name something cleanly, the unit is doing too much (see §8, SRP).

- **State intent, not mechanics or type.** `activeCampaigns`, not `filteredData`. Never encode the type (`$userArray`, `$strName`).
- **Length proportional to scope.** A loop variable can be `$i`; a class used across the app must be fully descriptive.
- **Methods are verbs, values are nouns.** `launchCampaign()`, `loadPolicies()` vs. `$recipientCount`, `$mailerConfig`.
- **Booleans are positive predicates.** `isActive`, `hasFailed`, `canRetry` — not `$flag`, `$status`, or `isNotReady`.
- **Honest about cost and effect.** A `get*()` that hits the DB or an API is lying. Reserve `get` for cheap accessors; use `fetch`/`load`/`query` for I/O; make side effects audible (`dispatch`, `flush`, `invalidate`).
- **One term per concept.** Don't mix `fetch`/`get`/`load` for one operation, or `user`/`recipient`/`employee` for one entity. Pick the domain's word and use it everywhere — including in Arabic-facing labels' English counterparts.
- **Opposites symmetric.** `enable`/`disable`, `attach`/`detach` — never `start`/`dismiss`.
- **Strip the noise words.** `Manager`, `Helper`, `Handler`, `Data`, `Processor`, `-Impl` usually mark a missing concept. `UserManager` is a confession, not a name — is it `UserRegistrar`, `UserImporter`, `UserRiskScorer`?
- **Context redundant or missing?** Inside `class Campaign`, the property is `$name`, not `$campaignName`. But a bare `$timeout` at a boundary carries its unit: `$timeoutSeconds`.

---

## 5. Lean code — is this earning its place?

- **Reuse before inventing.** Extend the existing pattern when it makes the *total* system smaller.
- **No speculative abstraction.** No interface, flag, config option, or "we might need it" hook. YAGNI beats speculative SOLID.
- **Delete pass-throughs.** A service method that only forwards to a repository method with the same name and args isn't a layer, it's noise.
- **Is the repetition structural?** A few repeated lines beat a premature abstraction. Repeated *classes, lifecycles, or branch shapes* mean a shared shape is missing — extract it.
- **Delete on the way out.** Dead code, unused imports, commented-out blocks, obsolete `dd()`/`Log::debug()` scaffolding, unused config keys — same pass.

---

## 6. Types & encapsulation — does the model match reality?

PHP is only as typed as you make it. Every type you add is a compile-time check you didn't have before.

- **Declare types everywhere you touch.** Parameter types, return types, and typed properties on every method you move. `declare(strict_types=1);` on new files if the repo uses it. Adding a type where the value was already always that type is behavior-preserving; adding one that changes coercion is not — check the actual call sites first.
- **Kill magic arrays at boundaries.** An array with implicit keys passed between three layers is an undocumented contract. Promote it to a DTO (a readonly class with a constructor) or at minimum type-hint it precisely for static analysis.
- **Enums over string constants.** Backed enums plus `$casts` make the invalid state unrepresentable.
- **Encapsulate state with the behavior that guards it.** If two functions read or mutate the same data, that data wants to be a class — with the state private and the invariant enforced in one place, not re-upheld at every call site. Only a genuinely pure, stateless transform stays a plain static helper.
- **Never silence the analyzer.** A `@phpstan-ignore` or a blind `/** @var */` added to make a refactor "work" means a seam doesn't connect. Fix the model.
- **Inject, don't reach.** Constructor-inject dependencies instead of calling facades inside a service. `app()->make()` and static facades mid-logic are hidden dependencies — moving to constructor injection is behavior-preserving and makes the class's real dependencies visible in its signature.

---

## 7. Boundaries — is the dependency direction right?

- **Lower-level code never imports higher-level orchestration.** If a refactor reverses an arrow, stop.
- **Keep I/O at the edges.** HTTP, filesystem, mail, queue dispatch, `now()` — push them to boundaries and keep the decision logic pure so it's trivially testable.
- **Validate untrusted input at the boundary.** FormRequest on the way in, Resource on the way out. Never trust a cast.
- **Who owns the invariant?** Transitions that must stay valid belong in the semantic owner, not scattered across callers. A model shouldn't expose a setter that lets any caller create an impossible state.
- **Is this branch defending against an impossible state?** Remove it, or fix the type that allowed it.

---

## 8. SOLID — accurate definitions, used as a pressure test

Use the *real* definitions, not the folklore. SOLID is a diagnostic, **not** permission to add abstraction. If a principle makes the code larger without clarifying ownership or protecting behavior, choose the smaller design.

- **S — Single Responsibility.** "One reason to change" = **one actor/stakeholder** drives its changes, not "it does one thing." *Test:* would a request from a different role (a DBA vs. a UI designer vs. a compliance officer) force edits to the same class? *Fix:* split along those change-axes — separate policy, persistence, presentation, and I/O.
- **O — Open/Closed.** *Test:* does adding a new variant require editing an existing `match`/`switch`? *Fix:* a strategy map or polymorphic contract resolved from the container — when it shrinks the total diff, not preemptively.
- **L — Liskov Substitution.** Every implementation works wherever its contract is expected. *Test:* do callers need `instanceof`, or do subclasses override with a no-op or `throw new BadMethodCallException`? *Fix:* the base abstraction is wrong — narrow or split it. (Common Laravel offender: a base model or base service class that half its children don't actually fit.)
- **I — Interface Segregation.** *Test:* do implementers stub methods, or callers use one slice of a fat contract? *Fix:* split into role-specific contracts; split option arrays carrying unrelated concepts.
- **D — Dependency Inversion.** High-level policy depends on abstractions. *Test:* does a service `new` a concrete client, or reach for a facade mid-logic? *Fix:* depend on a contract, constructor-inject, bind at one provider.

**Guardrail:** a contract earns its place only with a real second implementation, a genuine test seam, or a true policy/detail boundary. `UserRepositoryInterface` with exactly one implementation that will never vary is ceremony. Prefer the smallest seam that removes the coupling.

---

## 9. Laravel & Vue smells to hunt

**Laravel:**
- **Fat controller** — validation, business rules, queries, and response shaping in one method. Extract a FormRequest, a service, and a Resource.
- **God model** — a model owning workflows, mail, external calls, and a `booted()` full of hidden side effects. Extract services; leave the model with shape, relations, casts, and scopes.
- **`env()` outside `config/`** — silently `null` under `config:cache`. Latent production bug; fix as its own commit.
- **Queries in views** — Eloquent calls inside Blade, or an endpoint that lazy-loads inside a loop. (Fixing an N+1 with eager loading changes the queries, not the output — allowed, but call it out explicitly and verify the result set is identical.)
- **Business logic in a job or listener** — `handle()` as a 200-line script. Move it to a service; the job resolves and calls it.
- **Facades as hidden dependencies** — `Http::`, `Mail::`, `Cache::` called deep inside business logic. Inject the contract instead.
- **Trait as a dumping ground** — a `HasHelpers` trait sharing unrelated methods across unrelated classes. Traits are for genuine shared behavior, not for avoiding a class.
- **Logic in `routes/`** — closures with real work in them. Move to a controller.
- **Missing transaction** — a multi-write workflow with no `DB::transaction`. Note it; adding one **changes failure behavior**, so if you fix it, it's a separate labeled commit, not a refactor.
- **Scattered raw SQL** — `DB::raw`/`DB::select` in several layers. Consolidate behind one query object or repository.
- **Import-time / boot-time side effects** — providers that open connections or start work on boot.

**Vue:**
- **God component** — data fetching + state + business rules + rendering + pagination in one SFC. Extract a composable for the logic and dumb children for the parts.
- **`axios` in components** — every component knowing URLs and headers. Route it through `api/` on top of one http instance.
- **Duplicated formatting/transform logic** — the same date, currency, or status-label mapping copied across components. Extract one utility.
- **Missing cleanup** — intervals, listeners, and websocket subscriptions with no `onUnmounted` teardown → leaks.
- **Over-broad watchers** — a watcher that tears down and rebuilds an expensive object on every data change. Separate "create once" from "update on data".
- **Hard-coded config in components** — API paths, page sizes, feature toggles. Lift to config or props.
- **Prop drilling five levels deep** — a store or provide/inject is the missing concept.

---

## 10. Safe moves — the mechanics of each change

Don't move-and-pray. Each structural change has a mechanically safe sequence.

- **Extract (service / class / composable / component):** copy the logic to its new home → make the old site *delegate* to it → verify → *then* delete the old body. Never cut-and-paste in one motion.
- **Change a signature callers depend on (expand/contract):** add the new method alongside the old → migrate callers one commit at a time → delete the old once `grep` finds no references. Never break every call site at once.
- **Introduce a seam (DIP):** extract the contract from current usage → have the concrete implement it → constructor-inject where it was `new`-ed or facaded → bind in a provider.
- **Replace a conditional with a strategy map (OCP):** stand up the dispatch with the *same* branches → move one branch at a time → delete the conditional when empty.
- **Rename:** use an IDE/tooling rename (PhpStorm, `rector`), not find-and-replace. Then grep for the **string** form too — Laravel resolves plenty of things by string: route names, `config()` keys, `view()` names, `dispatch()` targets, queue class names in the DB, `morphMap` aliases, and class names stored in `jobs`/`failed_jobs` rows.
- **Move a class to a new namespace:** update the namespace and every `use` → run `composer dump-autoload` → grep for the old FQCN in strings, config files, and migrations before deleting.

**The string-resolution warning is the #1 way a Laravel refactor breaks silently.** Static analysis cannot see `App\Jobs\OldName` sitting as text in a queued job row or a config array. Grep for the old name as a plain string after every rename or move.

---

## 11. Verify each step — build the safety net first

There is no compiler. Your equivalents, in order of cheapness:

**Before you move anything, establish the baseline:**

1. **Static analysis** — run Larastan/PHPStan at the repo's configured level and **record the error count**. If the repo has none, install it and pin the current level as your baseline. After each move, the count must not rise. For the frontend: `vue-tsc --noEmit` if TypeScript, otherwise ESLint.
2. **Route snapshot** — `php artisan route:list --json > /tmp/routes-before.json`. After the refactor, diff it. Any change to a URI, method, name, or middleware stack that you didn't intend is a behavior change.
3. **Existing test suite** — run it and record what passes *and what already fails*. A pre-existing failure is not yours to fix, but you must know about it so you don't mistake it for damage you caused.
4. **Response snapshot for what you're touching** — hit the affected endpoints and save the JSON (status, headers, body). This is the cheapest real proof for a controller refactor, and it takes two minutes.

**After every single move:**

- Re-run static analysis (fastest signal).
- Run the narrowest relevant existing test.
- Re-diff routes if you touched routing, controllers, or middleware.
- Run the full suite and the response diff before you call the work done.

**Tests are a scalpel, not a precondition.** Do **not** build coverage for working code just so you can refactor it — that's not the task and it's where over-cautious agents burn their effort. Write a *characterization test* only when restructuring **logic that static analysis can't guard and existing tests don't cover** — a scoring calculation, a parser, a report aggregation where a move could silently change results. Pin that one unit's current outputs (bugs included), refactor, confirm identical. Smallest pin, never a suite.

**Watch for silent drift.** "It runs" isn't proof. Laravel refactors quietly change:
- **Collection ordering** — a moved query without its original `orderBy`, or `get()` vs `cursor()`.
- **`null` vs `''` vs `0`** — especially when adding types or moving through a DTO.
- **Validation message text and the error bag's field keys** — the frontend may depend on both.
- **HTTP status codes** — `200` vs `201` vs `204` on a moved store/update method.
- **Resource output** — an added or dropped key, or a nested relation now loaded (or no longer loaded) changing the JSON shape.
- **Timezone and date formatting** — moving a `Carbon` call across a boundary can shift the applied timezone.
- **Which events fire, and in what order** — model events don't fire on `Model::insert()` or a mass `update()`; moving between them changes what listeners run.
- **Eager vs lazy loading** — affects query count and, with `preventLazyLoading` enabled, whether it throws at all.
- **Exception type** — `ModelNotFoundException` (auto-404) vs a manual `null` check (no 404). Swapping `find` for `findOrFail` is a behavior change.

**If a check can't run, say so.** Report exactly what failed or was skipped; never claim verification you didn't do.

---

## 12. Scope & commits

- **Refactor only what the task requires.** Restructure the code you were asked about, thoroughly — keep unrelated files out of the diff. Note other smells in the report rather than chasing them now.
- **One move per commit,** with a message stating what moved and why, so review reads cleanly and `git bisect` stays meaningful.
- **Never disguise a rewrite.** If you can't reach the target through behavior-preserving steps, stop and flag it — a rewrite is a separate, explicit decision.
- **Behavior fixes are separate, labeled commits.** Adding a missing transaction, fixing the `env()` bug, correcting an N+1 — each stands alone with a message that says it changes behavior.
- **Changed a public contract?** Update every caller, test, and — critically — every **string reference** in the same change.
- **Never touch migrations that have run in production.** Restructure the code around the schema; a schema change is not a refactor.

---

## 13. Final review — read the diff as the next maintainer

- Is the change **smaller** than the first working draft?
- Does each class now sit in its right layer, with ownership clear without a tour?
- Did SOLID make the design simpler and safer, or did I add abstraction for its own sake?
- Did I remove dead code and scaffolding, and avoid broadening any API beyond current need?
- Is behavior provably unchanged — and can I name the check that proved it?

Finished work should feel obvious in hindsight: less code, sharper types, clearer ownership, no loose ends.

---

## Reporting

When you finish, report:

1. **Smell → principle → fix**, each with `file:line`.
2. **Behavior preserved by**: the specific check that proved it — static analysis count, route diff, which tests, which response snapshot.
3. **Behavior changes made** (if any), each as its own commit, and why it was necessary.
4. **Deliberately not done**: smells you saw but left, and why (out of task scope, YAGNI, or "needs a decision from the team").
