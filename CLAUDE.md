# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

An AWS Lambda webhook receiver for Backlog (Nulab's project management tool). It listens for issue-update
webhooks and automatically applies bookkeeping updates to the issue: monthly milestones spanning its
start/due dates, actual-hours tracking based on a "Started at" custom field, and started-at timestamps
when work begins. The infrastructure (a single Lambda behind a Function URL) is defined with AWS CDK in Java.

The repo contains two standalone Maven projects:

- **Root (`/`)** — the CDK app (`com.myorg`) that defines and deploys the `BacklogTimeRecorderStack`.
- **`lambda/`** — the actual Lambda handler code (`com.lambda`), built into a shaded jar that the CDK
  stack references directly by path (`lambda/target/backlog-time-recorder-0.1.jar`). The Lambda module
  must be built *before* `cdk deploy`/`cdk synth`, since the CDK app loads that jar as a file asset.

## Common commands

Build/test the CDK app (root):
```bash
mvn package
```

Build/test the Lambda module (must happen first, produces the shaded jar CDK deploys):
```bash
cd lambda && mvn package
```

Run a single test class (from within the relevant module directory):
```bash
mvn test -Dtest=MilestoneUpdateStrategyTest
```

Run a single test method:
```bash
mvn test -Dtest=MilestoneUpdateStrategyTest#someTestMethod
```

CDK commands (run from repo root; `cdk.json` invokes `mvn -e -q compile exec:java` as the app entrypoint):
```bash
cdk synth
cdk diff
cdk deploy --require-approval never
```

Deployment is automated via [.github/workflows/deploy.yml](.github/workflows/deploy.yml) on every push to
`master`: it builds the `lambda/` module with `BACKLOG_API_KEY` injected, then runs `cdk deploy`. There is
no separate staging environment — pushing to `master` deploys to production.

See [docs/guides/deployment.md](docs/guides/deployment.md) for manual-deploy steps, rollback, and
troubleshooting; [docs/architecture/system-architecture.md](docs/architecture/system-architecture.md) for a
fuller write-up of the same architecture described below.

## Architecture (lambda module)

Request flow: `BacklogTimeRecorder` (the Lambda `RequestHandler`) → `IssueUpdateOrchestrator` → a list of
`UpdateStrategy` implementations, each independently deciding whether it applies and mutating a shared
`UpdateIssueParams` before a single `client.updateIssue(params)` call.

- **`handlers/BacklogTimeRecorder`** — entry point (`handleRequest`). Decodes the webhook body (base64 if
  needed) into a `WebhookPayload`, inspects the issue's `changes` list for a `status` field change and/or a
  `startDate`/`limitDate` change, and only proceeds for status transitions to Open/InProgress/Closed
  (`Issue.StatusType`) or any date change. `IssueUpdater` is lazily constructed from `BACKLOG_API_KEY` (env
  var) so it can be swapped for a test double via the package-private constructor.
- **`handlers/IssueUpdateOrchestrator`** (implements `IssueUpdater`) — fetches the raw issue from Backlog,
  wraps it in `IssueWrapper`, builds a `ProjectContext` (lazy milestone lookup/creation for the issue's
  project), then runs each `UpdateStrategy` in order: `MilestoneUpdateStrategy`,
  `ActualHoursUpdateStrategy`, `StartedAtUpdateStrategy`. If no strategy applies, no Backlog update call is
  made at all (`updateIssue` returns `null`).
- **`strategies/*`** — each strategy has `canApply(IssueWrapper, ProjectContext)` (decides eligibility, may
  cache state needed by `apply`) and `apply(...)` (mutates the shared `UpdateIssueParams`). Adding a new
  automated update means adding a new `UpdateStrategy` and registering it in
  `IssueUpdateOrchestrator`'s constructor list — strategies are independent and composable, not
  mutually exclusive.
  - `MilestoneUpdateStrategy`: on a date change, computes the set of monthly (`yyyy-MMM`) milestones the
    issue's start→due range should belong to via `MilestoneHelper`, keeps non-monthly milestones untouched,
    drops monthly milestones no longer in range, and creates any missing ones through
    `ProjectContext.getOrCreateMilestone`.
  - `ActualHoursUpdateStrategy`: on transition to Closed, if actual hours aren't already set, computes them
    from the "Started at" custom field (a `;`-delimited list of start/end timestamp pairs) or falls back to
    issue creation time, via `TimeTrackingHelper`. Skips applying if the computed value is out of the
    sane `[0, 999]` range.
  - `StartedAtUpdateStrategy`: on transition to Open/InProgress, appends a new timestamp to the "Started
    at" custom field (semicolon-delimited running log of start/stop times).
- **`helpers/TimeTrackingHelper`** — parses/formats the "Started at" custom field and sums elapsed
  *working* time across its start/end pairs (delegating to `WorkScheduleHelper`), rounded to one decimal
  hour.
- **`helpers/WorkScheduleHelper`** — defines the work calendar: weekdays only, 09:30–19:30 JST. All
  actual-hours math excludes weekends and outside-hours time.
- **`helpers/MilestoneHelper`** — pure date/name logic for monthly milestones (`yyyy-MMM` format, e.g.
  `2026-Aug`), independent of the Backlog API.
- **`models/IssueWrapper`** — adapts a raw `backlog4j` `Issue` plus the webhook's new status code and
  date-changed flag into the typed accessors strategies use (dates converted to JST `LocalDate`).
- **`models/ProjectContext`** — lazily-cached per-project milestone list with get-or-create semantics, so
  multiple strategies/lookups within one invocation don't refetch or duplicate-create milestones.
- **`models/Issue`** — a `backlog4j` issue subtype extended to deserialize the webhook's `changes` array
  (field/old/new value triples), which the stock `backlog4j` model doesn't expose.

Status codes referenced throughout (`Issue.StatusType` from `backlog4j`): the handler only reacts to Open,
InProgress, and Closed — other custom workflow statuses are ignored.

## PBI status validation (opt-in, separate from the update strategies)

Independently of the milestone/actual-hours/started-at strategies above, `BacklogTimeRecorder.handleRequest`
also runs an opt-in check that flags (but never reverts) unwanted status transitions on "PBI"-type issues:

- **`models/RestrictedStatusTransitionPolicy`** — pure policy logic built from three env vars via
  `fromEnv()`: `PRODUCT_OWNER_USER_IDS` (CSV of Backlog user IDs), `SETTING_PRIORITY_STATUS_IDS` (CSV of
  numeric status IDs — the "Setting Priority" status has a different ID per project), and
  `ENABLED_PROJECT_KEYS` (CSV of project keys the check applies to). All three are optional; each rule is
  disabled when its inputs are empty. It exposes `isEnabledProject`/`isPbiIssueType` (gating), plus three
  checks: `isRestrictedTransition` + `isAuthorized` (Open→Setting Priority or any→Closed requires an actor
  in `PRODUCT_OWNER_USER_IDS`), `isInvalidOpenTransition` (from Open, a PBI may only move to Setting
  Priority or Closed; actors in `PRODUCT_OWNER_USER_IDS` are exempt and never warned, while the
  creation-status check still applies to everyone), and `isInvalidCreationStatus` (a PBI must be created as Open).
- **`handlers/StatusChangeNotifier`** (interface) / **`IssueUpdateOrchestrator`** (also implements it) —
  `notifyUnauthorizedStatusChange`/`notifyInvalidStatusTransition`/`notifyInvalidCreationStatus` each post a
  Backlog issue comment (via `postViolationComment`, notifying the hardcoded
  `STATUS_VIOLATION_NOTIFY_USER_ID`) describing the violation. Nothing is ever reverted automatically.
- In `BacklogTimeRecorder.handleRequest`, this check only runs when `issue.getIssueType().getName()` is
  exactly `"PBI"` **and** `payload.getProject().getProjectKey()` is in `ENABLED_PROJECT_KEYS` — computing
  that gate is wrapped in a `try/catch (RuntimeException)` so a malformed env var (e.g. a non-numeric ID)
  logs an `ERROR` and disables the check for that invocation instead of crashing the whole Lambda. Issue
  creation (`Activity.Type.IssueCreated`) is checked against `isInvalidCreationStatus`; any other status
  change is checked against `isInvalidOpenTransition` first (skipped when the actor `isAuthorized`, i.e. a
  Product Owner), then `isRestrictedTransition` + `!isAuthorized`. This validation is entirely separate from the `newStatus`/`hasDateChange` branch below it
  — it runs (or not) regardless of whether the update strategies also fire for the same webhook.

## Gotchas

- The Lambda Function URL has `FunctionUrlAuthType.NONE` — it's publicly reachable over HTTPS with no
  signature or secret verification of the caller. Security relies solely on the URL being unguessable.
- The Backlog space name (`"faber-wi"`) is hardcoded in `IssueUpdateOrchestrator`'s `BacklogJpConfigure`
  call, not configurable via env var.
- If a date-change-only webhook (no status change) fails inside `updateIssue`,
  `BacklogTimeRecorder.handleRequest` catches the exception, logs it at `ERROR`, and still returns a
  success-range HTTP response — Backlog never sees a delivery failure, so failures are only visible in
  CloudWatch Logs.
- `BACKLOG_API_KEY` is required to deploy (and to build/run the Lambda for real), but **not** to run
  `mvn test` — the test suite invokes `BacklogTimeRecorder` via its package-private constructor with a
  no-op `IssueUpdater` fake, so no real API key or network call is involved.
- The PBI status-transition check is off by default: it only activates once `PRODUCT_OWNER_USER_IDS`,
  `SETTING_PRIORITY_STATUS_IDS`, and `ENABLED_PROJECT_KEYS` are all set and the issue's Backlog issue type
  is named exactly `"PBI"` — a project not listed in `ENABLED_PROJECT_KEYS`, or any other issue type, is
  silently unaffected. See [.github/workflows/deploy.yml](.github/workflows/deploy.yml) for how those three
  values are injected as secrets at deploy time.
- `STATUS_VIOLATION_NOTIFY_USER_ID` in `IssueUpdateOrchestrator` is a single hardcoded Backlog user ID
  (with a name comment), not configurable via env var — every flagged violation notifies that one user.

## Testing conventions

- `TestContext`/`TestLogger` in `lambda/src/test/java/com/lambda` are hand-written fakes for the Lambda
  `Context`/`LambdaLogger` interfaces, used to invoke `BacklogTimeRecorder.handleRequest` directly in tests
  without a real Lambda runtime.
- `InvokeTest` and `IssueDeserializationTest` exercise the handler/model layer against sample payloads in
  `lambda/events/*.json`.
- Strategy and helper tests (`MilestoneUpdateStrategyTest`, `ActualHoursUpdateStrategyTest`,
  `WorkScheduleHelperTest`, `MilestoneHelperTest`) test each unit independently with fakes/mocks rather than
  hitting the real Backlog API.
- `RestrictedStatusTransitionPolicyTest` covers the PBI status-validation policy logic in isolation (no
  Lambda/Backlog involved). `StatusChangeNotificationTest` drives `BacklogTimeRecorder.handleRequest` with
  a fake `StatusChangeNotifier` to assert which violations get reported for a given webhook payload.
  `IssueUpdateOrchestratorDescribeStatusTest` covers `IssueUpdateOrchestrator.describeStatus`'s formatting
  of status codes (including the `Custom` status fallback) used in violation comment text.
