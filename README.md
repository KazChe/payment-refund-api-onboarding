# Payment Refund API onboarding

Working implementation for the Postman Customer Success Engineer exercise.
A push to this repository onboards the Payment Refund API into a Postman
Enterprise team: one workspace, the spec in Spec Hub, baseline, smoke and
contract collections, one environment per deployment stage, a mock server, a
smoke monitor, and the generated assets committed back here.

The second service, the Claims Processing API, lives in
[claims-processing-api-onboarding](https://github.com/KazChe/claims-processing-api-onboarding).
Its `ADAPTATION.md` records what changed between the two services and how the
pattern transfers to GitLab CI.

## Contents

- [What the customer problem is](#what-the-customer-problem-is)
- [What is in this repository](#what-is-in-this-repository)
- [How it was built](#how-it-was-built)
- [How to run it](#how-to-run-it)
- [What the runs showed](#what-the-runs-showed)
- [Validation notes](#validation-notes)
- [Universal versus per-service](#universal-versus-per-service)
- [What the spec can tell us and what it cannot](#what-the-spec-can-tell-us-and-what-it-cannot)
- [What the platform team must provide](#what-the-platform-team-must-provide)
- [Issues encountered](#issues-encountered)
- [Trade-offs and what I would change](#trade-offs-and-what-i-would-change)
- [How AI was used](#how-ai-was-used)

## What the customer problem is

The customer has 2,000 Postman seats, hundreds of workspaces and thousands of
ad hoc collections. Activity looks fine on a dashboard. Engineering value is
low because nothing ties a collection to the spec it came from, nobody knows
which workspace is the real one for a service, and every team pays the
first-mile cost of setting Postman up by hand. The problem is sprawl without
trust, not absence of assets.

The fix this repository demonstrates is to make the repository the source of
truth. The spec lives next to the service code. A short workflow file turns
that spec into a governed set of Postman assets on every change. Application
teams copy one file and fill in a handful of values. The platform team owns
the file, the credentials and the conventions. Nobody opens the Postman
settings pages to onboard a service.

## What is in this repository

| Path | Written by | What it is |
|---|---|---|
| `specs/payment-refund-api-openapi.yaml` | customer (copied unchanged from the exercise) | the input |
| `.github/workflows/onboard.yml` | me | the workflow GitHub runs; the only file a service team edits |
| `.postman/resources.yaml` | the action | state file mapping repo paths to Postman IDs; drives reruns |
| `.postman/workflows.yaml` | the action | record of the run that produced the assets |
| `postman/collections/payment-refund-api/` | the action | baseline collection, Collection v3 multi-file YAML |
| `postman/collections/[Smoke] payment-refund-api/` | the action | smoke collection |
| `postman/collections/[Contract] payment-refund-api/` | the action | contract collection |
| `postman/environments/*.environment.yaml` | the action | dev, qa, uat, prod environments |
| `postman/globals/workspace.globals.yaml` | the action | workspace globals |
| `postman/exports/*.postman_collection.json` | me, via the Postman API | Collection v2.1 JSON exports of the three collections, runnable with the Postman CLI or Newman |

The YAML under `postman/` is what the action writes back. The JSON under
`postman/exports/` is the same three collections fetched from the Postman API
after the last run, included because the exercise asks for collection exports
and because the v3 YAML format is not directly runnable by Newman.

## How it was built

### Approach

One GitHub Actions workflow calls Postman's own onboarding action,
`postman-cs/postman-api-onboarding-action`, pinned to the immutable tag
`v4.3.1`. That action is an orchestrator. It calls the other two public
actions in order, at versions it pins itself: `postman-bootstrap-action`,
which creates the Postman side (workspace, spec in Spec Hub, baseline, smoke
and contract collections, mock, monitor), then `postman-repo-sync-action`,
which creates the environments, links the workspace to the repository, runs
the generated smoke and contract collections, and commits the generated files
back. Calling the orchestrator means one `uses:` line instead of two and no
hand-wiring of bootstrap outputs into repo sync inputs. The run log shows the
two halves as two blocks. Run 1 succeeded in the first block and failed in
the second, which is how I knew the Postman assets existed before the fix.

The workflow adds three things around that call.

1. **Preflight.** Fails fast if the API key secret or the spec is missing,
   prints the spec title and version, and calls `GET /me` on the Postman API
   so the log shows which user and team the key belongs to. Everything the
   action creates lands in that team.
2. **Explicit environment URLs.** The action does not read the spec's
   `servers[]` list when it builds environments. Without
   `env-runtime-urls-json` every environment has an empty `baseUrl`. The
   workflow builds that JSON from the four servers in the spec, with the dev
   URL overridable at dispatch time so the generated tests can be pointed at
   the mock.
3. **Run summary.** The workspace URL, mock URL, monitor ID and sync status
   are written to the GitHub job summary, so a reviewer does not have to read
   the log.

### Why the starter action was not used

The exercise ships a composite action under `starter-assets/actions/onboard-service/`.
I did not copy it, for two reasons.

- It pins `postman-api-onboarding-action@v0`, a June 2026 line. The current
  immutable release is `v4.3.1`, and the input surface changed between them.
- It passes `spec-url: ${{ inputs.spec-path }}`. The upstream action expects
  `spec-url` to be an anonymously fetchable HTTPS URL and `spec-path` to be a
  repository-relative path. Feeding a path into the URL input breaks the spec
  fetch. For a spec in the same repository the correct input is `spec-path`
  alone, which is what this workflow does.

A customer template with a wrong input name is the kind of thing that
propagates to fifty repositories before anyone notices. Validating the starter
against the upstream action's `action.yml` before copying it is the cheapest
check in the whole exercise.

### Decisions worth knowing

- **Trigger.** `workflow_dispatch` plus `push` to `main` filtered to `specs/**`
  and the workflow file itself. The action's write-back commit touches only
  `postman/**` and `.postman/**`, and commits made with the job token do not
  retrigger workflows, so there is no loop.
- **Permissions.** `contents: write` so the action can commit, `actions: write`
  because the action declares it. The repository's default workflow token
  permission also had to be switched to read and write.
- **Generated CI workflow switched off.** The action can also write a second
  workflow, `.github/workflows/ci.yml`, that reruns smoke and contract on
  every push and every six hours. The job token cannot create workflow files,
  and run 1 failed on exactly that. See [Issues encountered](#issues-encountered).
- **No pinned asset IDs.** Reruns resolve the workspace, spec, collections,
  mock and monitor from the committed `.postman/resources.yaml`. Run 3 proved
  that with no IDs in the workflow.
- **Concurrency group per branch** so two pushes cannot race on the write-back.
- **Mock visibility is the action default, public.** Fine for example.com
  payloads. A customer would set `mock-visibility: private`.

## How to run it

### Prerequisites

- A Postman Enterprise team. The exercise used a 7-day Enterprise trial on a
  team named `cse-exercise`.
- A Postman API key for a user on that team. Personal settings, API keys. Not
  team settings.
- A Postman access token. For the exercise this is the Postman CLI login
  session token from `~/.postman/postmanrc`. A customer would use a service
  account token. The action warns when the token is not a service-account
  token and continues.
- GitHub repository settings, Actions, General, Workflow permissions set to
  read and write.
- Repository secrets `POSTMAN_API_KEY` and `POSTMAN_ACCESS_TOKEN`.

### First run

Push the spec and the workflow to `main`. The push triggers the workflow.
About a minute later the job summary shows the workspace URL, and a commit
named `chore: sync Postman artifacts and metadata` appears with the generated
files and the state file.

### Rerun

Change the spec and push, or trigger the workflow by hand.

```
gh workflow run onboard.yml
```

The log shows `Using existing workspace`, `Updating existing spec`,
`Discovered existing mock`, `Discovered existing monitor`. Collections are
regenerated and updated in place. Nothing is duplicated.

### Recover from a half-finished run

The two halves of a run are not atomic. Bootstrap creates assets in Postman
through a series of API calls with no rollback. Repo sync then commits the
generated files and the state file in one push. If that push fails, as it did
in run 1, Postman has assets the repo does not know about, and the next run
would create a second spec and a second set of collections.

The workflow carries seven optional recovery inputs for this case. Take the
IDs from the failed run's log, or from the Postman API, open Run workflow in
the Actions tab, fill in the recovery fields for one run, and run it. The
action updates the existing assets in place and writes the state file. After
that, leave the fields empty. On a push they are always empty and ignored.

```
gh workflow run onboard.yml \
  -f workspace_id=<id> -f spec_id=<id> \
  -f baseline_collection_id=<uid> -f smoke_collection_id=<uid> -f contract_collection_id=<uid> \
  -f monitor_id=<id> -f mock_url=<url>
```

### Run the generated tests against something reachable

The spec's hosts are placeholders, so the built-in smoke and contract runs
fail on DNS. Point the dev environment at the mock the first run created.

```
gh workflow run onboard.yml -f dev_base_url=https://6f58caea-6e80-4646-98f2-622cad93a8b5.mock.pstmn.io
```

The run uploads JUnit results as a workflow artifact. Note that this rewrites
the committed dev environment's `baseUrl` to the mock URL. A later run without
the override sets it back to the spec's dev host.

### Run the exported collections locally

```
postman login --with-api-key "$POSTMAN_API_KEY"
postman collection run "postman/exports/[Smoke] payment-refund-api.postman_collection.json" \
  --env-var baseUrl=https://6f58caea-6e80-4646-98f2-622cad93a8b5.mock.pstmn.io
```

## What the runs showed

All runs are in the [Actions tab](https://github.com/KazChe/payment-refund-api-onboarding/actions).

| Run | Trigger | Result | What happened |
|---|---|---|---|
| [1](https://github.com/KazChe/payment-refund-api-onboarding/actions/runs/49024054789) | push | failed at write-back | Postman side fully created in 11 seconds. Push rejected because the job token may not create `.github/workflows/ci.yml`. State file never landed. |
| [2](https://github.com/KazChe/payment-refund-api-onboarding/actions/runs/49024314662) | push | success | Generated CI off. Run 1's asset IDs pinned for this one run so nothing was duplicated. State file committed. |
| [3](https://github.com/KazChe/payment-refund-api-onboarding/actions/runs/49024543402) | push | success | Pins removed. Reuse driven by the state file alone. |
| [4](https://github.com/KazChe/payment-refund-api-onboarding/actions/runs/49024659466) | dispatch, dev URL = mock | success | Smoke and contract executed against the mock. |

Test results from the JUnit files attached to each run under "Artifacts" at
the bottom of the run page. The action runs the collections with the Postman
CLI inside the GitHub job; the results are not stored in Postman.

| Run | Target | Smoke | Contract |
|---|---|---|---|
| 2 | spec's dev host (unreachable) | 18 of 18 assertions failed, no response | 13 of 208 failed, no response and no credentials |
| 4 | mock | 1 of 18 failed | 7 of 208 failed |

The run 4 failures are the interesting ones.

- **Smoke, 1 failure.** `POST /refunds` got a 503 from the mock. The mock
  served the spec's own "Service unavailable" example for that operation. A
  mock answers with whatever the spec documents, and this spec documents a
  503.
- **Contract, 6 failures, "Request did not carry credentials".** The
  generator configured OAuth2 authorization code at collection level, which
  cannot run without a browser, so no `Authorization` header is ever sent.
  One of the six is `GET /health`. The spec never exempts health from the
  global security requirement, so the generated contract expects credentials
  on a liveness check. That is a spec defect surfaced by the tooling.
- **Contract, 1 failure, request schema.** The generator used the spec's own
  `full_refund` example as the request body. That example sends
  `amount: null`. The schema says `type: integer, minimum: 1`. The spec
  contradicts itself and the generated test caught it. The action also
  flagged this at generation time as `CONTRACT_EXAMPLE_SCHEMA_MISMATCH`.

The 195 contract assertions that passed in run 2, with no server answering,
are static checks on the generated requests. A green count there is not
evidence the API works. The exercise README says to validate the artifacts,
not the job status, and these numbers are why.

## Validation notes

What I checked and how.

- **Workspace contents, via the Postman API** rather than the sidebar.
  `GET /workspaces/c36d8021-7f62-4cbd-af44-0b7f16dbec88` reports
  collections 3, environments 4, specs 1, mocks 1, monitors 1. The browser
  sidebar initially showed no mock or monitor. In the current Postman UI
  monitors live under the Services tab of the workspace. The API settled it.
- **Mock** `payment-refund-api Mock`, public, bound to the baseline
  collection and the dev environment.
- **Monitor** `payment-refund-api - Smoke Monitor`, bound to the smoke
  collection and the prod environment, created with no schedule because
  `monitor-cron` was not set, triggered once per run. Its last run errored,
  as it should, because prod is example.com. It goes green only when prod is
  reachable from Postman's cloud. That is a network question for the platform
  team, not a configuration problem.
- **Reuse.** Run 3 log lines, with no IDs in the workflow. The state file is
  the only memory the action has, so it must be committed. If the write-back
  fails, as in run 1, the next run creates a second spec and second set of
  collections in the same workspace.
- **Environments.** Four files, each holding `baseUrl`, `CI` and
  `RESPONSE_TIME_THRESHOLD`. No auth variables. Security schemes in the spec
  create no environment variables.
- **Health request.** Every request in the smoke collection, health included,
  inherits collection auth. Confirmed in the JSON export.
- **Secrets.** The API key does not appear in the repository tree, its
  history, the public run logs, or the JSON exports. Checked with grep
  before every push.

## Universal versus per-service

The Claims repository was built by copying this workflow and changing six
values. The diff between the two files is seven hunks, all of them values.

Universal, and shared by every service: the action and its version, the two
secrets, the job permissions, the preflight, the generated CI switch, the
rerun behaviour through the state file, the run summary.

Per-service, and supplied by the team that owns the service:

| Value | Payments | Why it cannot be universal |
|---|---|---|
| `PROJECT_NAME` | payment-refund-api | names everything in Postman |
| `SPEC_PATH` | specs/payment-refund-api-openapi.yaml | the input |
| `domain` | payments | governance grouping |
| `environments-json` | dev, qa, uat, prod | stage list is a deployment fact the spec does not carry |
| environment URLs | four hosts | same |
| credentials | none available | see next section |

The full comparison, including auth per service and the GitLab path for
Claims, is in the Claims repository's
[ADAPTATION.md](https://github.com/KazChe/claims-processing-api-onboarding/blob/main/ADAPTATION.md).

## What the spec can tell us and what it cannot

Checks the action infers from the spec alone.

- Status codes, content types and response headers declared per operation.
- JSON Schema validation of response bodies, and of request bodies built
  from examples.
- Presence of credentials for every operation under a security requirement.
- Response time under a threshold, body not empty, for smoke.
- Example-versus-schema consistency at generation time.

Things the spec cannot carry and a human must supply.

- **Real credentials.** A spec names a scheme, never a value. Payments
  declares OAuth2 authorization code, which needs a browser, and a JWT
  bearer. CI needs the JWT path with a token minted from the internal
  identity provider.
- **Real hosts.** All servers in the exercise specs are example.com.
- **Valid identifiers.** `{refundId}` has no real value, so path parameters
  are placeholders and the generated requests for those operations can only
  check shape.
- **Business flows.** Create, then cancel, then check status is service
  knowledge. The generator tests operations independently.
- **Non-functional promises.** The description mentions rate limits and
  tiers. Nothing in the spec encodes them, so nothing can test them.
- **Which operations are safe to run against which environment.** The smoke
  collection sends a `POST /refunds`. Against prod that is a real refund.
  The monitor watches prod with the smoke collection. A platform team must
  decide which operations the monitor is allowed to exercise.

Spec quality decides how useful the generated tests are. The Payments spec is
rich enough that the generator caught a real defect. The Claims spec, with no
examples and no documented 401, produced more assertions that assert less.

### How to extend them for service-specific confidence

The generated assets prove the wiring. Each step below adds something only
the service team knows, in the order I would do them with the Payments team.

1. **Inject credentials per environment.** A JWT minted from the internal
   identity provider, stored as a secret-typed variable in each Postman
   environment, so the six "did not carry credentials" failures become real
   authenticated calls. The onboarding action supports this through
   `environments-json` or a pre-request script in `collection-scripts-json`.
2. **Point environments at real hosts.** Replace the example.com URLs with
   the customer's dev, qa, uat and prod. Smoke and contract then run against
   the service instead of the mock.
3. **Fix the two spec defects first.** Add `security: []` to `/health` and
   correct the `full_refund` example. Both are five-line changes, and both
   failures disappear on the next push without touching any test.
4. **Add one chained flow.** Create a refund, read its status, cancel it,
   confirm the cancelled state. The generator tests operations one at a time.
   A short collection written by the team covers the business rule that
   matters, and it lives in the same workspace alongside the generated ones.
5. **Decide what the monitor may touch.** The smoke collection sends
   `POST /refunds`. Against prod that is a real refund. Give the monitor a
   read-only subset, or point it at uat, before scheduling it.
6. **Turn on the breaking-change gate.** The onboarding action has an input,
   `breaking-change-mode`, that diffs the pushed spec against the one already
   published in Spec Hub before mutating anything. A removed field then fails
   the push instead of surprising a consumer. One more input on the action we
   already call, no new tool.

Steps 1 to 3 are configuration and take an afternoon with the platform team.
Steps 4 to 6 are where the service team's knowledge enters, and they are the
first things to cover in the working session.

## What the platform team must provide

- **A GitHub App or fine-grained PAT** with `contents` and `workflows` write,
  passed to the action as `gh-fallback-token`, if they want the generated CI
  workflow. The job token cannot create workflow files. Without it, the
  generated CI stays off, which is what this repository does.
- **A Postman service account** whose token replaces a person's login
  session as `POSTMAN_ACCESS_TOKEN`. Session tokens expire and the action
  warns on every run.
- **Organization-level secrets** for the two Postman credentials, so service
  teams never see or copy them.
- **Real base URLs** per environment per service, and network reachability
  from Postman's cloud to whichever stage the monitor should watch.
- **Credentials per environment** as secret-typed Postman environment
  variables, or a pre-request script that exchanges a client credential for
  a token.
- **Spec hygiene rules** before a service is onboarded. For Payments that
  means `security: []` on `/health`, a `full_refund` example that matches
  its schema, and a decision on which operations are read-only.
- **The default workflow permission** set to read and write on each
  onboarded repository, or the equivalent organization policy.
- **A decision on telemetry.** The action sends one anonymous event per run.
  `POSTMAN_ACTIONS_TELEMETRY=off` disables it.

## Issues encountered

In the order they happened.

1. **Two briefs.** The PDF brief and the repository README differ in format
   and scope. I followed the repository README as instructed and used the PDF
   only for the deliverable list.
2. **Enterprise trial not offered.** My Postman account was a personal account
   with no team, and the trial is team-level. The Billing page offered a paid
   plan with no trial option. Creating a team from the desktop app gave no
   confirmation, and doing it twice silently created two teams with generated
   names. The trial appeared only after naming the team and switching to it
   in the browser.
3. **Finding the API key.** It is under personal settings. Team settings has
   separate pages for Postman keys and service accounts, which is where a new
   admin looks first.
4. **Starter action input bug.** `spec-url` fed with a path, and a v0 pin.
   Not used.
5. **Run 1 write-back rejected.** "refusing to allow a GitHub App to create
   or update workflow `.github/workflows/ci.yml` without `workflows`
   permission". The Postman assets already existed, so a plain rerun would
   have duplicated the spec and collections. Fixed by switching the generated
   CI off and pinning run 1's IDs for one run, then removing the pins. The
   pins are now permanent optional inputs on the manual trigger, so the
   recovery is a form in the Actions tab instead of an edit to the file.
6. **Mock and monitor not visible in the sidebar.** They existed. The API
   confirmed it and the new UI groups monitors under Services.
7. **Generated tests fail against example.com.** Expected. Run 4 against the
   mock separates wiring problems from host problems.
8. **Access token versus API key.** The CLI login token returns 401 against
   the public API. The API key is needed for direct API calls. Both secrets
   are needed by the action, for different purposes.
9. **Trial exclusions.** The trial does not include API Catalog or Insights.
   The action warned that `system-env-map-json` was empty, which affects API
   Catalog filters. Not reachable in this exercise.

Items 2 and 3 cost about an hour before the first useful action. Multiply by
2,000 seats and that is the gap between activity and value in the customer
brief. One admin pays that cost once when the workflow is automated.

## Trade-offs and what I would change

- **One repository per service** rather than one onboarding repository with
  a matrix. It matches how the customer's teams already work and keeps the
  state file next to the spec. The cost is one copy of the workflow per
  service, which is why the workflow is short and the per-service values sit
  at the top.
- **Generated CI off.** The trade is a second workflow that reruns tests on
  a schedule against needing a GitHub App. For a customer I would set the
  App up once at organization level and switch the generated CI on.
- **Personal login token as the access token.** Works, warns every run. A
  service account is the right answer and an Enterprise feature the trial
  includes.
- **Public mock.** Default. Would be private for a customer.
- **No breaking-change gate.** The action supports `breaking-change-mode`
  which diffs the new spec against the published one before mutating
  anything. I left it off to keep the first run simple. It is the first
  thing I would add.
- **No credentials injected.** Nothing to inject against example.com. The
  action supports it through `collection-variables-json`,
  `collection-scripts-json` and rich `environments-json` entries, none of
  which was exercised.

## How AI was used

I used Claude Code in VS Code throughout, with one background subagent for
bulk reading. A dated log with a review line per entry is kept outside the
repository and is summarised here.

What AI did.

- Read the exercise brief, the PDF, and the four Postman action repositories,
  and produced the factual digest of inputs, state handling and generated
  assertions that the design rests on. The digest facts were then confirmed
  against real run logs rather than taken on trust.
- Inspected the three specs with grep and found the health, null example,
  mTLS and GitLab points above. A Spectral lint was attempted and blocked by
  the sandbox, so the findings are from reading, not linting.
- Wrote the workflow file, this README, the Claims adaptation analysis, the
  commit messages, and the shell used to export collections and query the
  Postman API.
- Diagnosed the run 1 failure and proposed the fix.
- Interpreted the JUnit results, including why the Claims contract run is all
  green and why that is not good news.

What I did.

- Read the exercise README and the PDF brief myself, and went through the
  exercise repository, including the starter assets and the three specs.
- Read up on the Postman building blocks separately: workspace, spec,
  collection, environment, mock, monitor, and how they relate.
- Researched the Postman Context Graph independently, including the launch
  post and the product documentation, before deciding how it fits the
  roadmap.
- Worked out the build plan together with the AI, step by step, and reviewed
  each step before it ran.
- Decided which brief governs and the scope of the build.
- Every click in Postman and GitHub: team creation, trial activation, API key
  generation, secrets on the Payments repository.
- Approved each outward action before it ran. The Claims repository was built
  from a nine-step plan I approved step by step, and I asked for an
  explanation before several of them.
- Corrected the framing of the customer problem from "nothing exists in
  Postman" to "sprawl without trust", which the brief actually describes.
- Reviewed this README, the workflow and the adaptation analysis before they
  were pushed.

What I did not have AI do.

- Run anything against the Postman API with my key without my knowing which
  call and why. All API calls were read-only queries of workspaces and
  collections.
- Fake results. Every number above comes from a run artifact or an API
  response, and the run links are in the table.

AI made the four-repository reading possible in an afternoon. It also made
mistakes I had to catch, including a wrong statement about the customer's
starting point and a tendency to explain more than I asked. The division that
worked was AI for reading, drafting and diagnosis, me for decisions, clicks
and review.
