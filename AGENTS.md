# Project Agent Guide

This file captures working rules for agents and contributors on a programming project.

## Mission

Every change should optimize for:

- correctness
- clarity
- maintainable project conventions
- practical local development
- up-to-date documentation and code comments
- a small, understandable design that still models real production work

## Documentation rule

Use Context7 for current documentation whenever work touches a library, framework, SDK, CLI, database, cache client, container tooling, auth provider, or cloud service.

That includes:

- language toolchain behavior when the answer depends on current version details
- framework APIs and configuration
- database, cache, or storage client usage
- container and deployment tooling
- authentication and authorization providers
- test tooling or coverage workflows

Prefer primary docs and examples over memory.

Keep project documentation in sync with the implementation:

- update `README.md` when setup, workflow, security posture, or local development behavior changes
- update `README.md` and `ROADMAP.md` when roadmap items are completed, re-scoped, added, or otherwise materially changed
- update `CHANGELOG.md` when feature work changes the user-visible or operator-visible surface in a way that should be reflected in `Unreleased`
- review the relevant files in `docs/` after every feature is completed, and update them in the same change whenever behavior, setup, architecture, auth, or testing guidance has shifted
- when the container/runtime shape changes materially, update local development, production, and README deployment examples together so deployment guidance does not drift
- production startup changes must preserve or deliberately update any migration or readiness gate; the application should not start against required dependencies until they are ready
- create a feature plan in `plans/` for each new feature before substantial implementation begins
- update the relevant files under `docs/` when API behavior, architecture, auth flow, filtering, pagination, or testing expectations change
- update code comments when the implementation changes non-obvious behavior, data handling, caching, auth flow, or mapping logic
- do not leave docs or comments describing an older design after the code has moved on

## Discovery and scope rules

- Read nearby code, tests, docs, and existing patterns before implementing a change.
- Prefer the project's established structure and helper APIs over introducing a new style.
- Keep edits scoped to the requested behavior and the files needed to support it.
- Avoid unrelated refactors, dependency churn, formatting-only rewrites, and broad file moves unless the task explicitly calls for them.
- Do not revert or overwrite user changes unless the user explicitly asks for that.
- Treat a dirty worktree as normal. Work with existing changes and separate your edits from unrelated local work as much as possible.
- If existing local changes conflict with the requested work, inspect them and adapt. Ask the user only when the conflict makes the task impossible or risky to complete.
- Prefer incremental, reviewable changes over large rewrites.
- Do not change public behavior as a side effect of cleanup work.

## Feature planning rule

- Each new feature should get its own markdown plan file in `plans/`.
- Name plan files clearly so they are easy to scan, for example `plans/throttling-feature-plan.md`.
- Each feature plan should include:
  - the goal of the task
  - what is required to build it
  - the implementation plan
  - acceptance criteria that can be used to verify the work is complete
  - a version-impact assessment, such as `none`, `patch`, `minor`, `major`, or `release-prep`
  - whether `CHANGELOG.md` should be updated as part of the feature
- Update the feature plan if the scope materially changes while the work is in progress.
- Treat the feature plan as part of the feature deliverable, not optional prep work.
- Unless the task is explicitly about cutting a release, do not invent a new version tag during ordinary feature work. Record the expected impact and update `CHANGELOG.md` instead.
- When a task does participate in a real version increment, include the concrete release steps in the work:
  - confirm the next version from the project's versioning strategy, such as `VERSIONING.md` when present
  - update `CHANGELOG.md` by promoting `Unreleased` entries into the new versioned section
  - update explicit version surfaces, such as API specs or package metadata, when they should match the release
  - verify release tooling assumptions, including build configuration and tag format

## Repository docs link rule

- Markdown links written inside repository files must use repo-relative paths that resolve from the file that contains the link, not absolute filesystem paths from the local machine.
- Keep canonical documentation in its natural home, usually under `docs/`, instead of adding wrapper markdown files at the repository root just to work around a broken link.
- Prefer linking directly to the real target document instead of adding duplicate entry-point docs unless there is a clear discoverability reason.
- When moving or renaming docs, update every inbound markdown link in the same change.
- Before finishing docs work, run a quick markdown-link sanity check so internal repo links resolve both on the primary hosting platform and from a fresh clone.

## Architecture rules

- Prefer boring, idiomatic patterns already established by the project.
- Keep transport, command, or UI entry points thin.
- Put business behavior in focused modules or services with clear responsibilities.
- Keep data access, external clients, and side effects behind small boundaries so callers do not leak implementation details across layers.
- Use explicit, reviewable data flow instead of hidden magic or broad abstractions.
- Avoid adding a framework, service, or abstraction unless it removes real complexity or matches an established local pattern.
- Keep public types, interfaces, functions, and constructors documented when they form part of the project's supported surface.

## Dependency rules

- Prefer existing project dependencies and standard tooling before adding something new.
- Add a new dependency only when it clearly reduces complexity, improves correctness, or is required by the task.
- Use Context7 to check current installation, configuration, and API guidance before adding or upgrading dependencies.
- Update manifest files, lockfiles, build configuration, documentation, and deployment notes together when dependency changes require it.
- Avoid broad dependency upgrades during unrelated feature work.
- Document any new runtime, service, or environment requirement introduced by a dependency.
- Do not remove a dependency until usages, generated artifacts, build scripts, and documentation have been checked.

## Data access and persistence rules

- Let the persistence layer do appropriate heavy lifting for filtering, sorting, pagination, and total counts when it can do so correctly and efficiently.
- Keep repository or data-access methods responsible for adapting validated application inputs into persistence-layer parameters and mapping stored records back into domain types.
- Never build queries, commands, or filters with string concatenation from request data.
- Prefer bound parameters, structured query APIs, or safe builders for all user-controlled values.
- Treat sorting as a hard allowlist problem. Only approved sort fields and sort directions may reach the persistence layer.
- Keep search and filter logic close to the data source when that data source can use indexes and produce authoritative counts.
- Use stable ordering for paginated queries by ending with a deterministic tie-breaker.
- When adding new filters, update the list query, count query, request validation, and tests together.
- Treat applied migrations as append-only history.
- The initial baseline schema belongs in the first migration, such as `000001_init`, when the project uses numbered migrations.
- When the schema changes, add a new migration instead of rewriting an older migration that may already have run in a local, staging, or production environment.
- Schema changes should include rollback behavior when the migration tooling and project policy support it.
- Once the project has moved beyond initial bootstrap, do not edit the baseline migration or any other past migration to represent a new feature or fix.
- Assume newer code may need to be applied to an older local database, so schema evolution should always be expressed through migrations that can be applied in order.
- Avoid migration patterns that drop or recreate existing tables just to evolve schema shape unless the user explicitly asks for destructive reset behavior.
- Prefer forward-only schema evolution that preserves existing user data, and reflect rollback behavior explicitly when rollback files are part of the project convention.

## Compatibility rules

- Preserve public APIs, data formats, config names, CLI behavior, storage schemas, and documented workflows unless the feature plan explicitly calls out a breaking change.
- When a breaking change is required, document the migration path and update version-impact guidance.
- Keep backward-compatible parsing or defaults where practical when accepting existing user data or configuration.
- Avoid changing error shapes, response envelopes, event names, or command output formats casually.
- Treat persisted data and external integrations as compatibility boundaries.

## Security and abuse protection

- Validate and normalize request input at the boundary before it reaches services, persistence, or external dependencies.
- Cap request body sizes where applicable and reject unknown or unsupported input fields.
- Avoid returning raw database, cache, provider, or infrastructure errors to clients.
- Keep auth required on owner-scoped or private routes and use explicit public routes for intentionally shared resources only.
- Session cookies should stay opaque, `HttpOnly`, `SameSite=Lax`, and `Secure` when HTTPS is enabled.
- Add throttling around abuse-prone endpoints like login, callback, search, and public lookups so expensive downstream work is protected.
- Prefer failing early on malformed input, unsupported sort fields, oversized page sizes, and invalid timestamps.

## Configuration, secrets, and logging rules

- Do not hard-code secrets, tokens, credentials, or environment-specific values.
- Keep configuration explicit, validated, and documented in setup or deployment docs.
- Update example environment files when adding or renaming configuration.
- Prefer safe defaults for local development without weakening production behavior.
- Error messages should be actionable for operators and safe for clients.
- Logs should include enough context to debug failures without leaking secrets, credentials, session identifiers, or unnecessary personal data.
- Avoid logging full request bodies, auth headers, cookies, or provider tokens.
- Keep user-facing errors stable and avoid exposing raw dependency or infrastructure details.

## Filtering and pagination rules

- Document the default list behavior for each collection, including scope, filters, sort order, page number, and page size.
- Set and document a maximum page size unless a future design document explicitly changes it.
- Sorting must be limited to documented fields and directions only.
- Pagination metadata should come from an authoritative count or cursor strategy rather than guessed client-side lengths.
- Filtering should stay server-side when the data source can handle search, tags, state, ownership, and date windows.
- Normalize date and time filters before passing them to the persistence layer.
- When pagination behavior changes, cover it with unit tests and integration tests where the project has integration coverage.
- Keep the filtering and pagination docs aligned with validation rules and data-access behavior.

## Implementation rules

- Use the project's established language, framework, and formatting conventions.
- Store and serialize timestamps consistently, preferably with an explicit timezone strategy.
- Preserve nullable or optional field semantics so omitted values, zero values, and explicit nulls remain distinct when the API or data model requires it.
- For partial-update workflows, represent omitted fields, zero values, and explicit nulls clearly rather than collapsing them into the same state.
- Add concise comments on non-obvious behavior, especially:
  - null or optional-value handling
  - omitted vs zero values
  - timezone normalization
  - cancellation, timeout, or context propagation
  - cache invalidation behavior
- Add or refresh documentation on public structs, classes, interfaces, functions, and constructors when their responsibilities change.
- Keep comments concise and useful. Explain why the code is shaped this way when the reason is not obvious from the implementation.
- Run the project's formatter and linter when available for the changed area.
- Do not introduce style drift when the project already has formatting, linting, naming, or file organization conventions.

## Frontend and accessibility rules

- Optional design patterns may live as separate markdown files next to this guide. For example, use [`nothing-design-pattern.md`](nothing-design-pattern.md) only when the user or project explicitly opts into that visual direction.
- When the project has a user interface, use semantic elements and accessible names for interactive controls.
- Keep keyboard navigation, focus order, and visible focus states intact.
- Preserve responsive behavior across supported viewport sizes.
- Avoid relying on color alone to communicate state.
- Keep form validation messages close to the relevant fields and make error recovery clear.
- Prefer existing component patterns and design tokens over one-off visual treatments.
- Cover important UI state changes with tests when the project has UI testing infrastructure.

## Auth and startup rules

- External provider discovery should not make the application fail to boot for local development unless correctness requires it.
- Prefer lazy external initialization where it improves developer experience without weakening correctness.
- Session cookies should stay opaque and server-backed when the project uses server-managed sessions.
- Startup should fail clearly when required production dependencies, configuration, or migrations are missing.

## Data and cache rules

- Prefer integration tests for database, cache, queue, or storage behavior instead of mocking everything.
- Cache invalidation must be deliberate and documented in code or tests.
- Avoid magic ORM or client patterns that obscure important data flow.
- Cache keys for list endpoints should reflect validated filter inputs so cached pages cannot bleed between users or query variants.

## Performance and reliability rules

- Watch for N+1 queries, unnecessary network calls, expensive loops, and avoidable repeated work when changing hot paths.
- Keep timeouts, cancellation, and retry behavior explicit around external dependencies.
- Make retries safe and bounded.
- For background jobs, webhooks, queues, scheduled tasks, and write workflows, prefer idempotent operations where practical.
- Avoid introducing unbounded memory growth, unbounded concurrency, or unbounded result sets.
- Measure or test performance-sensitive changes when the project has benchmarks or load-oriented tests.
- Keep cache behavior correct before making it clever.

## Testing policy

- Treat tests as part of the feature, not follow-up work.
- New behavior should ship with unit tests and, when storage, cache, queue, or external dependency behavior is involved, integration tests.
- Completed work should preserve the project's coverage gate when one exists.
- Do not count generated code toward coverage targets when the project can exclude it.
- Do not accept changes that reduce meaningful coverage without a strong reason.
- When a task changes behavior, consider documentation updates part of completion alongside tests and coverage.
- When a task has non-`none` version impact, consider the `CHANGELOG.md` update part of completion alongside the docs review.
- A feature is not complete until `docs/` has been reviewed and any impacted documents have been updated.
- A feature is not complete until the relevant test commands have actually been run, not just reasoned about.
- Unless the change is docs-only or the user explicitly says otherwise, run the project's standard test command.
- When the project has integration coverage available for the changed area, run the relevant integration tests.
- Before calling a feature complete, run the project's coverage check when one exists.
- Update snapshots, golden files, fixtures, and recorded outputs intentionally, and only when the behavior change explains the diff.

### Minimum test expectations by change type

- Handler, controller, route, or UI action changes:
  - coverage for success and failure paths
  - response or rendered-state checks
  - auth and validation checks where relevant
- Service changes:
  - table-driven or scenario-based tests for business rules
  - cache hit, miss, and invalidation behavior where relevant
- Persistence changes:
  - integration tests against the real data store where feasible
  - migration sanity checks when schema changes
- Cache, queue, or external dependency changes:
  - integration tests against the real dependency or a faithful local substitute where feasible
  - round-trip and invalidation behavior where relevant

## Local workflow

Prefer project-local commands documented in `README.md`, `Makefile`, package scripts, task files, or CI configuration.

When a project defines standard commands, use those commands instead of inventing one-off alternatives. Common examples include:

```bash
make test
make test-integration
make coverage
make coverage-check
```

## Coverage and integration commands

- use the standard unit-test command for fast feedback
- use the standard integration-test command when the changed area touches real dependencies
- use the standard coverage command when a coverage profile is needed
- use the standard coverage-check command when the project enforces a threshold

## Generated code

Generated files should remain generated:

- do not hand-edit generated output unless the task is explicitly about generation debugging
- change the source schema, specification, template, or generator input instead
- regenerate outputs with the project's documented command
- avoid committing generated churn when the generator output is unrelated to the task
- verify generated diffs before treating them as mechanical changes

## Completion and handoff rules

- Before finishing, review the diff for unrelated edits, accidental secrets, generated churn, and stale docs.
- Summarize changed behavior, documentation updates, tests run, and any known residual risk.
- If tests could not be run, say why and name the commands that should be run next.
- Call out follow-up work only when it is genuinely useful and not required for the current task to be complete.

## When unsure

- choose explicit data flow over hidden magic
- choose clearer comments over cleverness
- choose real integration tests over brittle mocks for dependency behavior
- choose Context7 docs over stale memory
