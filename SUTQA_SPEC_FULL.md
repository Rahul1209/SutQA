# SutQA: Product and Engineering Specification

Version 1.0 · 18 December 2026 · Owner: Rahul (sole builder, using Cursor agents)

## 0. Start here

### 0.1 What SutQA is
SutQA turns a customer's request for test automation into a **complete, verified, ready-to-run automation project**. The customer fills in a short form, answers a few questions while the system works, and downloads a project they can run without writing code. Every test in the delivered project has been executed and verified. Nothing in it is placeholder or fake.

### 0.2 How to use this pack
- Read this file first. **Where it disagrees with any other file, this file wins.**
- The other files hold the detail. Section numbers are kept from the planning history so cross-references hold. Some numbers are missing because those sections were superseded and removed.
- Status labels: **Agreed**, **Agreed in principle**, **Baseline** (accepted starting point, refine while building), **Proposed**, **Open**.
- Do not invent requirements. If something is missing or unclear, ask the owner.

| File | Contents | Sections |
|---|---|---|
| 00-START-HERE.md | Decisions register, rules, scope, calendar, open items | 0 |
| 01-product-and-ui.md | Problem, scope, screens, edit rules, results and history, UI principles, Git delivery, in-run questions, presets, decisions | 1, 2, 4, 5, 8.1, 11, 12, 13, 14, 17, 18, 19, 21, 23, 30, 42.5, 44 |
| 02-field-dictionary.md | Every field: ID, type, limit, rules | 27 |
| 03-backend-and-verification.md | Verification, real-data policy, code-unit loop, backend design, data model, API, agents, intelligence, gateway, execution, security, build order | 32, 34, 36, 38, 40, 47 to 61 |
| 04-decisions-and-operations.md | Trial setup, budget, AI accounts, privacy, hosting, runner routing | 63, 65, 67 |
| 05-cursor-setup.md | How the Cursor agents, rules, and approval protocol work | 26 |

### 0.3 Version 1 (trial) scope

| Topic | Decision |
|---|---|
| Trial | 2 to 3 Indian companies for about 6 months, free, invite-only. **1 user per company. 1 active run per user.** |
| Start date | **1 April 2027**. |
| Success measure | At least 80 percent of the trial companies' requests satisfied. Definition: journeys requested that end with verified tests, divided by journeys requested. |
| Categories | Customers choose the category, no default. Build order: **Web, then API**, then Database and Backend (pipeline testing on databases and files, no reading of customer code), then Mobile (Android and iOS) after the trial starts. Unbuilt categories show Coming soon. |
| Languages and frameworks | Built as language packs. First pack: **Playwright with TypeScript**. Other packs in the UI (JS, Java, Python, C#, other frameworks) show Coming soon until built. |
| CI and Git | **GitHub Actions** for the generated pipeline. **GitHub** only for Git delivery. Keep a provision for more providers. |
| Run time | Target **30 minutes**, hard cap **45 minutes**. Runs against private targets through a customer's own runner may take longer. The trial terms say so. |
| Budget | About 10,000 rupees a month in total. Cursor plan costs 3,499 rupees for 2 months. About **8,250 rupees a month** remains for AI providers. |
| AI providers | **Claude, OpenAI, and Google**, all through the model gateway. Prepaid balances, auto-reload off. Caps per run, per day, per month. Nemotron Ultra only for experiments, never for customer data. Jev by TypeSafe for decisions, to be evaluated. |
| Hosting | Free tiers for the trial: a Linux machine with a **fixed public IP**, PostgreSQL, object storage, a hosted login service for the stand-in login. GCP or AWS later, by credits and cost. |
| Isolation | **Rootless Podman** on our own Linux machine. **No Docker.** |
| Customers | Indian only at first. Data protection rules take full effect on 13 May 2027, so design for them now. |
| Support | Manual, by the owner. No 24 by 7 support. |
| Website and platform | The main website (login, plans, billing) comes about a month after the product. A stand-in login with tenants and users is built now. A tenant is a company, and its plan sets the number of users. |
| Name | SutQA. Product domain and branding later. Test record marker: SutQA-runID. |

### 0.4 Rules that must never be broken
1. **Real data only.** Every value a test uses has a recorded origin: provided, observed, or rule-generated with the SutQA marker. The delivered project contains no sample, fake, placeholder, or demo content. The single allowed template is env.sample, which lists variable names only. (34.1, 44.1)
2. **Verified means verified.** A test is called verified only after passing the verification gates G1 to G10. Unconfirmed expectations are labeled and never counted as verified. (32, 38, 57)
3. **No AI inside test execution.** AI writes and reviews. Plain code executes. (34.2)
4. **One agent, one task.** The writer never judges its own work. Agents act only through tools provided by core. Every model call goes through the model gateway. (47, 53, 55)
5. **Confidentiality.** Nothing the user sees ever names an agent, model, tool, prompt, or internal service. (14, 23, 53.5)
6. **Edit locks.** Cost-critical fields cannot be edited after entry. Enforce on the server. (17)
7. **Question windows.** Optional questions 3 minutes, critical questions 15 minutes, one extension each, at most 3 visible, safety ceiling 40. An unanswered critical question is skipped with the flag User not available. (30, 44.3)
8. **Repair loop.** At most 3 repair attempts per unit. The repairer may never weaken assertions or change confirmed expected results. A real application defect is reported as a finding, never repaired to pass. (36.4)
9. **Production and logins.** Production runs write read-only tests only. At most 2 failed logins during scans and verification. Records created by tests carry the SutQA marker and are never created in production. (36.1, 44.4)
10. **Secrets.** Stored only as references. Never in JSON, logs, drafts in plain text, or AI calls. Not kept after a run. (58)
11. **Run outcomes.** No or minimal AI usage means Failed (system error). AI used but no code generated means Failed (no code generated). Any generated code is validated and the essential work completed, ending Completed or Partially completed. (63.4)
12. **Stop a run.** The user can Stop and keep finished work (default) or Stop and discard. Both stop all AI calls and test containers at once. (63.4)
13. **The delivered project** is complete and runs without writing code. It holds the README, Quick setup guide, env.sample, and run scripts. It holds no evidence, logs, secrets, or duplicates. (44.1, 38.3)
14. **Retention.** Deleted 7 days after download, or 30 days if never downloaded. At most 2 resumes per project. (18, 30.13)
15. **Sessions.** One active run and one active session per user, one active browser tab, sign-out after 20 minutes of inactivity, jobs keep running. (23.6)
16. **Cost caps.** Spending caps per run, per day, and per month in the gateway, on top of prepaid balances, plus the 45-minute time cap. (65.2)
17. **Learning.** Learn abstract patterns only, never business-sensitive data or flows. Only consented, redacted, trainable data. Nothing from customer code or secrets. (54.3, 63.6)
18. **AI privacy.** Pseudonymize before any AI call by default. No customer data to any free API tier. (63.5, 63.8)
19. **UI will keep changing.** Use a component library, design tokens, text in resource files, and configuration-driven pages. (19)

### 0.5 Screens and flow in brief
Six screens: **Category, Start details, Summary, Building, Results, History** (12.1). Only essential fields are asked upfront (30.2, plus team_language). Everything else is asked during the run as short questions with timers (30). The Building screen shows stage rings and ETA, with question cards when needed. Results has six blocks: Result, What we delivered, What needs your answer, What we assumed, What we could not do, Issues found in your application (42.5, file 01).

### 0.6 Architecture in brief
- **Backend areas:** intake (data from the UI), core (all non-AI functionality), discovery (scan, crawl, ingest, questions), agents (role-based), intelligence (advice and learning), models (gateway), observability, and contracts. One-way dependencies, contracts only between areas. (47.2)
- **Agent roles:** Supervisor (plain code), planners, workers, executors (no AI), reviewers. 13 AI roles, listed in 53.2.
- **Stack (Baseline):** TypeScript everywhere, PostgreSQL with row-level security, a durable queue with state in PostgreSQL behind an interface, S3-compatible object storage, a secret manager, REST plus server-sent events, OpenTelemetry. Offline learning in Python later. (47.4)
- **Runner routing:** our runner when the target is reachable. Our runner after the customer allows our fixed IP address. The customer's GitHub self-hosted runner for private targets. Otherwise a guide to set one up. (67.1)
- **Run flow:** Preparing, Exploring, Choosing the best setup, Designing scenarios, Building and Verifying (overlapped), Packaging. (51)

### 0.7 Conflicts resolved: what wins
- Final screens are the six in 12.1. Stage 2 and Stage 3 are in-run question groups, not pages (30). Page and stage labels in 02-field-dictionary.md are legacy names.
- The earlier local runner plan is replaced by runner routing (67.1). Section 56.2 was rewritten.
- "Pilot customer" means the trial companies (63.2).
- Docker is not used. Rootless Podman is (65.4).
- Absent-user mode is dropped (44.2).
- The category list in the UI stays, but only built categories are selectable.

### 0.8 Open items
1. Final hosting choice and region, and the fixed public IP requirement.
2. Whether trial companies with private environments use GitHub self-hosted runners. The routing handles either answer.
3. Which provider becomes primary, decided by the provider comparison (67.4), and exact balances and caps.
4. Legal: terms and conditions, privacy policy, consent and AI-disclosure text, a lawyer review, and answers to security questionnaires.
5. Message catalog and the six email template wording.
6. Platform integration contract fields (tenant, user, role, plan, credits).
7. Accessibility details, design tokens, and UX polish (last).
8. Numeric defaults: draft retention (proposed 7 days), log retention (proposed 90 days).
9. Evidence handling for AI review at high data sensitivity (proposed: text only).
10. Product domain and marker initials.
11. Access to and evaluation of Jev.
12. Machine-learning skill for the learning review after the trial.
13. iOS execution approach.

### 0.9 Suggested calendar (Proposed)
Aggressive for one builder. If behind, cut in this order: API category, Resume, history polish, extra presets.

| Window | Focus | Exit criteria |
|---|---|---|
| 18 Dec to 8 Jan | Foundations: repo with the Cursor pack, contracts, gateway with trace capture, intake and drafts, stand-in login, job engine skeleton, observability | A fake run goes from Start to Results with real events |
| 9 Jan to 12 Feb | Web vertical slice: scan, planning, test writing, execution, gates, packaging | A real app produces a verified project |
| 13 Feb to 5 Mar | Question service and timers, Resume, results and history, runner routing, provider comparison | Section 30 behavior works |
| 6 Mar to 26 Mar | API category, hardening, trial terms, security review | Web and API pass the same acceptance set |
| 27 Mar to 1 Apr | Trial readiness: onboarding, monitoring, kill switch | Trial starts 1 April |

### 0.10 Glossary
**Project:** one customer request. **Snapshot:** the immutable record of the upfront answers. **Run:** one execution of a project. **Journey:** a user flow to test. **Unit:** one small piece of generated code, normally one test. **Gate:** a verification check (G1 to G10). **Verified:** passed every gate. **Unconfirmed:** ran but its expected result was not confirmed by the user. **Question group:** a set of in-run questions. **Preset:** Smoke (up to 3 journeys), Standard (up to 5), Thorough (up to 10). **Marker:** the SutQA tag on records created by tests. **Runner:** the machine that executes tests. **Gateway:** the single door for all model calls. **Role and agent:** a role is one task, an agent is the AI that performs it. **Allowance:** the usage limit of a plan.


---

# SutQA specification: product and UI

See 00-START-HERE.md first. Where files disagree, 00-START-HERE.md wins.

## 1. Problem statement

Building test automation from scratch takes months to reach a first draft. Customers bear the cost, the framework and tool choice is a gamble made without evidence, and failures cause rework that burns more time and money.

**Core promise:** prove the approach works on the customer's real app first, then build. Measured by time to a working, trusted core suite (target: days instead of months for standard web flows).

**What this product is not:** it does not replace the QA team and does not promise a finished, zero-rework suite. It removes repetitive setup and gives the team a verified starting point.

## 2. Agreed scope

| Item | Decision |
| --- | --- |
| Platform | Five test categories: Web, API, Database, Mobile, and Backend data pipelines (Section 23.4). Desktop apps are out of scope. Build order is still open (Web or API first). |
| First problem solved | Greenfield automation setup: app scan, evidence-based framework recommendation, framework build, first working suite. |
| Delivery flow | Scan the app, run a trial in candidate frameworks, recommend with reasons, build the framework from fixed templates, generate and run tests, repair failures, with user confirmation at the Summary screen and through in-run questions (Section 30). |

## 4. Rules and constraints agreed so far

- Production is never scanned or tested with write actions. Read-only at most.
- Every AI output must be backed by evidence (a real run, a log, a screenshot). No claim of passing without execution proof.
- The user confirms what matters (the Summary screen and critical in-run questions) before work starts or tests are written. Unconfirmed items are labeled, never silently trusted (Section 30).

## 5. Risks and open decisions

| Topic | Why it matters | Status |
| --- | --- | --- |
| Trial companies and who pays (answered: free trial, the owner pays AI costs, Section 63.1) | Decides whether we design in a vacuum. Services company delivering for clients, or a product company's own QA team? | Open |
| App reachability | Apps behind a VPN or internal network cannot be scanned from the cloud. Needs a local runner or VPN setup. Major architecture and sales decision. Routing rule agreed in Section 67.1: our runner by default, the customer's GitHub self-hosted runner for private targets. | Open |
| Credential security | Storing customers' test logins requires encryption, strict per-customer isolation, and a security story for every sale. | To design |
| Weak assertions | If expected results are vague, generated tests will pass without proving business correctness. | Mitigated by confirmed expected results and the verification gates in Section 32 |
| Trial run cost | Scans, trials, and repair loops use AI calls and browser compute. Pricing must cover it. | To design |
| Scan coverage | The scan only sees what it can reach. Pages behind complex flows or specific data states may be missed. | Accepted limitation |
| Competition | mabl, Katalon, QA Wolf and others already cover parts of this. Differentiation must be stated clearly. | Open |

## 8. Screen specifications

Rule: every agreed screen gets a full specification here, covering every feature plus the frontend and backend development required. Each screen is marked Draft until the product owner approves it, then Agreed.

Each screen uses the same structure: purpose, fields and controls, validation, states, background work, frontend development, backend development, data and security, edge cases, and acceptance criteria.

### 8.1 Screen 1: App and environment (Status: Agreed)

**Purpose:** capture the app URL and environment, confirm authorization, and start the scan immediately so findings appear while the user continues.

#### Fields and controls

| Control | Type | Rules |
| --- | --- | --- |
| App URL | Text input, required | Trim spaces. Add https:// if the scheme is missing. Plain http allowed only for staging or test, with a warning. |
| Environment | Single select: Staging, Test, Production (read-only) | Required. No default selected, so the user must choose consciously. |
| App name | Text input, optional | Auto-filled from the page title after the first scan result. Editable. Replaced by the required Project name field in Section 27.3. |
| Authorization confirmation | Checkbox, required | Text: "I confirm I'm authorized to test this app." Agreed. Protects the product legally. |
| Continue | Button | Never silently disabled. Invalid input shows an inline error on the field. |
| Cancel scan | Link, visible only while scanning | Stops the scan job and keeps the entered values. |

#### Validation

- URL must be well-formed and include a resolvable domain.
- Reachability check (DNS plus HTTP response) with a 10-second timeout.
- Addresses on localhost, private ranges, or internal networks are blocked from the cloud scanner. Message: "This address isn't reachable from our environment. Allow our fixed IP address, or connect your GitHub self-hosted runner (Section 67.1)."
- Selecting Production shows a banner: "Read-only scan. No forms are submitted and no data is created."

#### Live scan panel

- Progress steps shown in order: checking address, detecting stack, mapping pages, finding login.
- Percentage indicator and a plain-language status line.
- Findings appear as chips the moment they are found: tech stack, page count, iframes, login type, captcha or bot protection.
- The user can continue to Screen 2 while the scan keeps running in the background.

#### States

Empty, validating, unreachable, blocked by bot protection or firewall, redirected to a login wall, scanning, partial result (scan limit reached), complete, failed with retry.

#### Scan limits (Agreed)

First pass: shallow crawl, up to 50 pages, up to 90 seconds, no form submission, no clicking of destructive actions. Deep exploration happens later, after login details are known.

#### Frontend development

- Form component with URL input, environment pills, optional name field, and authorization checkbox.
- Client-side URL normalization and format validation.
- Production warning banner.
- Live progress panel driven by a streaming connection (server-sent events or WebSocket), with polling as fallback.
- Findings chip list that updates in place.
- Error and state banners for every state listed above.
- Draft autosave and a warning when leaving with unsaved input.
- Responsive layout (mobile and desktop) and full keyboard and screen-reader accessibility.

#### Backend development

- Create intake session endpoint: stores URL, environment, authorization timestamp, and returns a session ID.
- URL validation endpoint with reachability check and protection against server-side request forgery (block internal addresses, limit redirects).
- Scan job queue with a worker pool and per-tenant concurrency limits.
- Sandboxed headless-browser worker that loads the app, with no access to other tenants' data.
- Detectors: tech stack fingerprinting, page and route mapping, iframe and shadow DOM detection, login form and SSO detection, captcha and bot protection detection, basic page speed metrics.
- Event stream endpoint that pushes progress and findings to the frontend.
- Cancel and retry endpoints.
- Rate limiting per user and per target domain.
- Audit log of who scanned what and when, including the authorization confirmation.

#### Data and security

- Every record carries a tenant ID, and every query filters by it (strict multi-tenant isolation).
- Scan results stored per session as structured JSON feeding the final intake JSON.
- No credentials are collected on this screen in the original design. Under Section 30 the start page also collects the first test account.
- Scans respect the read-only rule for Production and never submit forms.

#### Edge cases

- App behind VPN or internal network: needs private-network support (Section 36.2).
- Single-page apps that render nothing without JavaScript or with slow loading.
- Redirect chains and geo-blocked apps.
- Apps that block headless browsers.
- Very large apps exceeding the page limit.
- User changes the URL mid-scan: cancel the old job and start a new one.

#### Acceptance criteria

1. A valid staging URL starts a scan within 3 seconds of Continue.
2. Findings chips appear while the scan is still running.
3. An internal or private address is blocked with the private-network message.
4. Production selection shows the read-only banner and no write action is ever performed.
5. The authorization confirmation is stored with a timestamp.
6. A user can navigate to Screen 2 without waiting for the scan to finish.
7. Cancelling stops the worker job and releases its resources.

#### Open decisions for this screen

- RESOLVED: shallow first pass of up to 50 pages and 90 seconds.
- RESOLVED: the authorization checkbox is included.
- RESOLVED: private targets use the routing in Section 67.1.

## 11. Business model (principles agreed, pricing deferred)

### Agreed principles

- The product is subscription based with three tiers: Free, Mid, and Max.
- Free: only features that cost us little or nothing.
- Mid: a few paid features, priced to cover our cost plus profit.
- Max: all features at a higher price. Usage is supported up to the credits the customer has paid for.
- Profit margin must never be compromised.
- Never promise unlimited usage. Customers are limited by their paid credits.
- Selecting "All" test case types shows a warning with the estimated test count, run time, and cost, and suggests a smaller set. The user chooses a set that fits their credits or tops up.

### Deferred decisions

Pricing, the feature split across tiers, credit rules, and whether the Free tier is permanent or a time-limited trial will be decided after the features and the backend and AI support are confirmed.

### Design requirements to keep pricing possible later (Status: Agreed in principle, see usage_event in Section 50)

- Every billable action (scan, trial run, test generation, repair attempt, device minutes) is logged from day one as a usage event with tenant, action type, AI usage, compute time, and outcome. Without this data, prices cannot be set from real costs later.
- Every job has hard caps on retries, AI usage, and time, so one failing job cannot run up unbounded cost.
- The system must be able to produce a cost estimate before a run.
- Unit costs (per scan, trial, generated test, and repair) are measured in a prototype before any price is fixed.
- Free-tier abuse protection must be designed in: verified email, domain ownership verification before scanning, and strict limits.

### Change log addition

- Subscription model principles agreed. Pricing deferred.

## 12. Design revisions (Status: Agreed)

### 12.1 Page numbering

Final screen list for version 1. This replaces all earlier numbering, including the older Screens 1 to 5, Screens 1 to 9, and Pages 1 to 7. The screens are: 1 Category, 2 Start details (upfront fields only), 3 Summary, 4 Building (stage progress, in-run question cards, and needs-input), 5 Results, 6 History. The former Pages 3 to 7 and Stages 2 and 3 are no longer separate screens: their fields are asked as in-run questions (Section 30.3). In Section 27, labels such as Page 3 or Stage 2 are legacy names for question groups.

### 12.2 Pages adapt to the selected category

The category chosen on Page 1 decides which fields appear on the following pages. This is built as configuration-driven forms: each category has a form definition (pages, fields, validation rules, conditions), so adding a category means adding a definition, not rebuilding screens. Scan-driven follow-ups (Section 8.1) still apply on top.

- **Frontend:** a form renderer that reads the definition and shows pages, fields, and conditions.
- **Backend:** a versioned form definition service, shared validation rules, and one output JSON schema per category.

### 12.3 Product domain (asked during the run)

- Domain: the scan suggests one (for example e-commerce, banking, healthcare, logistics, insurance, SaaS) and the user confirms or changes it.
- One-line description of the product (free text, strongly recommended).
- Regulations that apply (multi-select: PCI, HIPAA, GDPR, none, other), because they change the tests and the data handling.
- Limit: the AI knows generic domain patterns, not the customer's specific business rules. The domain improves the proposed journeys and scenarios, not the business rules.

### 12.4 Simplified journeys (asked during the run)

- Journeys are shown as cards with a flow strip, for example Login, Dashboard, Create order.
- The AI drafts the expected result in plain English. The user taps Confirm or Edit, and types only where the draft is wrong.
- Each draft is labeled: "Suggested from the current app. Please confirm it is correct." Confirmation is mandatory, because a draft based on current behavior can bless an existing bug.
- Users can add their own journey in plain text. The scan marks recommended journeys. Limit of 3 to 5 journeys.

### 12.5 Selection rules

| Multi-select | Single select |
| --- | --- |
| Browsers | Environment (one per project in v1) |
| Login types | Data sensitivity |
| Test types | Yes/no questions |
| Journeys | CI tool (one pipeline is generated) |
| Third-party dependencies | Final framework |
| Regulations | Final language |
| Languages the team knows (input only) |  |

More selections multiply the work. For example, three browsers means three times the run time. This feeds the cost and run-time estimate shown before the build.

## 13. Summary screen (Status: Agreed in principle)

**Purpose:** the final check before any work starts. The user sees everything they entered on the start page and can change only the free-edit fields (Section 17).

### Content

Read-only grouped sections, each with an Edit link where editing is allowed (Section 17): category, app and environment, login (credentials masked), domain and journeys with confirmed expected results, team context, constraints, test types, recommended framework and language, and an estimate (number of tests, run time, and credit cost once pricing exists). Under Section 30, only the upfront answers, the coverage preset, and the estimate appear here. The other items are asked during the run.

### Edit behavior

- Edit jumps to the relevant page with all values preserved and returns to the summary afterwards.
- Edits to cost-critical fields are restricted. See Section 17.

### Confirmation

- Checkbox: the user confirms authorization to test the app and permission to use the provided credentials on the stated environment.
- Primary button: Start building.
- On confirm, the intake is saved as an immutable versioned snapshot with an ID and timestamp. Any later change creates a new version.

### Frontend development

Summary layout with grouped cards, masked credential display, Edit navigation with state preservation, dependency warning dialog, estimate panel, consent checkbox, and responsive and accessible design.

### Backend development

Snapshot service (immutable, versioned, per tenant), dependency map that decides which earlier results an edit invalidates, estimate service (test count, run time, usage), consent record with timestamp, and an idempotent start-job endpoint, so a double click cannot start two runs.

### Acceptance criteria

1. Every value the user entered appears in the summary, grouped by page.
2. Credentials are always masked.
3. Only free-edit fields (Section 17) can be edited from the summary, and the user returns to the summary with other values intact.
4. Cost-critical fields appear read-only with the message: To change this, start a new project from these answers.
5. Start building is blocked until the consent box is ticked.
6. Confirming creates a snapshot that cannot be modified afterwards.

## 14. Progress screen (Status: Agreed in principle)

**Rule (Agreed):** the backend work is completely isolated from the end user. The user sees an animated loader and stage-wise progress only. The UI, logs, error messages, and network responses never reveal AI agents, models, tools, prompts, internal service names, or technical internals.

### Content

- Animated loader.
- Stage list in user-facing language (proposed): Preparing your project, Exploring your app, Choosing the best setup (the framework trial), Designing test scenarios, Building your framework, Verifying tests, Packaging results.
- Each stage shows a small circular progress icon (a spinning ring while the stage runs, a green tick when it completes). A percentage appears only when real progress is known. No log lines and no business detail are shown.
- ETA for the whole build and for each stage, shown as an estimate range (values to be defined after the backend and infrastructure decisions) and updated as the job runs. If a stage overruns, show "Taking longer than expected" instead of a frozen or invented value.
- Message: "You can close this page. We will email you when it is ready," with a link to resume.

### Honesty rule

Progress and log lines reflect real stages. No invented percentages and no fake log lines. If a stage runs slowly, show a delayed message instead of a frozen bar, because fake progress destroys trust the moment it stalls.

### States

Queued, running, needs your input (shown as question cards on this screen, Section 30.7, or a return to the field that needs correction, such as a failed login), delayed, failed (generic message with a support reference ID and no internal details), cancelled, complete (goes to results).

### Cancel

Allowed. Stops all jobs. Credit and refund treatment is defined together with pricing.

### Frontend development

Loader animation, stage stepper, live stage status stream (server-sent events or WebSocket with automatic reconnect), resume on reload or return visit, state banners, and the email link.

### Backend development

- Durable job orchestration that survives page close, restarts, and crashes.
- Event translation layer that maps internal events to a fixed set of user-facing stage states and ETAs.
- Sanitized error mapping with support reference IDs linked to internal logs.
- Progress endpoint that returns generic data only.
- Strict per-tenant isolation and sandboxing of the customer's credentials during the run.
- Email notification service.
- Cancellation handling.
- Usage logging for every billable action (Section 11).

### Acceptance criteria

1. No screen, log line, error, or network response names an AI model, agent, tool, or internal service.
2. Closing the page does not stop the job, and returning resumes the live view.
3. A slow stage shows a delayed message, not a frozen or invented progress value.
4. A failure shows a generic message with a support reference ID.
5. Needs-input states show a question card, or return the user to the exact field that needs correction.
6. The user receives an email with a secure link when the job completes or needs input.

## 17. Edit restrictions on cost-critical information (Status: Agreed)

**Principle (Agreed):** users cannot freely edit information that changes our cost. Decision: cost-critical fields are not editable at all for a project run, and the user is warned before entering them.

| Field group | Rule |
| --- | --- |
| App URL, environment, category, login details, browsers, journeys, test types, third-party services, framework, language | Not editable at all for a project run. A warning is shown at entry: "Once entered, this cannot be changed for this project run." |
| App name, CI tool, Jira, reporting format, coding conventions | Free to edit. No cost impact. |
| Everything, after Start building | Locked. The snapshot is immutable. In-run questions are answered after Start building and are locked once submitted (Section 30.5). |

### Enforcement

Rules are enforced on the server, not only in the interface. Field-level edit rules live in configuration so they can change without code changes.

### Exceptions (Status: Agreed)

- A field that failed validation, for example a wrong password that causes a failed login, can be corrected without starting a new project. It costs nothing, and the project would otherwise be stuck.
- Start a new project from these answers: copies all earlier answers so the user changes only what was wrong. Whether this counts as a new billable project is decided with pricing.

### Frontend development

Locked fields appear read-only with the reason "To change this, start a new project." Every cost-critical field shows this warning at entry: "Once entered, this cannot be changed for this project run."

### Backend development

Field-level edit policy, server-side validation of every edit against the policy, a clone-as-new-project function, and usage logging.

### Acceptance criteria

1. A locked field cannot be changed, even by calling the API directly.
2. Entering a cost-critical field shows the no-change warning.
3. A project can be cloned into a new project with its answers pre-filled.
4. After Start building, no upfront field can be edited. In-run answers are locked once submitted (Section 30.5).

## 18. Results delivery and history page (Status: Agreed, details in Section 23)

### Delivery

Email never carries the project as an attachment. It carries a notification with a secure link. Large projects cannot be attached anyway, and attachments are a security risk. The finished project stays in the tenant's storage bundle until the user downloads it.

### History page

A list of the tenant's projects with these columns: project name, category, created date, status (Building, Needs input, Ready, Downloaded, Expired), size, expiry date, and actions (Download, View summary, View report, Resume (when allowed), Start a new project from these answers).

### Retention (agreed: 7 days after download, 30 days if never downloaded)

- After a verified complete download, the project is removed 7 days later (Agreed). The user is told at download time, and by reminder email, that the file will be deleted 7 days after download.
- If it is never downloaded, it expires after 30 days (Agreed), with reminder emails before expiry.
- Reason for the grace period: a download can fail or be lost, and regenerating a project costs real money. Storage is cheap compared with the AI cost. The real reasons to expire are plan quotas, privacy (holding less customer code), and housekeeping.

### Plan-based use later

Storage quota per tenant, the number of projects held, and the retention period become plan parameters when pricing is defined.

### Git delivery (Agreed in principle)

When the customer provides a Git repository (asked during the run, Section 30.3), the product can push the project to it as a pull request, with download as the fallback. Before pushing it must identify whether the repository is an automation repository, and if it cannot tell, it asks the user where to push. See Section 21.

### Security

Signed, expiring download links that require login. Strict tenant isolation. Role-based permission on who can download. Audit log of downloads. Encryption at rest.

### Frontend development

History page with status badges, expiry countdown, download action, and links to the summary snapshot and report.

### Backend development

Per-tenant storage bundle, download verification that confirms a complete transfer, retention and expiry jobs, reminder emails, signed link service, quota tracking, and audit logging.

### Acceptance criteria

1. The email contains a secure link and no attachment.
2. A project stays available until a verified download plus the grace period, or until expiry.
3. Expiry reminders are sent before removal.
4. Download links expire and require login.
5. One tenant can never see another tenant's projects.

## 19. UI design principles (Status: Agreed)

**The overall UI design will keep changing.** The UI must therefore be robust, easy to maintain, and easy to modify. A design change must never require rebuilding screens or touching backend logic.

### Principles

1. **Design system and shared component library.** Every screen is built from reusable components (inputs, pills, cards, banners, steppers, progress icons). Change a component once and every screen updates.
2. **Design tokens.** Colors, spacing, typography, corner radius, and motion are defined in one central place and never hard-coded in screens. This also allows the new company branding to be applied without editing screens. Because this product is one of several under one platform, tokens and components are shared platform-wide (Section 23.11).
3. **Configuration-driven pages.** Pages and fields come from form definitions (Section 12, subsection 12.2), so adding or reordering a question is a configuration change.
4. **No text inside code.** Labels, messages, helper text, and stage names live in resource files, which also prepares for translation.
5. **Logic separate from presentation.** Business rules and state sit apart from visual components, so screens can be restyled without changing logic.
6. **Contract-first API.** A documented, versioned API specification lets UI and backend change independently.
7. **Feature flags.** UI changes ship and roll back safely, and options such as changing the order of questions can be tried without a rebuild.
8. **Quality safety net.** Component tests, visual regression tests, and accessibility checks run automatically so frequent changes do not break existing screens.
9. **Component catalog.** A living style guide lets the product owner and designers review each component on its own.
10. **Responsive and accessible by default.**

### Guardrail

Use a mainstream UI framework and an existing component library as the base. Do not build a custom UI framework. Over-engineering is a risk, so flexibility is built only where change is certain: look and feel, text, page order and fields, and flows.

### Acceptance criteria

1. Changing a brand token (color or font) updates every screen with one edit.
2. Adding a question to a page needs only a definition change.
3. No user-facing text is hard-coded in components.
4. Every page has a visual regression test.

## 21. Git delivery and repository identification (Status: Agreed in principle)

**Decision (Agreed in principle):** when the user provides a Git repository, the product can push the generated project to it. Before any push, the product must know whether the repository is an automation repository. If it cannot tell, it asks the user where to push.

### Reality

A repository cannot be classified with certainty. Many teams keep end-to-end tests inside the application repository, repositories can be empty, and names and layouts vary. Detection therefore only suggests, and the user always confirms before anything is written.

### Detection signals (read-only)

| Signal | Points to |
| --- | --- |
| Test framework configuration files (Playwright, Cypress, Selenium, WebdriverIO, Appium) | Automation |
| Test libraries in the dependency files | Automation |
| Folders named tests, e2e, automation, qa, specs | Automation |
| Test run commands in the CI pipeline | Automation |
| Application source (UI components, server code, app build configuration) | Development |
| Both application source and test setup | Mixed |
| No files, or only a readme | Empty |
| Repository name or description keywords such as qa, automation, e2e | Weak hint only |

### Outcomes and behavior

| Result | What the product does |
| --- | --- |
| Automation, high confidence | Shows the evidence found and suggests pushing to a new branch with a pull request. The user confirms. |
| Mixed | Warns, and recommends a separate repository or a dedicated folder. The user chooses. |
| Development | Does not suggest a push. Offers a new separate repository, or download only. |
| Empty | Suggests pushing. The user confirms. |
| Cannot tell | Asks the user where to push. |

### Existing automation framework

If the repository already contains an automation framework, the project is no longer greenfield. The product pushes only to a new branch in a separate folder, warns about possible conflicts, and never changes existing files. Modifying existing frameworks is out of scope for now.

### Safety rules

- Never push to the default branch. Always use a new branch and a pull request.
- Never change existing files.
- Request read access first for classification. Request write access only after the user chooses to push.
- Least-privilege, repository-scoped access (an app installation or a scoped token), encrypted storage, tenant isolation, and an audit log of every push.
- First platform (proposed): GitHub. Then GitLab, Bitbucket, and Azure DevOps.

### Frontend development

Repository question during the run: repository URL and access method, a classification result card with evidence and confidence, a destination choice (push to this repository, use a new repository, or download only), and a confirmation showing the branch name and the files to be added.

### Backend development

Git provider integrations, a read-only repository analysis service, classification rules with confidence scoring, branch and pull request creation, secrets handling, a push audit trail, and failure handling (permission denied, branch conflicts).

### Acceptance criteria

1. Classification shows its evidence and a confidence level.
2. Nothing is pushed without explicit user confirmation.
3. A push never targets the default branch and never modifies existing files.
4. For Development and Cannot-tell results, the user is asked where to push.
5. Write access is requested only after the user chooses to push.

## 23. Frontend gap decisions (Status: Agreed unless marked Proposed)

This section records the decisions from the frontend gap review. Where it conflicts with an earlier section, this section wins.

### 23.1 Category fields and the JSON contract

- Each category (Web, API, Database, Mobile, Backend) gets its own field set, designed from what the backend needs to generate automation. The detailed field definitions are in Section 27.
- Every category produces one JSON file with a shared envelope (schema version, project ID, category, environment, scope, journeys and scenarios, coverage choices, team and delivery choices, scan results, user overrides with notes, consents) plus a category section. The schema is versioned and written so the backend team can read it easily.
- Credentials are never stored inside the JSON. It holds references to securely stored secrets.
- Drafts autosave and can be resumed. Drafts are encrypted and deleted automatically after a set period (value to be defined). Form definitions are versioned.
- Validation rules and messages are cataloged, in plain language, and describe the user's own input problems clearly. They never reveal internals.

### 23.2 Scan confirmation and rescans

- Identity check first: the scan shows the detected app name, page title, and a short summary, and the user confirms this is their app before any deeper scan.
- After the scan, detected values prefill the form. The user confirms or edits each value, can add an optional note about why, and can describe in plain words what to look at or how to scan.
- Limit: the initial scan plus up to 2 rescans per project. Scanning stays within the authorized domain.
- If the URL or links are invalid, the user cannot move to the next page until valid ones are entered. Retries are limited, and a clear message explains the problem.
- If an area is blocked (VPN, bot protection, login wall), the user sees a message that it is blocked and chooses how to proceed or to skip it. Skipped areas are listed as "not covered" in the results.

### 23.3 Repositories

- Repositories are optional. The Backend category asks for the backend code repository and the automation repository. All other categories ask for the automation repository only.
- If no repository is given, the project is delivered as a downloadable file.
- The automation-repository check in Section 21 still applies.

### 23.4 Backend testing (definition)

Backend testing means testing a data pipeline: an upstream project collects data, a background process processes, verifies, validates, and modifies it, and a downstream project uses the result. The backend code repository is requested for this category.

- Inputs (proposed): upstream and downstream systems (databases, files, APIs, queues), sample data, transformation and validation rules, and the schedule or trigger.
- Checks (proposed): completeness, transformation correctness, validation rules, reconciliation between upstream and downstream, handling of bad data, and repeatability.
- Source code policy (Proposed, needs legal review): read-only access, processing in an isolated environment, retention only for the project run, a consent statement that code is processed by AI services, an option to exclude folders, and no use of customer code for training.
- Build order: after Web, API, and Database.

### 23.5 Test priority ranking

- Priorities are always asked for a new project during the run. The question is optional, and the coverage preset's order is the default. If the same project returns, the previous ranking is suggested and the user may change it. When time or credits run out, top priorities finish first.
- Project identity for this purpose (Proposed): app domain plus category.
- The activity list for existing projects (add tests, fix failures, reduce flaky tests, migrate, add CI) is future development.

### 23.6 Sessions and jobs

- One active session per account. Only one browser tab per account is active. A second tab shows a prompt: "This account is active in another tab. Switch here?" Recommendation (Proposed): also limit concurrent running jobs per account, because that is the real cost control.
- Inactive users are signed out after 20 minutes if no job is running. Drafts are saved before sign-out.
- Running jobs continue in the background after sign-out. A job stops only when the user stops it, it finishes successfully, or it ends with an error and incomplete work.
- Run time target: a run completes within 30 minutes, and exceeding it is a defect to fix (Section 44.2). A hard run-time cap (Proposed: 45 minutes) stops a stuck job so cost stays bounded.
- Session rules belong to the platform (Section 23.11). The product handles expiry gracefully.

### 23.7 Errors

- Every error is handled. No raw exception pages are shown.
- Every error is logged with a code and the project ID, with no secrets.
- The user sees a short plain-English message. Unknown errors show a default fallback message with a support reference ID.
- If an error occurs at a critical point and the process cannot continue, the process stops and the user is told plainly.
- Recommendation (Proposed): save the intake snapshot and any partial results, and offer to restart from the same answers or resume from the last good stage, so users do not redo everything.

### 23.8 Result statuses and results page

- A verified test is one that passes every authenticity gate in Section 32, including 3 consecutive passing runs (Proposed value).
- **Completed:** every selected journey and test type is covered by verified tests, with no skipped or blocked areas.
- **Partially completed:** at least one journey is covered by verified tests, but some journeys, test types, or areas were skipped, blocked, or unverified. The page lists what is not covered.
- **Failed:** no verified tests could be delivered, or the framework could not be built.
- The results page shows: stages completed, time taken per stage, errors, warnings, a guide to the project files, the download link or repository link, the final status, a summary of the test types covered, the total number of tests written, the number verified passing, the not-covered list, next steps, and a support reference ID.

### 23.9 History page and retention

- Shows all past projects with date, status, download count, number of tests generated, time taken, and project type.
- Retention stays as agreed: deleted 7 days after download, and 30 days if never downloaded. Within that window the project has a download option. After deletion it is read-only detail with no download.

### 23.10 Notifications

Six email templates are approved: completed, partially completed, needs input, failed, expiry reminder, and deletion notice. The product emits events and the platform sends the emails. In-app notices and a support reference lookup are included.

### 23.11 Platform context

- This product is the first of 10 or more products under a main website. The website owns login, onboarding, pricing, subscriptions, dashboard, settings, legal pages, billing, organization and roles, session security, and the admin console. These are future or platform work.
- Integration contract (Agreed): the platform passes user, tenant, role, plan, and credits to the product and provides notifications. During development, a stand-in login and tenant simulate the platform.
- The design system and navigation will be shared across products, which updates Section 19. The product is a module with its own pages inside the platform's navigation.

### 23.12 Frontend freedom and boundaries

- **Free to change:** new screens, visual design, animations, and new pages.
- **Allowed with checks:** changing existing pages to a minimum extent, or the entire UX, as long as the data contract and the fixed rules hold and tests pass.
- **Fixed:** the confidentiality rule (no AI or backend internals shown), edit locks (enforced on the server), consent and authorization steps, the JSON contract (changes are versioned), the error rules, the accessibility baseline, and the security rules.
- New pages: each page is a self-contained folder, and a page registry generates the navigation. A conventions file guides the AI assistant to follow this structure.

### 23.13 UI sequencing and standards

- Order: wireframes, lock parameters, lock the workflow, integrate with the backend, and design tokens and UX last. Until then the UI uses a neutral standard component library with central tokens.
- Accessibility: provision from the start, with WCAG 2.2 AA as the starting target, refined as the product matures.
- Animation guidelines are decided later. Motion tokens and a reduced-motion switch are reserved.
- Supported browsers: Chrome, Safari, Edge, and Firefox.
- Starting performance budgets (Proposed, based on common web guidelines): main content visible within 2.5 seconds on typical broadband, interaction response within 200 milliseconds, page navigation within 1 second, and a small initial script size per page. Tuned after measurement.
- English first, with all text in resource files so more languages can be added. Responsive layouts for all pages.

### 23.14 Logging and testing

- Structured logs for every event and operation, tied to the project ID, recording what went wrong and how to fix it through an error code to cause to fix lookup. No secrets in logs.
- Testing order: unit, component, integration, functional, non-functional, security, performance, costing reliability, retest after every bug fix, then a final system test (positive flow, negative flow, extreme load) and a penetration test. Unit and component tests are written alongside the code, and the penetration test is done by a qualified specialist.
- Development uses Cursor agents with a plain-English approval step. See Section 26.

### 23.15 Future development

Existing-project workflow and its output, the component inventory, design tokens, estimate and credit display, account and billing screens, legal pages, onboarding, delete and export flows, public website, admin console, and API design (decided after the backend and infrastructure).

## 30. Minimal intake and interactive in-run questions (Status: Agreed in principle, details Proposed)

This section supersedes any earlier page order and the earlier placement of Stage 2 and Stage 3 as pages. Pages 3 to 9 are no longer separate upfront pages. Their fields are asked as short questions during the run, only when needed.

### 30.1 Principle

Ask only what is required to start. Ask everything else during the run, as a short question the user can answer with one tap or a few words. This reduces form fatigue, and it lets the product ask about what the scan actually found.

### 30.2 Upfront fields (the only fields asked before the run)

| Category | Upfront fields |
| --- | --- |
| Web | project\_name, web\_url, environment, authorization\_confirmed, first test account (role, username, password) or no login, coverage\_preset |
| API | project\_name, api\_base\_url, environment, authorization\_confirmed, API definition (optional), one credential set, coverage\_preset |
| Database | project\_name, db\_engine, connection method, host, port, database name, read-only credentials, read-only confirmation, environment (staging or test), authorization\_confirmed, coverage\_preset |
| Mobile | project\_name, platform, app build or link, environment, authorization\_confirmed, first test account, coverage\_preset |
| Backend | project\_name, upstream and downstream systems (names and types), read-only access for each, environment (staging or test), authorization\_confirmed, coverage\_preset |

**coverage\_preset** (Enum: smoke, standard, thorough; default standard; Locked) sets the cost estimate and the cost cap. Browsers, OS versions, and devices follow the preset defaults (for example Chrome only, one OS version, emulators).

The Summary screen shows the upfront answers, an estimate range for the preset, the consents, and a notice that short questions may follow. Every category also asks one more upfront field, team\_language (Section 44.4).

### 30.3 Where the other fields are now asked

| Field group | Asked as | Critical? | Default if unanswered |
| --- | --- | --- | --- |
| Product domain | Choice, scan guess preselected | Optional | The detected domain |
| Product in one line | Text | Optional | None |
| Regulations | Multi-choice with open text | Optional | None assumed, listed under Assumptions |
| Extra roles or accounts found by the scan | Choice plus secret input | Critical when an area is unreachable without it | Those areas are not covered |
| MFA method, captcha bypass | Choice | Critical if login is blocked | Login-protected areas not covered |
| Journeys to cover | Multi-choice from the scan | Optional | Top recommended journeys |
| Expected result of each journey | Confirm or edit | Critical, per journey | Tests for that journey are not written and the journey is listed as open |
| Test types and priority | Choice | Optional | The preset's types in default order |
| Extra browsers, OS versions, devices | Multi-choice with cost note | Optional | Preset default |
| Framework and language | Recommendation with trial results | Optional | The recommended option |
| CI tool and Jira (team languages are now asked upfront) | Choice | Optional | Inferred, otherwise the framework standard |
| Data sensitivity, data cleanup, third-party services | Choice | Optional | Safest assumption: high sensitivity, no data creation, no third-party use |
| Delivery setup (download or Git push, repository, branch, CI trigger, report format, email) | Choice and text | Optional | Download only, HTML report, account email |
| Consent to AI processing of customer code | Checkbox | Critical | Code is not read |
| Scenario review (Stage 2): critical-risk scenarios | Confirm, edit, or reject | Critical | Not written and listed as open |
| Scenario review (Stage 2): normal-risk scenarios | Bulk approve | Optional | Auto-approved and labeled Unreviewed |
| Missing test data | Text, secret, or file | Critical if it blocks a journey | The journey is not covered |

### 30.4 Timer rules

- **Optional questions:** 3 minutes from when the question is asked. **Critical questions:** a longer window of 15 minutes (Agreed), because they block whole areas.
- The countdown is shown. The user can answer, choose Use suggested, Skip (optional questions only), or Give me more time (one extension per question). The extension is needed so people who need more time can finish.
- Timers run on the server, not in the browser, so closing the page does not change them.
- While a question waits, the job keeps working on everything that does not depend on the answer. Questions are asked as early as possible and in batches, so waiting overlaps instead of adding up.
- **Optional and unanswered:** apply the stated default, log it, and continue.
- **Critical and unanswered:** do not write the tests that depend on the answer, and mark the question with the flag User not available. Complete all other work, then deliver the project with an Open questions and Not covered list.
- If the user is not on the page, a critical question triggers an email right away. Optional questions fall back to their defaults when the timer ends.

### 30.5 Guardrails

- **Question catalog.** The system chooses questions from an approved catalog and fills in parameters. Any AI-written wording is screened so it never exposes internals (the confidentiality rule) and never asks for more than needed.
- **Limit per run (Agreed, with a proposed safety ceiling):** no fixed small cap (Agreed). The product asks every question it needs so the output matches the customer's need, instead of assuming. A question is asked only when its answer changes the output and cannot be found from the scan, the repository, or documents. Related questions are combined, duplicates are not asked, and at most 3 questions are visible at once. A technical safety ceiling (Proposed: 40 per run) prevents runaway loops.
- **Secrets:** credentials are entered only in secret inputs. Open text boxes warn not to enter passwords and screen for obvious secrets.
- **Cost guard:** an answer that would expand scope (more roles, browsers, devices, or journeys) shows its cost impact and needs an explicit yes. The default is never to expand. A run never exceeds the cost cap of its preset.
- **Safe defaults:** defaults are a fallback only, used when a question times out or the usage limit is exhausted. Every default is the lowest-cost, least-destructive option, and every default applied is listed in the results.
- **Locking:** answers are locked once submitted, stored with timestamps, and listed in the results.
- **Unconfirmed expectations:** tests whose expected results were not confirmed are labeled Unconfirmed and are not counted as verified.

### 30.6 Results changes

The results page (Section 23.8 and 27.14) adds three lists:

- **Assumptions made:** every default that was applied, with its question.
- **Open questions:** unanswered critical questions and what each one blocked.
- **Not covered:** areas skipped or blocked.

Resume is included in version 1. See Section 30.13.

### 30.7 Building page: question card

Each card shows a plain-language question, a one-line reason, the options or input (with an Other box where useful), the suggested default marked, a Needed to continue badge for critical questions, a countdown ring with the time left, and the buttons Use suggested, Skip (optional only), and More time (once). Several cards can be pending, with critical ones first. The countdown is announced for screen readers and respects reduced motion.

### 30.8 Backend implications

The job engine must support: a dependency graph of work items so unblocked work continues while a question waits; a per-question state machine; server-side timers; a question catalog service with screening; an answer store with locking; email for critical questions; packaging of partial results; resume support (Proposed); and usage logging per question. These requirements feed the backend and infrastructure design.

### 30.9 Field dictionary: in-run question record

| Label | Field ID | Type and limit | Rule |
| --- | --- | --- | --- |
| Question ID | question\_id | Text, 36 | System |
| Kind | question\_kind | Enum: choice, multi\_choice, text, secret, file | System. Decides the control. |
| Question | question\_text | Text, 300 | System. Plain English. |
| Reason | reason\_text | Text, 300 | System. |
| Options | options | List, up to 10, each Text 100 | System. |
| Allow other | allow\_other | Boolean | System. |
| Default answer | default\_answer | Same type as the answer | System. Shown to the user. |
| Critical | is\_critical | Boolean | System. |
| Cost impact | cost\_impact | Text, 100 | System. Shown when the answer could expand scope. |
| Timer | timer\_seconds | Integer. Optional 180, critical 900 (Proposed) | System. |
| Extensions used | extensions\_used | Integer, 0 to 1 | System. |
| State | question\_state | Enum: asked, shown, answered, defaulted, expired, skipped | System. |
| Answer | answer\_value | Text 500, Secret 512, File 25 MB, or Enum list | User. Locked once submitted. |
| Answered at | answered\_at | Date-time | System. |

### 30.10 Acceptance criteria

1. A run starts with only the upfront fields for its category.
2. Every in-run question shows its reason, its default, and a timer.
3. An unanswered optional question applies its default and the run continues.
4. An unanswered critical question blocks only the dependent tests, and the run finishes everything else.
5. The results list assumptions, open questions, and areas not covered.
6. Closing the browser does not change timers or the job.
7. A user can extend a question's time once.
8. Credentials are never accepted in open text fields.
9. No answer can expand scope without showing its cost impact.
10. Tests with unconfirmed expectations are labeled and not counted as verified.

### 30.11 Open decisions

1. RESOLVED: the critical question wait window is 15 minutes.
2. RESOLVED: no fixed question cap. A safety ceiling applies (Section 30.5).
3. RESOLVED: Resume is included in version 1 (Section 30.13).
4. Stage 2 scenario review is now time-boxed. Confirm that unreviewed or unconfirmed expectations are labeled and not counted as verified.

### 30.12 Usage limits and primary-test-only mode (Status: Agreed in principle, numbers deferred with pricing)

- Every plan has a usage allowance. How it is measured is decided with pricing. The Summary screen shows the remaining allowance before the run, and the results page shows how much of it the run used.
- **Allowance covers the preset:** the full flow runs, with in-run questions.
- **Allowance exhausted at the start of a run:** before the run starts, the interface says that the maximum limit is exhausted and that only primary test cases will be written from the information already provided. No new in-run questions are asked in this mode. Everything else is listed under Not covered.
- **Allowance runs out during a run:** stop asking new questions and stop expanding scope. Finish the primary tests for confirmed journeys. List the rest under Not covered and Open questions. The user can resume once more allowance is available.
- **Primary test cases (Proposed definition):** basic flow and positive cases for the recommended journeys. Because no questions are asked in this mode, their expected results are unconfirmed and the tests are labeled Unconfirmed.
- The per-run cost cap in Section 30.5 still applies.
- **Future:** a run-time add-on that lets a user buy extra allowance for a run. Not in version 1.

| Label | Field ID | Type | Rule |
| --- | --- | --- | --- |
| Allowance remaining | usage\_allowance\_remaining | Integer | System. Units defined with pricing. |
| Used in this run | usage\_used\_in\_run | Integer | System. Shown on the results page. |
| Limit state | limit\_state | Enum: within\_limit, primary\_only, exhausted\_mid\_run | System. |

### 30.13 Resume (Status: Agreed, included in version 1)

- **When:** a run that ended Partially completed, with open critical questions or Not covered items, shows a Resume action on the results and history pages.
- **How:** the user answers the open questions through the same question cards, with the same timers. Only the missing parts are generated. Verified tests from earlier are not regenerated.
- **Result:** the deliverable is repackaged as a new version linked to the original. Earlier versions keep their own download and deletion rules.
- **Cost:** only the missing parts count against the allowance. If the allowance is exhausted, the primary-test-only rules in Section 30.12 apply.
- **Locks:** locked fields stay locked. Resume can answer only open questions. Any scope change needs a new project.
- **Window (Proposed):** available while the project's working state is retained, using the same retention as the deliverable: 7 days after download, or 30 days if never downloaded. After that, Resume is disabled with an explanation.
- **Limit (Proposed):** up to 2 resumes per project.
- **Secrets (Proposed security default):** credentials are not kept after a run ends. If a resume needs them, the user is asked again.
- **Retention:** working state (scan results, answers, partial outputs) is kept encrypted for the retention window only and deleted with the deliverable.

| Label | Field ID | Type | Rule |
| --- | --- | --- | --- |
| Parent project | parent\_project\_id | Text, 36 | System. Empty for the first run. |
| Version | version\_number | Integer | System. |
| Resume count | resume\_count | Integer, 0 to 2 | System. |

**Backend implications:** persistent job state with checkpoints, versioned results, idempotent resume, a retention job for working state, and usage accounting per version.

**Acceptance criteria**

1. Resume appears only for partial runs inside the retention window.
2. Only the missing parts are generated and counted.
3. A new linked version is created and earlier versions are untouched.
4. Locked fields cannot change on resume.
5. Credentials are not retained after the run and are asked again if needed.
6. After expiry, Resume is disabled and says why.

## 42. Presets, results page, and status glossary (extracted from the QA review)

### 42.5 Proposals in detail (Agreed in Section 44.4)

**Coverage presets (Proposed)**

| Preset | Journeys | Test types | Browsers or devices | Purpose |
| --- | --- | --- | --- | --- |
| Smoke | Up to 3 | Basic flow, positive | 1 browser, 1 OS version | Fast check |
| Standard | Up to 5 | Basic flow, positive, negative, boundary value | 1 browser, 1 OS version | Default |
| Thorough | Up to 10 | All types for the category | 2 browsers or 2 OS versions | Wide coverage |

Each preset has a cost cap and an estimate range, set with pricing. API, Database, and Backend presets use the same limits with their own test types.

**Results page layout (Proposed)**

1. **Result:** status, counts, allowance used, and support reference ID.
2. **What we delivered:** verified tests, unconfirmed tests, coverage by type, the download or pull request link, and how to run it.
3. **What needs your answer:** open questions, with the Resume button.
4. **What we assumed:** the assumptions.
5. **What we could not do:** areas not covered, more cases that could be automated, and tests that could not be verified, each with a reason.
6. **Issues found in your application:** findings.

**Status glossary (Proposed)**

- Project status (History): Building, Needs input, Ready, Downloaded, Expired, Failed, Stopped by you.
- Result: Completed, Partially completed, Failed (always with a reason), Stopped by you.
- Test label shown to users: Verified or Unconfirmed. Suspect, failed, and removed tests are internal and appear only through the lists in block 5.

## 44. Decisions on the QA findings, 9 December 2026 (Status: Agreed)

### 44.1 The delivered project (Agreed)

- The download is one zip file holding a **complete, ready-to-use automation project**. The customer can load it and run it **without writing any code**.
- **Contents:** framework configuration, test files, shared helpers, page objects or API clients, the CI pipeline file for the chosen CI, report configuration, a traceability file, a **README**, a **Quick setup guide**, an **env.sample** file, and run scripts for Windows, macOS, and Linux (Proposed).
- **env.sample** lists every environment variable the project needs, by name, with a plain-language note on what to enter and where to find it. It contains no invented values. It is the one allowed template under Section 34.1, because the project cannot run without it.
- **Quick setup guide**, in plain language and step by step: what to install (the runtime for the chosen language), how to copy env.sample to .env and fill it in, the one command or script that runs the project, where to find and how to read the report, and what to do when something fails.
- **README:** what the project is, a folder map, how to run part of the suite, how to add secrets in the customer's CI, and how results map to requirements.
- **Excluded:** evidence, logs, secrets, caches, and internal files.
- **Checks (Proposed):** env.sample and the code agree, so every variable the code uses is listed and every listed variable is used. The clean-room run (gate G9, Section 38.3) follows the Quick setup guide literally from the unpacked zip, which proves the guide works.

### 44.2 Run time (Agreed)

- The Absent-user mode (G-B) is dropped. Runs are built to finish in minutes.
- **Target:** a run completes within 30 minutes. A run that takes longer is a **defect to fix**, not something to explain to the user.
- A hard run-time cap (Proposed: 45 minutes) stops a stuck job so cost stays bounded.
- **Design consequence for the backend:** verification multiplies runs (3 repeat runs, break-it runs, a clean-room run, and repairs). Meeting 30 minutes therefore needs parallel execution and limits on suite size per preset. A preset that cannot fit the budget (most likely Thorough) needs either more parallel capacity, which costs more, or a larger budget. This is settled in the backend discussion.
- The 3-minute and 15-minute question windows stay. Other work continues in parallel while a question waits.

### 44.3 Unanswered critical questions (Agreed)

- A critical question stays open for **15 minutes**. If it is still unanswered, it is skipped and marked with the flag **User not available**. The run continues with everything that does not depend on it.
- No new result status is added. Flagged questions appear under What needs your answer, with the flag, and Resume remains available.

### 44.4 Approved as proposed

- **Production runs (G-D):** only read-only tests are written, meaning view and assert. No create, update, delete, or form submission. Anything that needs data creation is listed under Not covered.
- **Login attempts (G-E):** at most 2 failed attempts during scans and verification. Negative login tests use a dedicated made-up username, never a real account.
- **Team language (G-F):** asked upfront on the start page for every category.
- **Coverage presets (G-G):** Smoke up to 3 journeys, Standard up to 5, Thorough up to 10, as defined in Section 42.5.
- **Results page (G-I):** the six-block layout in Section 42.5.

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Team language | team\_language | Enum list: js\_ts, java, python, csharp, other | Yes, min 1 | Asked upfront for every category. Locked. The recommendation uses it. |

### 44.5 Private networks (settled in Section 67.1)

Private-network support follows Section 67.1. A custom runner is a later option.

### 44.6 Resolved
A run that ends with no tests is handled by the outcome rules in Section 63.4.


---

# SutQA specification: field dictionary

See 00-START-HERE.md first. Page and stage labels here are legacy names for question groups.

## 27. UI field dictionary (Status: Baseline, refine while building)

Every field on every page: its ID (used in the output JSON), data type, limit, whether it is required, and its rule. All limits are proposed defaults held in configuration so they can change without code changes. The same limits are enforced on the server, not only in the interface. Page and stage labels in this section are legacy names. Section 12.1 gives the final screen list, and Section 30.3 says which fields are asked upfront and which during the run.

### 27.1 Conventions

| Data type | Meaning |
| --- | --- |
| Text | Single line of text. Trimmed. Unicode allowed. HTML and scripts rejected. |
| Long text | Multi-line text with a character counter shown at 80% of the limit. |
| URL, Email | Validated format. URLs must be https, except http for staging or test with a warning. |
| Integer | Whole number within the stated range. |
| Boolean | Checkbox. |
| Enum | One choice from a fixed list. Enum list means several choices. |
| Secret | Write-only. Stored as a secure reference. Always shown masked. Never in the JSON, logs, or drafts in plain text. |
| File | Upload with allowed types and a size limit. Scanned for malware. Deleted when the project is deleted. |
| List | Repeating rows with a minimum and maximum number of rows. |
| Display | Filled by the system and read-only. |
| Date-time | Stored in UTC and shown in the user's time zone. |

Lock codes used below: **Locked** means it cannot be changed for this project run (Section 17). **Free** means editable until Start building. **System** means read-only.

Standard limits: name 100 characters, one-line description 280, note 500, long text 1,000 (rules and request bodies 20,000), URL 2,048, email 254, username 254, secret 512, host 253, file name 255. Field IDs use snake\_case.

### 27.2 Category (screen 1)

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Category | category | Enum: web, api, database, mobile, backend | Yes | Locked once the scan starts. Stored as a list so multi-select can be enabled later. |
| Project type | project\_type | Enum: new, existing | Hidden in v1 | Defaults to new. Existing-project flow is future development. |

### 27.3 Blocks shared by several categories

**Project block (all categories, start page)**

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Project name | project\_name | Text, 100 | Yes | Free. Suggested from the page title or system name. Shown in History. |
| Environment | environment | Enum: staging, test, production\_readonly | Yes | Locked. Database and Backend allow staging and test only. Production is read-only and never writes. |
| Authorization | authorization\_confirmed | Boolean | Yes | Locked. Stored with a timestamp. |
| Scan instruction | scan\_instruction | Long text, 1,000 | No | Free. Plain-language guidance for a rescan. Limited to the authorized domain. Initial scan plus 2 rescans. |
| Correction note | scan\_correction\_note | Text, 500 | No | Free. Why a detected value was changed. |
| Scan overrides | scan\_overrides | List: field\_id, new\_value, note | No | System-built from the user's edits to detected values. |

**Test accounts block (Web, API, Mobile)**

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Test accounts | test\_accounts | List, 1 to 10 rows | Yes | Locked. |
| Role | role\_name | Text, 50 | Yes | Per row. |
| Username | username | Text, 254 | Yes | Per row. |
| Password | password | Secret, 512 | Yes | Per row. A failed login can be corrected without a new project. |

**Domain block (all categories, asked during the run)**

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Product domain | product\_domain | Enum: ecommerce, banking, insurance, healthcare, logistics, saas, other | Yes | Scan suggests, user confirms. |
| Other domain | product\_domain\_other | Text, 100 | If other |  |
| Product in one line | product\_description | Text, 280 | Recommended | Most useful input for scenario quality. |
| Regulations | regulations | Enum list: pci\_dss, gdpr, hipaa, none, other | No | Default none. Changes tests and data handling. |

**Journeys block (Web, Mobile, asked during the run)**

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Journeys | journeys | List, 1 to 10 rows (3 to 5 recommended) | Yes | Locked after entry. |
| Journey name | journey\_name | Text, 100 | Yes | Per row. |
| Flow steps | flow\_steps | List, up to 12 steps, each Text 60 | Yes | Drafted by the system from the scan, editable. |
| Expected result | expected\_result | Text, 500 | Yes | Drafted by the system. Labeled: Suggested from the current app. |
| Expected result confirmed | expected\_result\_confirmed | Boolean | Yes, must be true | User must confirm every draft. |
| Priority rank | priority\_rank | Integer, 1 to 10, unique | Yes | Always set for new projects. Previous ranking suggested for a repeat project. |

**Safety block (all categories, asked during the run)**

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Data sensitivity | data\_sensitivity | Enum: low, medium, high | Yes | Locked. |
| Tests can create and clean up data | test\_data\_cleanup | Enum: yes, no, not\_sure | Yes | Locked. |
| Test data notes | test\_data\_notes | Text, 500 | No | Free. |
| Third-party services | third\_party\_services | Enum list: payment\_sandbox, email\_otp, sms\_otp, file\_upload, captcha, webhooks, other | No | Locked. |

### 27.4 Web (category = web)

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| App URL | web\_url | URL, 2,048 | Yes | Locked after the scan. Invalid or unreachable blocks the next page, with help text and limited retries. |
| App identity confirmed | app\_identity\_confirmed | Boolean | Yes | Asked after the first scan shows the app name, title, and summary. |
| Detected stack, pages, iframes | detected\_stack, page\_count, iframe\_count | Display | System | Shown as chips during the scan. |
| Login types | login\_types | Enum list: none, username\_password, sso, mfa | Yes | Locked. Scan pre-detects, user confirms. |
| SSO provider | sso\_provider | Text, 100 | If sso |  |
| MFA handling | mfa\_method | Enum: fixed\_otp, totp\_seed, disabled\_in\_staging, other | If mfa |  |
| MFA secret | mfa\_secret | Secret, 128 | If fixed\_otp or totp\_seed |  |
| Captcha bypass | captcha\_bypass | Enum: staging\_bypass, test\_key, none | If captcha found | Captcha cannot be automated. |
| Browsers | browsers | Enum list: chrome, firefox, safari, edge | Yes, min 1 | Locked. Each extra browser multiplies run time. |
| Framework | framework | Enum: playwright, cypress, selenium, webdriverio, other | Yes | Single. Locked after confirmation. |
| Language | language | Enum: typescript, javascript, java, python, csharp | Yes | Single. Locked after confirmation. |

Also uses: project block, test accounts block, domain block, journeys block, and safety block.

### 27.5 API (category = api)

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| API base URL | api\_base\_url | URL, 2,048 | Yes | Locked after the scan. |
| API style | api\_style | Enum: rest, graphql | Yes |  |
| API definition source | api\_definition\_source | Enum: openapi\_link, postman\_collection, file\_upload, none | Yes | Machine-readable definitions are read before anything is crawled. |
| Definition URL | api\_definition\_url | URL, 2,048 | If link |  |
| Definition file | api\_definition\_file | File, 10 MB, .json .yaml .yml | If upload |  |
| Auth types | auth\_types | Enum list: none, api\_key, bearer\_token, oauth2, basic | Yes | Locked. |
| API key name | api\_key\_name | Text, 100 | If api\_key |  |
| API key location | api\_key\_location | Enum: header, query | If api\_key |  |
| API key value | api\_key\_value | Secret, 512 | If api\_key |  |
| Token URL | oauth\_token\_url | URL, 2,048 | If oauth2 |  |
| Client ID | oauth\_client\_id | Text, 200 | If oauth2 |  |
| Client secret | oauth\_client\_secret | Secret, 512 | If oauth2 |  |
| Scopes | oauth\_scopes | Text, 500 | No |  |
| Token refresh | token\_refresh | Enum: automatic, manual, not\_applicable | Yes |  |
| Critical endpoints | critical\_endpoints | List, 1 to 200 rows | Yes | Locked after entry. |
| HTTP method | http\_method | Enum: get, post, put, patch, delete | Yes | Per row. |
| Path | path | Text, 300 | Yes | Per row. |
| Expected status | expected\_status | Integer, 100 to 599 | Yes | Per row. |
| Expected fields | expected\_fields | Text, 500 | No | Per row. |
| Max response time | max\_response\_ms | Integer, 50 to 60,000 | No | Per row. |
| Sample request | sample\_request | Long text, 20,000 (JSON) | No | Per row. |
| Priority rank | priority\_rank | Integer, unique | Yes | Per row. |
| Data dependencies | data\_dependencies | Text, 500 | No | For example create a customer, then an order. |
| Rate limit | rate\_limit\_rps | Integer, 1 to 1,000 | No | Requests per second. |
| Framework | framework | Enum: playwright\_api, rest\_assured, pytest\_requests, other | Yes | Single. Language follows the framework. |

Also uses: project block, test accounts block, domain block, and safety block.

### 27.6 Database (category = database)

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Database engine | db\_engine | Enum: postgresql, mysql, sql\_server, oracle, mongodb | Yes | Locked. |
| Connection method | db\_connection\_method | Enum: local\_runner, direct, schema\_only | Yes | Local runner keeps credentials off our cloud. |
| Host | db\_host | Text, 253 | If not schema\_only |  |
| Port | db\_port | Integer, 1 to 65,535 | If not schema\_only |  |
| Database name | db\_name | Text, 128 | If not schema\_only |  |
| Username | db\_username | Text, 128 | If not schema\_only |  |
| Password | db\_password | Secret, 512 | If not schema\_only |  |
| SSL mode | db\_ssl\_mode | Enum: require, verify\_full, disable | Yes | Default require. |
| Allowed schemas | db\_allowed\_schemas | List, up to 20, each Text 128 | No | Limits what is read. |
| Read-only account confirmed | db\_read\_only\_confirmed | Boolean | Yes | Must be true. Staging or test only. |
| Schema file | schema\_file | File, 5 MB, .sql .json | If schema\_only |  |
| Checks | db\_check\_types | Enum list: data\_integrity, schema\_migrations, stored\_procedures, business\_rules | Yes, min 1 | Locked. |
| Critical tables | critical\_tables | List, up to 100 rows | No | Rows: table\_name Text 128, table\_note Text 280. |
| Business rules | db\_business\_rules | List, up to 50 rows | No | Rows: rule\_text Text 500 in plain language, priority\_rank Integer. |
| Personal data masked | pii\_masked | Enum: masked, not\_masked, unknown | Yes | Locked. |
| Data volume | data\_volume | Enum: small, medium, large | Yes |  |
| Sample data | sample\_data\_file | File, 25 MB, .csv .json | No |  |
| Framework | framework | Enum: pytest\_sql, junit\_jdbc, great\_expectations, other | Yes | Single. Locked after confirmation. |

Also uses: project block (environment limited to staging and test), domain block, and safety block.

### 27.7 Mobile (category = mobile)

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Platforms | platforms | Enum list: android, ios | Yes, min 1 | Locked. |
| App source | app\_source | Enum: upload\_build, store\_link, test\_build\_link | Yes |  |
| App build | app\_build\_file | File, 500 MB, .apk .aab .ipa | If upload\_build |  |
| Store or build link | app\_link | URL, 2,048 | If a link source |  |
| Detected app framework, permissions | detected\_app\_framework, detected\_permissions | Display | System |  |
| Biometric login | biometric\_handling | Enum: disabled\_in\_test\_build, test\_bypass, not\_applicable | Yes |  |
| OTP handling | otp\_handling | Enum: fixed\_otp, test\_inbox, disabled | Yes |  |
| Push notifications | push\_handling | Enum: disabled\_in\_test\_build, test\_bypass, not\_applicable | Yes |  |
| Build signing note | build\_signing\_note | Text, 500 | No |  |
| Device type | device\_type | Enum: emulators, real\_devices | Yes | Locked. Real devices cost more. |
| OS versions | os\_versions | Enum list, up to 5 | Yes | Locked. Each extra version multiplies run time. |
| Device models | device\_models | List, up to 10, each Text 100 | No |  |
| Permissions mode | permissions\_mode | Enum: grant\_all, ask\_each\_time | Yes |  |
| Framework | framework | Enum: appium\_java, appium\_python, maestro, detox, other | Yes | Single. Locked after confirmation. |

Also uses: project block, test accounts block, domain block, journeys block, and safety block.

### 27.8 Backend data pipeline (category = backend)

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Upstream systems | upstream\_systems | List, 1 to 10 rows | Yes | Rows: system\_type Enum (database, file, api, queue, other), system\_name Text 100, connection\_note Text 300. |
| Downstream systems | downstream\_systems | List, 1 to 10 rows | Yes | Same row fields. |
| Trigger | pipeline\_trigger | Enum: schedule, event, manual, continuous | Yes |  |
| Schedule | pipeline\_schedule | Text, 100 | If schedule |  |
| Backend code repository | backend\_repo\_url | URL, 2,048 | No | Optional. Read-only access. |
| Automation repository | automation\_repo\_url | URL, 2,048 | No | Optional. Empty means a downloadable file. |
| Repository access token | repo\_access\_token | Secret, 512 | If a repository is given | Read-only. |
| Code processing consent | code\_processing\_consent | Boolean | If backend repository given | Customer code is processed by AI services. Legal review needed. |
| System access | system\_access | List, up to 10 rows | Yes | Rows: system\_ref (pick from list), username Text 254, secret Secret 512. |
| Read-only access confirmed | read\_only\_confirmed | Boolean | Yes | Must be true. Staging or test only. |
| Checks | pipeline\_checks | Enum list: completeness, transformation, validation\_rules, reconciliation, bad\_data\_handling, repeatability | Yes, min 1 | Locked. |
| Transformation rules | transformation\_rules | Long text, 20,000 | No | Plain words. |
| Mapping document | mapping\_document | File, 10 MB, .pdf .docx .xlsx .csv | No |  |
| Sample data | sample\_data\_file | File, 25 MB, .csv .json | No |  |
| Reconciliation keys | reconciliation\_keys | Text, 500 | No | For example order\_id. |
| Allowed run window | run\_window | Text, 100 | No |  |
| Latency target | latency\_target\_seconds | Integer, 1 to 86,400 | No |  |
| Personal data masked, data volume | pii\_masked, data\_volume | Enums as in Database | Yes |  |
| Framework | framework | Enum: pytest\_data\_checks, great\_expectations, junit, other | Yes | Single. Locked after confirmation. |

Also uses: project block (environment limited to staging and test), domain block, and safety block.

### 27.9 Team context question group (all categories, formerly Page 5)

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Languages the team knows | team\_languages | Enum list: js\_ts, java, python, csharp, other | Yes, min 1 | Free. Input to the recommendation. |
| CI tool | ci\_tool | Enum: github\_actions, jenkins, azure\_devops, gitlab\_ci, other, none | Yes | Free. One pipeline file is generated. |
| Jira for requirements | jira\_used | Boolean | Yes | Free. |

### 27.10 Scenario review question group (formerly Stage 2)

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Preset | coverage\_preset | Enum: smoke, standard, thorough, custom | Yes | Default standard. |
| Test types | test\_types | Enum list, options by category (below) | Yes, min 1 | Locked after Start building. |
| All warning acknowledged | all\_warning\_acknowledged | Boolean | If all selected | Warning shows test count, run time, and cost, and suggests a smaller set. |
| Test type priority | test\_type\_priority | Ordered list of the selected types | Yes | Always set. Top priorities finish first when time or credits run out. |
| Proposed scenarios | scenarios | List, system-generated, up to 300 shown | System | Rows below. |
| Scenario ID, title, type | scenario\_id, scenario\_title, scenario\_type | Text 20, Text 150, Enum | System |  |
| Risk level | risk\_level | Enum: critical, normal | System | Critical scenarios must each be reviewed. Normal ones can be approved in bulk. |
| Expected result | scenario\_expected\_result | Text, 500 | Yes | Editable. |
| Expected result origin | expected\_result\_origin | Enum: suggested\_from\_current\_app, confirmed\_by\_user | System | Suggested results must be confirmed. |
| Review status | review\_status | Enum: pending, approved, edited, rejected | Yes | All critical rows must leave pending. |
| Reviewer note | reviewer\_note | Text, 500 | No |  |
| Missing data | missing\_data | List, system-generated | System | Rows: item\_id Text 20, item\_description Text 300, provided\_value (Text 500, Secret, or File 25 MB), status Enum (needed, provided, skipped). |
| Estimate | estimated\_test\_count, estimated\_run\_minutes | Integer | System | Display. |

Test type options by category:

- Web: basic\_flow, positive, negative, boundary\_value, equivalence, edge, error\_handling, session, accessibility, cross\_browser.
- API: status\_codes, schema\_check, auth, negative, boundary\_value, rate\_limit, error\_handling, response\_time.
- Database: data\_integrity, constraints, migrations, procedures, business\_rules, duplicates, null\_handling.
- Mobile: basic\_flow, positive, negative, boundary\_value, edge, permissions, interrupts, orientation.
- Backend: completeness, transformation, validation, reconciliation, bad\_data, repeatability, late\_data.

### 27.11 Delivery setup question group (formerly Stage 3)

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Delivery method | delivery\_method | Enum: download, git\_push | Yes | Default download. A repository is optional. |
| Repository URL | repo\_url | URL, 2,048 | If git\_push | For Backend, prefilled from automation\_repo\_url. |
| Provider | repo\_provider | Enum: github, gitlab, bitbucket, azure\_devops | If git\_push | Detected from the URL. |
| Repository access | repo\_access | Secret, 512, or app installation | If git\_push | Write access requested only after the user chooses to push. |
| Repository classification | repo\_classification | Display: automation, mixed, development, empty, unknown, plus evidence | System | Section 21. |
| Destination | push\_destination | Enum: this\_repo\_new\_branch, new\_repo, download\_only | If git\_push | Asked when the classification is not a clear automation repository. |
| Branch name | branch\_name | Text, 100, letters digits dash underscore slash | If git\_push | Suggested by the system. |
| Folder | folder\_name | Text, 100 | If existing repo | Never changes existing files. |
| CI trigger | ci\_trigger | Enum: on\_pull\_request, nightly, manual | Yes | Free. |
| Run time budget | run\_time\_budget\_minutes | Integer, 1 to 240 | Yes | Locked. Caps run cost. |
| Report format | report\_formats | Enum list: html, allure, junit\_xml | Yes, min 1 | Free. |
| Coding conventions | coding\_conventions | Long text, 1,000, or File 1 MB | No | Free. |
| Notification email | notification\_email | Email, 254 | Yes | Defaults to the account email. |

### 27.12 Summary

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| All earlier answers | summary\_sections | Display, credentials masked | System | Free-edit fields have an Edit link. Cost-critical fields are read-only. |
| Snapshot ID | snapshot\_id | Text, 36 | System | Created on Start building. Immutable. |
| Estimate | estimated\_test\_count, estimated\_run\_minutes | Integer | System | Credit cost added later. |
| Authorization | consent\_authorization | Boolean | Yes | Must be true. |
| Credential use | consent\_credentials\_use | Boolean | Yes | Logins may be used on the stated environment. |
| AI processing | consent\_ai\_processing | Boolean | If a code repository is given | Wording needs legal review. |
| Email me when ready | notify\_by\_email | Boolean | No | Default true. |

### 27.13 Building and Needs input

| Label | Field ID | Type and limit | Required | Rule |
| --- | --- | --- | --- | --- |
| Stage status | stage\_status | Enum: pending, running, done, needs\_input, failed, skipped | System | One per stage, shown as a ring that becomes a green tick. |
| Stage ETA, total ETA | stage\_eta\_minutes, total\_eta\_minutes | Integer | System | Estimate range. Values defined after the infrastructure decisions. |
| Support reference ID | support\_reference\_id | Text, 12 | System | Shown on any error. |
| Cancel confirmed | cancel\_confirmed | Boolean | On cancel | Confirmation dialog. |
| Reason | needs\_input\_reason | Text, 300 | System | Plain English. |
| Input kind | input\_kind | Enum: text, otp, file, choice | System | Decides the control shown. |
| Provided value | input\_value | Text 512, Secret 512, File, or Enum | Yes | Resumes the job when submitted. |

### 27.14 Results

| Label | Field ID | Type and limit | Rule |
| --- | --- | --- | --- |
| Final status | final\_status | Enum: completed, partially\_completed, failed | Definitions in Section 23.8. |
| Stages | stages | List: stage\_name Text 60, status Enum, duration\_seconds Integer | Time per stage. |
| Errors, warnings | errors, warnings | List: message Text 200, code Text 12 | Plain English with codes. |
| Tests generated, verified passing | tests\_generated, tests\_verified\_passing | Integer |  |
| Coverage by type | coverage\_by\_type | List: test\_type Enum, count Integer |  |
| Not covered | not\_covered | List: item Text 200, reason Enum (skipped\_by\_user, blocked, unverified, failed) |  |
| Download link | download\_url | URL, signed and expiring | Expires 7 days after download, or 30 days if never downloaded. |
| Pull request link | pr\_url | URL | If Git push. |
| Evidence report | evidence\_report\_url | URL |  |
| Support reference ID | support\_reference\_id | Text, 12 |  |
| Credits used | credits\_used | Integer | Future. |

### 27.15 History

| Label | Field ID | Type and limit | Rule |
| --- | --- | --- | --- |
| Project | project\_id, project\_name | Text 36, Text 100 |  |
| Project type | category | Enum |  |
| Created | created\_at | Date-time | UTC, shown in the user's time zone. |
| Status | status | Enum: building, needs\_input, ready, downloaded, expired, failed, partially\_completed, cancelled |  |
| Download count | download\_count | Integer |  |
| Tests generated | tests\_generated | Integer |  |
| Time taken | duration\_seconds | Integer |  |
| Expires | expires\_at | Date-time | After expiry the row is read-only with no download. |


---

# SutQA specification: backend and verification

See 00-START-HERE.md first. Where files disagree, 00-START-HERE.md wins.

## 32. Backend design: test execution and authenticity verification (Status: Agreed in principle, details Proposed)

### 32.1 Scope of version 1

- Version 1 delivers a complete project setup. Before delivery, the product **executes the tests it wrote** and verifies them.
- It is **verification only**. The product does not run tests on a schedule or as an ongoing service. The customer runs the delivered tests in their own CI.
- An ongoing test service is a possible future product and a separate decision.

### 32.2 What verified means

A test is only called verified when it passes every gate below. The goal is evidence, not a claim of perfection.

| Gate | What it checks | How | What it catches |
| --- | --- | --- | --- |
| G1 Static checks | The test is real code with real checks | Automated code analysis | Empty tests, tests with no assertion, always-true checks, placeholders, skipped tests, mocks of the application under test, swallowed errors, sleep-only tests |
| G2 Traceability | The test links to something the user confirmed | Match each test to a confirmed journey, expected result, business rule, API definition, or pipeline check | Tests that match no requirement, and requirements with no test |
| G3 Real execution | The test ran against the real target | Run in an isolated environment and save evidence (logs, traffic, screenshots, response snapshots, query results) | Tests that never touched the real system |
| G4 Repeat runs | The result is stable | 3 consecutive passing runs (Proposed) | Flaky tests |
| G5 Break-it check | The test can actually fail | Deliberately change the expected value or the behavior and confirm the test fails | Tests that pass no matter what |
| G6 Data check | Only provided or confirmed data was used | Compare data used against the intake, answers, and uploaded files | Invented data |
| G7 Independent review | A second opinion on accuracy | A separate AI reviewer that did not write the test compares it with the requirement. Labeled AI review and given lower weight than G1 to G6. | Subtle mismatches the other gates miss |

### 32.3 Test statuses

| Status | Meaning |
| --- | --- |
| verified | Passed all gates. |
| unconfirmed | Passed execution, but the expected result was not confirmed by the user (Section 30.5). Not counted as verified. |
| suspect | Failed a static, break-it, or data gate. Delivered only if clearly labeled, otherwise removed. |
| failed | Failed execution after repeat runs. Delivered only with the reason, or removed. |
| removed | Dropped by the product. Listed with the reason in the report. |

The results page shows counts per status, the reasons, and a link to the traceability matrix and the evidence.

### 32.4 Traceability matrix

| Label | Field ID | Type | Rule |
| --- | --- | --- | --- |
| Requirement | requirement\_id | Text, 36 | System. |
| Source | requirement\_source | Enum: journey\_expected\_result, business\_rule, api\_definition, db\_rule, pipeline\_check | System. |
| Scenario | scenario\_id | Text, 20 | System. |
| Test | test\_id | Text, 36 | System. |
| Evidence | evidence\_ids | List of Text 36 | System. |
| Gate results | gate\_results | List: gate Enum (g1 to g7), result Enum (pass, fail, not\_run), note Text 200 | System. |
| Test status | test\_status | Enum: verified, unconfirmed, suspect, failed, removed | System. |

### 32.5 Execution environment requirements

- Every run executes in an isolated environment, separate per tenant and per run, with limits on time, memory, and network.
- Credentials are injected at run time and removed afterwards. They never appear in code, logs, or evidence.
- Network access is limited to the authorized target. Production is never written to.
- The environment respects the user's answers about test data creation and cleanup.
- Evidence is stored encrypted, immutable, and under the same retention as the deliverable.
- Where the target is on a private network, the routing in Section 67.1 applies.

### 32.6 Separation of duties

The verification pipeline is independent from test generation. Deterministic gates (G1 to G6) run first and are not influenced by the generator. The AI reviewer (G7) is a second opinion only. Gate results and evidence cannot be edited after they are written.

### 32.7 Cost and time

Each test runs several times (3 consecutive runs plus break-it runs), so verification is the largest compute cost of a run. The estimate shown before the run must include it. Per-run cost caps and the run-time budget still apply. Proposed: the break-it check runs on all critical tests and on a sample of the others.

### 32.8 What this can and cannot prove

- **It can show** that a test is real code, ran against the real system, passes repeatedly, fails when the behavior is broken, traces to a requirement the user confirmed, and used only provided data.
- **It cannot prove** that the confirmed requirement itself is right, or that business logic beyond what the user confirmed is covered. A test can also pass while the application has a bug the user never described.
- Reports use evidence-based wording and never claim 100 percent correctness.
- If a failure comes from an unstable environment rather than the test, the test is marked unverified with that reason.

### 32.9 First outline of backend components

Job engine (work graph, question timers, partial completion), scan service, question service, generation service (framework from fixed templates, tests), execution service (isolated runners), verification pipeline (gates G1 to G7), packaging service, tenant-isolated storage, secrets vault, notification service, usage metering, and logging and monitoring. Detailed design is the next step.

### 32.10 Open decisions

1. RESOLVED: see Section 67.1.
2. Break-it check scope: all tests, or critical plus a sample.
3. Number of consecutive passing runs (3 proposed).
4. Whether the AI reviewer (G7) is included in version 1.
5. How unstable environments are reported.

## 34. Real data only, execution without AI, and AI agent principles (Status: Agreed in principle, details Proposed)

### 34.1 Real data only (Agreed)

**Principle:** nothing the customer receives may contain sample, fake, placeholder, or scaffold content. Customer trust matters more than the number of tests. When real data is missing, the test is not written and the gap is listed.

1. Every value used in a test has a recorded origin: **provided** (entered or uploaded by the user), **observed** (read from the customer's real application without changing it), or **rule-generated** (created by a rule the user confirmed, for example a unique suffix added to an email so a new record does not collide).
2. A value with no recorded origin is not allowed. The test is not written, and the item appears under Open questions or Not covered.
3. The delivered project contains no example tests, placeholder files, TODO markers, or demo data. Framework templates may supply real working structure (configuration, utilities, reporting), but every file must be used by the project. Example tests that come with framework templates are removed. The one allowed template is the env.sample file (Section 44.1).
4. Gate G6 in Section 32.2 becomes stricter: a test fails the gate if any value has no recorded origin.
5. The results show how many tests were not written because real data was missing.
6. Fewer real tests are preferred over more uncertain ones.
7. Tests that create records use rule-generated data tagged with a product marker (Section 36.1).

**Renames that supersede Section 27:** Sample data becomes Real data you provide (sample\_data\_file becomes provided\_data\_file). Sample request becomes Real request example (sample\_request becomes provided\_request).

| Label | Field ID | Type | Rule |
| --- | --- | --- | --- |
| Data origin | data\_origin | Enum: provided, observed, rule\_generated | System. Recorded for every value a test uses. |
| Not written, data missing | tests\_not\_written\_missing\_data | Integer | System. Shown on the results page. |

### 34.2 Execution without AI (Agreed in principle)

| Step | Done by | AI used |
| --- | --- | --- |
| 1. Write tests | AI test writer | Yes |
| 2. Static checks (G1) | Code | No |
| 3. Execute tests | Test runner in the execution environment | No |
| 4. Repeat runs and break-it runs (G4, G5) | Test runner | No |
| 5. Review results and judge whether tests are real (G7) | AI result reviewer | Yes |
| 6. Analyze failures and classify the cause | AI failure analyst | Yes |
| 7. Repair tests that are at fault, then return to step 2 (capped) | AI test repairer | Yes |
| 8. Package and report | Code and AI report writer | Mixed |

**Rules**

- No AI runs inside the execution step. Execution is deterministic and repeatable, and cheaper.
- AI judgments must be backed by deterministic evidence. An AI verdict alone never marks a test verified.
- Repair loops are capped by retries, time, and usage.

**Execution environment**

- Built into the product. One short-lived isolated container per run, holding the framework runtime, browsers or clients, and dependencies.
- Network access only to the authorized target. Credentials injected at run time and removed afterwards. Limits on time and memory. Destroyed after the run. Evidence collected and stored encrypted.
- **Hidden from the end user.** The user sees only stage progress and the final results (confidentiality rule).
- **Private networks:** the routing in Section 67.1 applies.
- Platform note (Proposed): Android emulators need hardware virtualization, and iOS tests need Apple hardware running macOS, so iOS execution is expensive and may come later.

### 34.3 AI agent principles (Agreed)

- **One agent, one task.** Each agent has its own instructions, defined input and output format, model, logs, and tests. Agents share no memory.
- **Independent and swappable.** Any agent's model can change without touching the others.
- **AI only where judgment or language is needed.** Anything that can be a fixed rule is plain code, which is cheaper, faster, and repeatable.
- **The agent that writes a test never judges it.**
- Each agent output is validated against its format before the next step. Invalid output triggers a limited retry.
- Nothing about agents, models, or tools is shown to end users.
- Every agent call is logged with its project ID and usage.

**Draft roster (Proposed, to settle in the backend discussion)**

| # | Agent | Single task |
| --- | --- | --- |
| A1 | Journey finder | Turn scan data into candidate journeys and a domain guess. |
| A2 | Question writer | Pick questions from the approved catalog and fill in the app's specifics. |
| A3 | Requirement structurer | Turn confirmed answers and uploaded documents into structured, traceable requirements. |
| A4 | Scenario designer | Propose scenarios per journey and test type. |
| A5 | Test writer (one per category: web, API, database, mobile, backend) | Write tests for approved scenarios using real data only. |
| A6 | Code analyst (Backend category only) | Read the customer's backend code to extract transformation logic. |
| A7 | Result reviewer | Judge from evidence whether executed tests are real and match the requirement. |
| A8 | Failure analyst | Classify each failure as test fault, application defect, environment, or data. |
| A9 | Test repairer | Fix tests the analyst marks as test faults. |
| A10 | Report writer | Write the plain-English results, assumptions, open questions, and not-covered reasons. |
| A11 | Output screener | Check questions, messages, and reports so they never reveal internals or ask for secrets in open text. |

That is 11 AI roles, or 15 agents when the test writer is counted per category.

**Plain code services (no AI), about 18:** input and URL validation, crawler and detectors, repository classifier, framework scoring from trial results, secrets vault, test runner, static checks (G1), traceability matcher (G2), repeat-run controller (G4), break-it runner (G5), data origin check (G6), packager, Git push, notifications, timers, usage metering, storage, and logging.

### 34.4 Open decisions

1. RESOLVED: see Section 67.1.
2. RESOLVED in Section 36.1: marker-tagged test records.
3. Whether iOS execution is deferred.
4. Approval of the agent roster.

## 36. Test records, execution location, job scheduler, and the code-unit loop (Status: Agreed in principle, details Proposed)

This section resolves the open decisions about test records and execution location in Sections 32.10 and 34.4.

### 36.1 Product-tagged test records (Agreed)

- Records created by tests use clearly labeled test values together with a product marker, for example John Doe plus the marker. The marker is the product initials plus a short run ID (format Proposed: name, then INITIALS-runID), so every record the product creates is easy to identify and to trace to its run.
- Data origin is rule\_generated (Section 34.1). The marker is configurable because the product initials are not chosen yet (branding is pending).
- The Summary screen shows a notice that records created by tests are tagged. A question is asked during the run only when the application's own validation rejects the marker (for example length or allowed characters), and the format is then adapted within those limits.
- Emails: use the customer's test mailbox or domain when provided. Otherwise use a reserved test domain so no real person receives mail. If the application verifies an email, this becomes a critical question.
- Cleanup: tagged records are removed after the run when the user allowed cleanup. The marker is also how customers filter the records.
- Never created in production.
- These are openly labeled test records, never passed off as real customer data, which keeps them consistent with the real-data policy.

### 36.2 Where tests execute (settled in Section 67.1)
Routing is decided per project: our own execution environment when the target is reachable or allows our fixed IP address, and the customer's GitHub self-hosted runner for private targets. See Section 67.1 and Section 56.2.

### 36.3 Job scheduler (Agreed)

The job scheduler orchestrates all work. It is driven by events, not only by the clock.

- Triggers each AI agent when its inputs are ready and passes only the data that agent needs. Secrets never go to AI agents, only references to them.
- Keeps a queue of work items with dependencies, priorities (critical first), and parallel workers.
- Applies per-agent limits: timeouts, retries with back-off, rate limits per AI provider, and usage and cost caps.
- Validates each agent's output against its format before the next step.
- Runs question timers and releases dependent work when a question is answered or defaulted.
- Handles failures: retries, a holding queue for work that cannot complete, and packaging of partial results.
- Saves checkpoints so a job survives restarts and supports Resume.
- Logs every trigger with project ID, agent, input size, output status, and usage.
- Triggers: event-driven (inputs ready), timers (question windows), and schedules for housekeeping (retention, expiry reminders, cleanup).

### 36.4 Code-unit loop: generate, verify, fix (Agreed in principle)

Every piece of code is generated as a small unit and verified immediately, so problems are caught where they start.

1. **Write** the unit (test writer, A5).
2. **Static checks** (code, no AI).
3. **Alignment check** against the confirmed requirement (new agent A12, never the writer).
4. **Execute** (no AI).
5. **Result review and failure analysis** (A7 and A8).
6. **Repair** if off track (A9), then repeat from step 2.
7. **Mark** the unit verified or blocked.

Rules:

- Units run in parallel, so other units continue while one is being fixed.
- Off track is detected first by fixed drift checks: no link to a requirement, scope outside the approved scenarios, missing data origin, a drop in the number of assertions, forbidden patterns, or files outside the agreed structure. A12 then judges meaning.
- **Repair rules (Proposed, important):** the repairer may not change a confirmed expected result, delete or weaken assertions, add skips or fixed waits, or change data to make a test pass. A code check compares assertions before and after every repair.
- **Bounded:** up to 3 repair attempts per unit (Proposed), plus time and usage caps per unit and per run. A unit that cannot be fixed is marked blocked, the work continues, and the unit appears under Not covered with the reason. Without bounds, one stubborn failure could consume the whole budget.
- **Real defects are kept:** if the failure analyst finds that the test is right and the application is wrong, the test is kept and reported as a finding. It is not repaired to pass.
- **Suite-level check (gate G8, Proposed):** after units pass individually, the full suite runs once in random order to catch tests that depend on each other or collide on data.
- Every code piece carries metadata: requirement ID, scenario ID, data origins, agent version, and attempt count.

### 36.5 Roster update

Adds A12 Code alignment checker, which compares each code unit with its confirmed requirement before it runs. The roster is now 12 AI roles, or 16 agents when the test writer is counted per category. New plain code services: job scheduler, drift checker, assertion comparator, and suite runner.

### 36.6 Open decisions

1. RESOLVED: 3 attempts, then the unit is skipped (Section 38.1).
2. RESOLVED: see Section 67.1.
3. RESOLVED for now: the marker is SutQA, configurable (Section 38.4).
4. Evidence handling for AI review when data sensitivity is high.

## 38. Repair limit, per-agent environments, final package verification, and test record marker (Status: Agreed in principle, details Proposed)

### 38.1 Repair limit and the Not automated yet list (Agreed)

- Each code unit gets up to **3 repair attempts**. If it still cannot be fixed, the unit is skipped. The working units are kept and delivered, and the run continues.
- The results page lists the skipped cases by **title only**, under the heading **More cases that could be automated**, with a plain message that these are not supported in this version and are planned for future versions. No code, no technical detail, and no mention of agents or internals.
- Internally, the failure reason and attempt history are logged so the product can be improved. The user sees only the title.
- Cases are kept in separate lists by reason, so users are not misled:

| Reason | Meaning | Shown to the user as |
| --- | --- | --- |
| product\_limit | The product could not automate it yet | More cases that could be automated |
| missing\_data | Real data was not provided | Open questions |
| blocked\_area | The area could not be reached | Not covered |
| app\_defect\_found | The test is right and the application is wrong | Findings |
| environment | The environment was unstable | Not verified, with the reason |

- A run with any skipped case ends as Partially completed (Section 23.8).
- Decided: there is no checkbox to share skipped titles. The product decides which cases to skip by its own rules.

| Label | Field ID | Type and limit | Rule |
| --- | --- | --- | --- |
| Not automated titles | not\_automated\_cases | List: title Text 150, reason Enum (product\_limit, missing\_data, blocked\_area, app\_defect\_found, environment) | System. Shown on the results page. |
| Share skipped titles | share\_skipped\_titles | Boolean | Optional. Default false. |

### 38.2 Individual environments per agent task (Agreed in principle)

- Each agent task gets its own isolated workspace and its own container from a shared base image. The agent runs unit tests on its own work there.
- Agents cannot write into each other's workspaces. Only the assembler (Section 38.3) merges their outputs.
- To control cost and time: a warm pool of ready containers, copy-on-write copies of the base image, and automatic destruction after the task.

### 38.3 Final package: assembly, de-duplication, and verification at ready (Agreed)

The product says a project is ready only after all of these steps pass, in this order:

1. **Assemble.** The assembler merges the outputs of all tasks into one project.
2. **De-duplicate and audit.** Nothing duplicated or unused may remain (rules below).
3. **Clean-room run.** The packaged project is unpacked in a fresh environment, its dependencies are installed from scratch, and the full suite runs once with no AI. This proves it works as delivered and does not depend on our workspaces.
4. **Final verification.** Gate results (G1 to G8, plus G9 and G10 below) are aggregated and the AI result reviewer (A7) judges the results from evidence.
5. **Declare status.** Completed, Partially completed, or Failed (Section 23.8).

| Gate | Check |
| --- | --- |
| G9 Clean-room run (Proposed) | The unpacked package installs and the full suite runs in a fresh environment. |
| G10 No duplicates, nothing unused (Agreed) | Nothing duplicated or unused in the final package. |

**De-duplication rules**

| Item | How detected | Action |
| --- | --- | --- |
| Tests | Same requirement, steps, assertions, and data after normalizing the code | Merge into one. If only the data differs, merge into one data-driven test. Never drop a test that covers a distinct requirement. |
| Similar tests that look different | Flagged by code similarity, then judged by a separate AI duplicate judge (A13) | Merge or keep, with the reason recorded. |
| Helper functions, page objects, utilities | Normalized code comparison | Extract once into a shared module. |
| Dependencies | One manifest and one lock file | One version per package. No unused packages. |
| Files and folders | Content hash and reference check | Remove exact duplicates, empty folders, and unreferenced files. |
| Configuration | One configuration per purpose | Keep one. |
| Evidence, logs, temporary files, caches, credentials, and tool folders | Exclusion list | Never included. |

After de-duplication the traceability matrix is checked again: no requirement may lose its test. The test counts shown to the user are the final counts after de-duplication.

**Roster update:** A13 Duplicate judge (one task: judge whether two tests that look different check the same thing). The roster is now 13 AI roles, or 17 agents with per-category test writers. New plain code services: assembler and de-duplicator, package auditor, and clean-room runner.

### 38.4 Test record marker (Agreed for now)

- The marker is **SutQA**, for example John Doe SutQA-7F3K (name, product marker, short run ID).
- It is configurable, so the product name can change later.
- The marker used is stored with each run. After a rename, older records stay identifiable and can still be cleaned up.
- If a field's own limits are too tight (for example a short maximum length), the run ID is shortened and the format adapted within those limits.

### 38.5 Open decisions

1. RESOLVED: one clean-room run per project. If it fails, the failing items go through the repair loop and only those are re-run in the same clean room (Proposed).
2. RESOLVED: A13 is included in version 1.
3. RESOLVED: no checkbox. The product decides internally (Section 40.1).

## 40. Internal improvement data, decision models, and the backend agenda (Status: Agreed in principle, details Proposed)

### 40.1 Skipped-case data (Agreed)

- There is **no user checkbox** for sharing skipped-case titles. The field share\_skipped\_titles in Section 38.1 is removed.
- The product decides internally what is recorded for improvement.
- **Proposed policy:** record only the reason category, test type, framework, counts, and a failure signature, with no customer-specific content. Titles, code, and data are customer property and are not shared outside the project unless the customer's contract allows it (legal review, see 00-START-HERE Section 0.8, item 4).
- A decision model or fixed rules choose what is recorded and what is removed. Whether the customer has given permission is decided by the contract terms, never by an AI.

### 40.2 Decision models (to evaluate)

- **Jev by TypeSafe AI** is a decision model for software. As publicly described, it takes a state and returns typed answers (choice, score, or yes/no) with probabilities. Its makers' claims about speed, cost, and reliability have not been verified by us.
- Possible uses here: classifying failures, choosing what to remove from internal records, routing questions, flagging duplicate candidates, and similar small typed decisions.
- Because the principle is one agent, one task, and swappable models, each AI role may use a general language model, a decision model, or fixed rules, and the choice can change without touching other agents.
- **Evaluation criteria:** accuracy on a labeled set of our own decisions, cost, speed, how customer data is processed and retained, availability, lock-in, and a fallback option.

## 47. Backend design: principles, structure, and technology (Status: Baseline)

This part of the document describes the backend that serves the UI in Sections 12, 27, and 30. It follows the folder structure and the agent roles the product owner approved. Where an earlier section already decided something, this part refers to it and does not repeat it. Items marked Proposed need approval.

### 47.1 Principles (Agreed)

1. **Separation.** The backend is split into clear areas: intake, core, discovery, agents, intelligence, models, and observability, plus one shared contracts folder.
2. **Plain code first.** AI is used only where judgment or language is needed (Section 34.3 and the AI dependency map in Section 53.1).
3. **The supervisor is plain code,** a state machine. An AI helps only with ambiguous cases.
4. **Agents are role-based** (supervisor, planner, worker, executor, reviewer). They never touch databases, files, or the network directly. They use tools that core provides, and those tools are logged and limited.
5. **One model gateway.** Every model call, to a provider, an open-weight model, a decision model, or our own model, goes through it.
6. **Intelligence only advises.** Locks, caps, consent rules, and limits are enforced in plain code.
7. **Everything is tenant-scoped, tagged with a run ID, logged, and safe to repeat.**
8. **Smooth interaction:** one message shape everywhere, asynchronous calls, and progress events that feed the stage rings in the UI.

### 47.2 Areas and dependency rules

| Area | Folder | Purpose | May call | Must not |
| --- | --- | --- | --- | --- |
| Contracts | contracts | Shared data formats, events, error codes, generated from Section 27 | Nothing | Contain logic |
| Intake | intake | Collect and validate data from the UI, drafts, consents, snapshots, answers | contracts, core (jobs), discovery (target check) | Call agents or models |
| Core | core | All non-AI functionality: jobs, state, timers, execution, verification, packaging, delivery, metering, security | contracts, discovery, agents (through the runtime), models (through the gateway for its own AI helpers) | Contain agent prompts |
| Discovery | discovery | Scan, crawl, ingest structured inputs, question triggers, framework scoring | contracts | Call agents directly. It returns results to core |
| Agents | agents | Role-based AI workers and reviewers | contracts, tools provided by core, models (gateway) | Touch databases, files, or the network directly, or import other areas' internals |
| Intelligence | intelligence | Internal decision engine and learning | contracts, the trace store | Execute work or change locks, caps, or consents |
| Models | models | Gateway: routing, fallback, cost caps, redaction, logging, shadow tests | Providers and hosted models | Contain business logic |
| Observability | observability | Logs, traces, metrics, error code to cause to fix lookup | Nothing | Contain business logic |

Imports between areas are allowed only through contracts and public interfaces. A lint rule enforces this and keeps Cursor-written code from tangling the areas.

### 47.3 Message envelope

Every command and event uses the same envelope.

| Field | Type | Meaning |
| --- | --- | --- |
| message\_id | Text, 36 | Unique ID. Used to make repeats safe. |
| correlation\_id | Text, 36 | Links related messages. |
| tenant\_id, project\_id, run\_id | Text, 36 | Always present, so everything can be traced and isolated. |
| type | Text, 60 | For example question.asked or unit.verified. |
| version | Integer | Contract version. |
| created\_at | Date-time | UTC. |
| payload | Object | Defined per type in contracts. |
| usage | Object, optional | Tokens, compute seconds, cost units. |
| evidence\_refs | List of Text 36, optional | Links to stored evidence. |

### 47.4 Technology (Proposed, to confirm in the infrastructure session)

| Concern | Proposal | Why |
| --- | --- | --- |
| Main language | TypeScript across the API, job engine, agent runtime, and scanners | One language suits a Cursor-assisted team, and Playwright is a first-class TypeScript tool. |
| Offline learning | Python, kept in an isolated job | Only needed after the 6-month review. |
| Database | PostgreSQL with row-level security | Strong tenant isolation and flexible JSON storage. |
| Job engine | A durable queue with state in PostgreSQL, behind an interface | Simple to run. The interface lets a workflow engine such as Temporal replace it later if timers and checkpoints outgrow it. |
| Artifacts and evidence | S3-compatible object storage, encrypted | Large files and retention rules. |
| Secrets | A managed secret manager or Vault | Credentials stay as references. |
| Test execution | Rootless Podman containers on our own Linux machine (Section 65.4) | The code being run is generated, so it must be isolated. |
| API style | REST for commands, server-sent events for progress, JSON schemas from Section 27 | Matches the UI contract. |
| Observability | OpenTelemetry traces and structured logs | One standard across all areas. |
| Cloud provider and regions | Open (infrastructure session) | Depends on cost, data residency, and GPU access. |

## 48. Module specifications

### 48.1 contracts

- JSON schemas for every field group in Section 27, one set per category plus a shared envelope (Section 47.3).
- Event and command definitions, error codes (Section 23.7), and the message catalog keys.
- Versioned. Breaking changes need a new version and a migration note.
- Generated from Section 27 so the UI and the backend cannot drift apart.

### 48.2 intake: data collected from the UI

| Component | Responsibility | UI link |
| --- | --- | --- |
| Draft service | Autosave the start page, resume a draft, encrypt drafts, delete them after a set period (value open), keep secrets as references | Start details |
| Form definition service | Serve versioned form definitions per category, show-if rules, field IDs from Section 27 | Category and Start details |
| Input validator | Enforce the types and limits of Section 27 on the server and return plain-English messages | Every field |
| Target check | Normalize the URL, block private ranges, check reachability, start the identity check through discovery | App URL, scan panel |
| Consent recorder | Store authorization, credential use, and AI processing consents with timestamp, text version, and session | Start details, Summary |
| Edit policy | Field-level policy: Locked, Free, or System (Section 17) | All fields |
| Snapshot service | On Start, create the immutable versioned snapshot | Summary |
| Start service | Idempotent start (a double click cannot start two runs), reserve allowance, create the run | Start building |
| Answer store | Receive in-run answers, lock once submitted, store with timestamps and origin | Question cards |
| Clone service | Create a new project from an earlier snapshot, without secrets | History |

### 48.3 core: non-AI functionality

| Component | Responsibility | UI link |
| --- | --- | --- |
| jobs | Job engine: queue, work graph, parallel workers, priorities (critical first), retries with back-off, checkpoints, cancel, Resume, caps on retries, time, and usage | Building, Results |
| timers | Server-side question windows (3 and 15 minutes, one extension), expiry, the User not available flag, retention and reminder schedules | Question cards |
| state | State machines for project, run, work item, question, and test unit (Section 51) | Stage rings, History |
| execution | Per-task workspaces, base images, test runners with no AI, repeat runs, break-it runs, the clean-room run, the bridge to customer GitHub runners (Section 67.1) | Building (hidden from the user) |
| verification | Gates G1, G4, G5, G6, G8, G9, G10, evidence capture, the traceability store, test statuses | Results |
| packaging | Assembler, de-duplication, package audit, README, Quick setup guide, env.sample, run scripts, CI file, the zip | Results download |
| delivery | Signed download links, download verification, Git delivery, retention (7 and 30 days), history data | Results, History |
| metering | Usage events, per-run caps, allowance ledger, estimates, primary-test-only mode | Summary, Results |
| notifications | Email events, six templates, in-app notices, support reference lookup | Email, Building |
| security | Secrets vault client, tenant isolation, audit log, request-forgery protection, rate limits | Everywhere |
| platform | Integration contract: user, tenant, role, plan, credits, session rules | Whole app |

### 48.4 discovery: scan, crawl, Q&A, light intelligence

Uses no AI, or a little (the journey finder A1 and the question writer A2 are called through core).

| Component | Responsibility | UI link |
| --- | --- | --- |
| scan | Crawler (first pass of up to 50 pages and 90 seconds), the identity check, detectors per category (stack, pages, iframes, shadow DOM, login type, captcha and bot protection, test IDs, page speed), up to 2 rescans, scope limited to the authorized domain | Scan panel |
| ingest | Read API definitions (OpenAPI, Postman), introspect database schemas read-only, inspect app builds (manifest, permissions, framework), read and classify repositories (Section 21), parse mapping documents and provided data | Start details files, in-run files |
| questions | The question catalog (Section 30.3), trigger rules that decide when to ask (MFA found, extra role found, area blocked, expected result unconfirmed, data missing), cost-impact tags, default answers, the screening hook (A11) | Question cards |
| recommend | Framework scoring from trial results and the team language, orchestration of trial runs through core execution | Building (Choosing the best setup) |

### 48.5 agents

A shared runtime plus five role types: supervisor, planner, worker, executor, reviewer. Details are in Section 53.

### 48.6 intelligence

A decision engine and learning pipeline that only advise. Details are in Section 54.

### 48.7 models

The model gateway. Details are in Section 55.

### 48.8 observability

- Structured logs tagged with tenant, project, and run IDs. No secrets and no customer content beyond what is needed.
- The error table: error code, cause, fix, and the plain-English message key shown to the user (Section 23.7).
- Metrics: run duration, stage durations, queue wait, repair attempts, verified rate, cost per verified test, question answer rate, and User not available rate.
- Alerts: any run over 30 minutes is raised as a defect (Section 44.2), stuck jobs, high failure rates, and provider errors.
- Every user-visible error carries a support reference ID that links to the internal log.

## 49. UI-to-backend map (Status: Baseline)

The final screens are Category, Start details, Summary, Building, Results, and History (Section 12.1). Endpoints and events are in Section 52, and entities in Section 50.

| UI element | Backend area and component | Endpoint or event | Data | Rules |
| --- | --- | --- | --- | --- |
| **Screen 1: Category** |  |  |  |  |
| Choose category | intake form definition service | GET form-definitions by category, POST project (draft) | project | Locked once the scan starts (27.2) |
| **Screen 2: Start details** |  |  |  |  |
| Project name, environment, target fields | intake validator, target check | PATCH draft, POST validate-target | project\_draft | Limits and locks in Section 27 |
| Authorization confirmation | consent recorder | PATCH draft | consent | Stored with timestamp (Section 8.1) |
| Live scan panel with chips | discovery scan | Event stream: scan.progress, scan.finding | scan, scan\_finding | 50 pages, 90 seconds (Section 8.1) |
| Identity check | discovery scan, intake | POST confirm-identity | scan | Must be confirmed before a deeper scan (Section 23.2) |
| Rescan with plain-language instruction | discovery scan | POST rescan | scan | Up to 2 rescans, authorized domain only (Section 23.2) |
| First test account, API credentials, database credentials | security (vault), intake validator | PATCH draft | secret\_ref | Secrets only as references. Up to 2 failed logins (Section 44.4) |
| File uploads (API definition, schema, app build, mapping document, sample data) | intake files, discovery ingest, malware scan | POST file | artifact (input) | Types and sizes in Section 27 |
| Team language, coverage preset | intake validator | PATCH draft | project\_draft | Locked. Drives recommendation and estimate |
| Estimate range | core metering | GET estimate | usage\_event (estimate) | Includes verification and the framework trial |
| Autosave and resume draft | intake draft service | PATCH draft, GET draft | project\_draft | Encrypted. Auto-deleted after a set period |
| **Screen 3: Summary** |  |  |  |  |
| Read-only summary with masked credentials | intake snapshot service | GET summary | project\_draft | Free-edit fields only (Section 17) |
| Allowance remaining and limit state | core metering | GET allowance | allowance\_ledger | within\_limit, primary\_only, exhausted\_mid\_run (Section 30.12) |
| Consents | consent recorder | PATCH draft | consent | Must be true to start |
| Start building | intake start service | POST start (idempotent) | snapshot, run | Creates the immutable snapshot and reserves allowance |
| **Screen 4: Building** |  |  |  |  |
| Stage rings and ETA | core state, jobs; intelligence for ETA | Event stream: run.stage.changed, run.eta.updated | run, run\_stage | ETA is an estimate range (Section 14) |
| Question cards (optional and critical) | discovery questions, agent A2, core timers | GET questions, event question.asked and question.shown | question | 3 and 15 minute windows, up to 3 visible (Section 30) |
| Answer, Use suggested, Skip, More time | intake answer store, core timers | POST answer, skip, extend | answer, question | Locked once submitted. One extension |
| Secret or file inside a question | security vault, ingest | POST answer with secret or file | secret\_ref, artifact | Secrets never in open text |
| User not available flag | core timers | Event question.expired | question | After 15 minutes for critical questions (Section 44.3) |
| Failed login correction | intake answer store, security | POST answer | secret\_ref | Allowed without a new project (Section 17) |
| Cancel | core jobs | POST cancel | run | Cancels all work and records usage |
| Allowance exhausted notice | core metering | Event run.limit\_state | allowance\_ledger | primary\_only mode (Section 30.12) |
| Support reference ID on errors | observability | Included in error responses | audit\_event | Links to the internal log |
| **Screen 5: Results** |  |  |  |  |
| Result, counts, allowance used | core verification, metering | GET results | run, test\_unit | Section 23.8 |
| Stages with durations | core state | GET results | run\_stage |  |
| Delivered tests, coverage by type | core verification, traceability | GET results | test\_unit, traceability\_link | Verified and Unconfirmed only shown as labels (Section 42.5) |
| Download link, pull request link, how to run | core delivery, packaging | GET download link | artifact, download | Signed, expiring links (Section 18) |
| What needs your answer, Resume | core jobs, timers | POST resume | question, run | Up to 2 resumes (Section 30.13) |
| What we assumed | intake answer store | GET results | answer | Every default applied is listed |
| What we could not do | core verification | GET results | test\_unit | Not covered, more cases that could be automated, not verified (Section 38.1) |
| Issues found in your application | agent A8 results | GET results | execution\_result | app\_defect\_found (Section 38.1) |
| **Screen 6: History** |  |  |  |  |
| Project list | core delivery history | GET projects | project, run | Columns in Section 27.15 |
| Download within the window | core delivery | GET download link | download | 7 days after download, 30 days if never downloaded |
| Resume | core jobs | POST resume | run | Within retention |
| Start a new project from these answers | intake clone service | POST clone | project, snapshot | Secrets are not copied |
| Expired item shown read-only | core delivery retention job |  | artifact | Files removed, details kept |
| **Across the app** |  |  |  |  |
| One active session and one active tab | core platform | Session and presence events |  | Prompt to switch tabs (Section 23.6) |
| 20-minute inactivity sign-out | core platform |  |  | Jobs keep running (Section 23.6) |
| Plain-English messages | observability message catalog |  |  | Section 23.7 |
| Emails (six templates) | core notifications | Event notification.requested | notification | Section 23.10 |

## 50. Data model (Status: Proposed)

Every row carries tenant\_id. PostgreSQL row-level security enforces tenant isolation. Secrets are stored only as references.

| Entity | Key fields | Notes |
| --- | --- | --- |
| tenant, user\_ref | IDs from the platform | Owned by the platform. Read through the integration contract. |
| project | project\_id, name, category, created\_at, status | One per project. |
| project\_draft | project\_id, field values, last\_saved\_at | Encrypted. Deleted after a set period. |
| consent | consent\_id, type, text\_version, accepted\_at, session | Authorization, credential use, AI processing. |
| snapshot | snapshot\_id, project\_id, version, field values, created\_at | Immutable. |
| scan, scan\_finding | scan\_id, project\_id, status, findings, rescan\_count | Up to 2 rescans. |
| run | run\_id, snapshot\_id, status, result, started\_at, ended\_at, parent\_run\_id, version\_number | Resume creates a linked version. |
| run\_stage | run\_id, stage, status, started\_at, ended\_at, eta\_range | Feeds the stage rings. |
| work\_item | work\_id, run\_id, type (journey, scenario, unit), state, requirement\_id, priority | The work graph. |
| question, answer | question\_id, kind, critical, state, timer\_seconds, extensions\_used; answer value or secret\_ref, answered\_at | Section 30.9. |
| test\_unit | test\_id, work\_id, category, state, attempts, status, data\_origin | Statuses in Section 32.3. |
| execution\_result | test\_id, run number, outcome, duration, runner\_id | One per execution. |
| evidence | evidence\_id, test\_id, type, storage\_ref | Encrypted. Same retention as the deliverable. |
| gate\_result | test\_id, gate, result, note | G1 to G10. |
| traceability\_link | requirement\_id, scenario\_id, test\_id, evidence\_ids | Section 32.4. |
| artifact | artifact\_id, run\_id, type (input, deliverable), storage\_ref, size, expires\_at | Deliverable zip and uploaded inputs. |
| download | download\_id, artifact\_id, started\_at, verified\_complete, count | Drives the 7 day rule. |
| usage\_event | event\_id, run\_id, action, units, cost, model\_ref | Every billable action. |
| allowance\_ledger | tenant\_id, entry, units, run\_id, limit\_state | Section 30.12. |
| notification | notification\_id, template, to, sent\_at, status | Six templates. |
| audit\_event | event\_id, actor, action, target, time | Security and support. |
| secret\_ref | ref\_id, owner, created\_at, expires\_at | Points into the vault. Not kept after a run. |
| runner | runner\_id, tenant\_id, type (sutqa, customer_github), version, last\_heartbeat | Section 56. |
| model\_call | call\_id, run\_id, role, model, tokens, cost, outcome, trainable | The trace store. Redacted. Section 54. |
| decision\_log | decision\_id, run\_id, advisor, inputs summary, output, used | What intelligence advised. |
| dataset\_item | item\_id, source\_call, label, consent, trainable | Only consented, trainable items. |
| model\_version | model\_id, role, status (shadow, canary, live, retired), eval scores | Section 54. |

## 51. Run lifecycle and state machines (Status: Baseline)

### 51.1 End-to-end flow

1. **Category chosen.** Intake creates a draft project.
2. **Target entered.** Intake validates it and discovery starts the scan while the user keeps filling in the page.
3. **Start details completed.** Files are stored, credentials become secret references, and the estimate is shown.
4. **Summary.** The user confirms consents and presses Start. Intake creates the immutable snapshot and the run, and metering reserves allowance.
5. **Preparing your project.** The job engine builds the first work graph and a workspace.
6. **Exploring your app.** The deeper scan runs with the provided account (at most 2 failed logins). Structured inputs are read. Question triggers fire for blockers such as MFA or an extra role.
7. **Choosing the best setup.** Trial runs of the candidate frameworks execute, and recommendation scoring picks one, using the team language.
8. **Designing test scenarios.** The planner agents produce journeys, requirements, and scenarios. Critical scenarios and expected results become questions.
9. **Building your framework** and **Verifying tests** overlap. Test writers produce code units in parallel and each unit goes through the loop in Section 36.4.
10. **Packaging results.** The assembler merges the units, de-duplicates, audits, writes the README, Quick setup guide, and env.sample, and builds the zip. The clean-room run (G9) and final verification follow.
11. **Results.** The status is set, the artifact is stored, notifications are sent, and the history entry and retention timers are created.

### 51.2 State machines

| Object | States | Notes |
| --- | --- | --- |
| Run | created, preparing, exploring, choosing\_setup, designing, building, verifying, packaging, then completed, partially\_completed, failed, or cancelled | Any state can move to cancelled or failed. Question waits do not add states, because work continues in parallel. |
| Work item | pending, ready, running, awaiting\_answer, done, blocked, skipped | Blocked or skipped items feed the Not covered lists. |
| Question | asked, shown, answered, defaulted, expired (User not available), skipped | One extension allowed. Optional 180 seconds, critical 900 seconds. |
| Test unit | drafted, static\_checked, aligned, executed, reviewed, repairing, verified, unconfirmed, blocked, removed | At most 3 repairing passes (Section 36.4). |
| Project status shown in History | Building, Needs input, Ready, Downloaded, Expired, Failed, Cancelled | Derived from the run state and delivery events. |

### 51.3 Time budget for the 30-minute target (Proposed)

| Stage | Share |
| --- | --- |
| Preparing your project | 1 minute |
| Exploring your app | 4 minutes |
| Choosing the best setup | 3 minutes |
| Designing test scenarios | 4 minutes |
| Building and verifying (overlapped) | 14 minutes |
| Packaging, clean-room run, final verification | 4 minutes |

This needs parallel execution and size limits per preset. A hard cap of 45 minutes stops a stuck job (Section 44.2). Real numbers come from measurement in the prototype.

### 51.4 Failure handling

- A failed step is retried with back-off up to its cap. Work that cannot complete moves to a holding queue, the work item becomes blocked, and the run continues.
- Checkpoints are written after each stage and after each verified unit, so a crash resumes from the last checkpoint.
- Cancel stops all workers, destroys workspaces, and records usage.
- A critical question that expires marks its dependent work items as skipped with the flag User not available (Section 44.3).
- Any failure shown to the user carries a support reference ID and a plain-English message.

## 52. API and events (Status: Baseline)

### 52.1 Commands

All requests are JSON, authenticated through the platform, and scoped to the tenant in the token. POST requests accept an idempotency key. Errors return a code, a message key, a plain-English message, and a support reference ID.

| Request | Purpose | UI link |
| --- | --- | --- |
| GET /form-definitions/{category} | Form definition for a category | Screens 1 and 2 |
| POST /projects | Create a draft project | Screen 1 |
| GET and PATCH /projects/{id}/draft | Resume and autosave | Screen 2 |
| POST /projects/{id}/files | Upload an input file | Screen 2 |
| POST /projects/{id}/validate-target | Check the target | Screen 2 |
| POST /projects/{id}/scan/confirm-identity | Confirm this is the right app | Screen 2 |
| POST /projects/{id}/scan/rescan | Rescan with an instruction (up to 2) | Screen 2 |
| GET /projects/{id}/estimate | Estimate for the preset | Screens 2 and 3 |
| GET /projects/{id}/summary | Read-only summary | Screen 3 |
| POST /projects/{id}/start | Start building (idempotent) | Screen 3 |
| POST /projects/{id}/clone | Start a new project from these answers | Screen 6 |
| GET /runs/{id} | Run status and stages | Screen 4 |
| GET /runs/{id}/events | Server-sent events stream | Screen 4 |
| GET /runs/{id}/questions | Open questions | Screen 4 |
| POST /questions/{id}/answer, /skip, /extend | Answer, skip, or extend a question | Screen 4 |
| POST /runs/{id}/cancel | Cancel the run | Screen 4 |
| GET /runs/{id}/results | Results page data | Screen 5 |
| POST /runs/{id}/resume | Resume a partial run | Screens 5 and 6 |
| GET /runs/{id}/download-link | Signed, expiring download link | Screens 5 and 6 |
| GET /projects | History list | Screen 6 |
| GET /allowance | Allowance and limit state | Screens 3 and 5 |
| GET /session/presence, POST /session/takeover | One active tab rule | Whole app |

**Custom runner requests (a later option, not in version 1)** (outbound only, from the runner to us): POST /runner/register, POST /runner/heartbeat, GET /runner/jobs (long poll), POST /runner/jobs/{id}/result, and POST /runner/jobs/{id}/evidence.

### 52.2 Events the UI receives (sanitized, nothing about agents or models)

| Event | When | Payload summary |
| --- | --- | --- |
| scan.progress, scan.finding, scan.completed | During the scan | Step, chips found |
| run.stage.changed | Stage starts or finishes | Stage, status |
| run.eta.updated | ETA changes | Stage and total estimate range |
| question.asked, question.shown | A question is ready or displayed | Question card data |
| question.answered, question.defaulted, question.expired | Outcome of a question | Outcome and default used |
| run.limit\_state | Allowance state changes | within\_limit, primary\_only, exhausted\_mid\_run |
| run.completed | The run ends | Result status |
| notification.requested | An email or notice is due | Template |

### 52.3 Internal events (never sent to the UI)

work.item.started, work.item.done, work.item.blocked, unit.static\_checked, unit.aligned, unit.executed, unit.reviewed, unit.repaired, unit.verified, unit.blocked, gate.result, model.call.started and model.call.finished, usage.recorded, advice.issued, and runner.heartbeat.

## 53. Agents (Status: Baseline)

### 53.1 AI dependency map

| Class | What it covers | Model class |
| --- | --- | --- |
| No AI (plain code) | All screens and rules, the job engine, scanning and crawling, reading structured inputs, framework scoring, templates, rule-based test generation (API contract tests, boundary and negative tests from limits, database checks from constraints, navigation smoke flows), execution, gates G1, G4, G5, G6, G8, G9, G10 (exact matching), packaging, Git delivery, security, metering, logging | None |
| Light AI (judging and classifying, can be self-hosted or a decision model) | A1 journey finder, A2 question writer, A7 result reviewer, A8 failure analyst, A11 output screener, A12 alignment checker, A13 duplicate judge, and the keep, repair, or skip decision | Light |
| Medium | A3 requirement structurer, A10 report writer | Medium |
| Strong generative | A4 scenario designer, A5 test writers, A6 code analyst, A9 test repairer | Strong |

### 53.2 Roles and roster

| Role type | Agent | Single task | Model class |
| --- | --- | --- | --- |
| Supervisor | S0 Supervisor | Watches the run, enforces caps, picks the next step from the state machine, escalates. Plain code. | None. Optional light AI for ambiguous cases. |
| Planner | A1 Journey finder | Turn scan data into candidate journeys and a domain guess | Light |
| Planner | A2 Question writer | Pick questions from the catalog and fill in the app's specifics | Light |
| Planner | A3 Requirement structurer | Turn confirmed answers and documents into traceable requirements | Medium |
| Planner | A4 Scenario designer | Propose scenarios per journey and test type | Strong |
| Worker | A5 Test writer (one per category) | Write a code unit for an approved scenario using real data only | Strong |
| Worker | A6 Code analyst (Backend only) | Read the customer's backend code to extract transformation logic | Strong |
| Worker | A9 Test repairer | Fix units the failure analyst marks as test faults | Strong |
| Worker | A10 Report writer | Write the run-specific results text, assumptions, and open questions | Medium |
| Executor | E1 Test executor | Request execution and return the result. A wrapper around core execution. | None |
| Reviewer | A7 Result reviewer | Judge from evidence whether executed tests are real | Light |
| Reviewer | A8 Failure analyst | Classify each failure as test fault, application defect, environment, or data | Light |
| Reviewer | A11 Output screener | Check text so it never reveals internals or asks for secrets | Light |
| Reviewer | A12 Alignment checker | Compare a code unit with its confirmed requirement | Light |
| Reviewer | A13 Duplicate judge | Judge whether two different-looking tests check the same thing | Light |

### 53.3 Agent contract

Every agent is defined by the same record, so a model behind it can be swapped without changing anything else.

| Field | Meaning |
| --- | --- |
| role\_id, version | Identity of the agent and its version. |
| task | The one task, in one sentence. |
| input schema, output schema | Formats checked on every call. Invalid output triggers a limited retry. |
| tools allowed | The only actions the agent can take. |
| model class | None, light, medium, or strong. The gateway picks the model. |
| limits | Maximum tokens, time, and retries per call. |
| eval set | The frozen test set that measures any model for this role. |

### 53.4 Tools provided by core

Agents act only through these tools. Each call is logged, limited, and free of secrets: read scan summary, read requirements, read template, read unit, write unit draft, request execution, read execution result, read evidence summary, record finding, and ask question (through the question service).

### 53.5 Rules

- One agent, one task. No shared memory between agents.
- The writer of a unit never judges it.
- No agent receives secrets or more customer data than its task needs.
- Outputs include references to the evidence or requirement they rely on.
- No agent, model, or tool is ever named in anything the user sees.

## 54. Internal intelligence (Status: Baseline)

### 54.1 Purpose

A decision engine and learning pipeline that only **advises**. It never executes work, and it never changes locks, caps, or consents. Every piece of advice is logged in decision\_log, and plain rules take over whenever advice is missing or low in confidence.

### 54.2 What it decides

| Decision | Version 1 (rules) | Later (learned) | Used by | Guardrail |
| --- | --- | --- | --- | --- |
| Which questions to ask | Triggers from Section 30.3 | A ranker that predicts which missing items would block work | Planner, question service | Up to 3 visible and a safety ceiling |
| Priority of journeys and test types | Preset order plus the user's ranking | Learned from which items reached verified | Planner | The user's ranking is respected |
| Run time and cost estimate | Averages by preset | A regression model on scan facts and category | Metering, Summary | Shown as ranges |
| Early warning for runs that may exceed 30 minutes | Fixed thresholds | A classifier | Supervisor | Advisory only |
| Agent retirement advice | Manual metric comparison | Cost per verified test compared between an agent and an internal model | Owner | Human approval |

### 54.3 Learning data policy

- **Learning sources are outcomes and interaction patterns:** which questions were asked, how users answered, how long they took, what was skipped, and what reached verified. They are not provider-written text.
- Items are used only when they are consented, redacted, and flagged trainable. Customer code and secrets are never used. Dataset lineage allows deletion requests to be honored.
- Customers on their own runner or with high data sensitivity are excluded by default.

### 54.4 Learning loop and governance

Collect traces, filter by consent and trainable flag, label from gate results and outcomes, train a candidate, test it against the frozen evaluation set, run it in shadow mode, then canary, then promote or roll back. A person approves every promotion. A kill switch returns every decision to plain rules.

**Six-month review (Agreed):** the learning report shows volume of learnable items per role, consent rates, quality against the frozen set, cost per verified test, and candidate agents to cut. The owner decides what to implement and what to ignore.

### 54.5 Techniques (Proposed)

Rules and logging first. Then gradient-boosted trees or rankers for the structured decisions, because the inputs are structured fields and these models are cheap, fast, and explainable. A small language model only where free text must be understood or written.

## 55. Model gateway (Status: Baseline)

### 55.1 Responsibilities

- Route each call to a model by role and model class: provider models, decision models (for example Jev, Section 40.3), open-weight hosted models, and our own models.
- Fallback and circuit breakers, with timeouts and retries.
- Per-run and per-role cost caps, and rate limits per provider.
- Redact secrets and personal data before any call leaves our systems.
- Log every call to the trace store with provenance.
- Exact-match caching where safe, and shadow calls for new models.
- Provider settings that keep our data out of the provider's training where the provider offers it.
- Validate every output against the agent's output schema.

### 55.2 Provenance record (model\_call)

| Field | Type | Meaning |
| --- | --- | --- |
| call\_id, run\_id, role | Text | Identifies the call. |
| model\_id, provider, license\_class | Text | Which model and under which terms. |
| trainable | Boolean | True only for open-weight models with permissive licenses and system-generated data. |
| tokens, cost, latency | Number | For metering and the cost per verified test. |
| outcome | Enum: ok, invalid\_output, error, timeout |  |
| redaction\_applied | Boolean |  |

### 55.3 Degraded modes

- A provider is down: fall back to another model of the same class.
- A cost cap is reached: use a cheaper class or skip the optional role.
- All AI is unavailable: run only the plain-code generators and report what could not be done, in the same way as primary-test-only mode.

## 56. Execution environment and private networks (Status: Baseline)

### 56.1 Execution plane (hidden from the user)

- One isolated workspace and rootless Podman container per task, built from base images per framework and language. Strong isolation, resource limits, and a network allow-list that permits only the authorized target.
- Credentials are injected at run time and removed after. Evidence is captured and stored encrypted.
- No AI runs inside execution. A warm pool of containers keeps start-up fast.
- Production runs are read-only. At most 2 failed logins. Records created by tests carry the SutQA marker and are cleaned up when the user allowed it.
- Android emulators in version 1. iOS is deferred (Section 34.2).

### 56.2 Private networks (Section 67.1)
- **Routing:** our runner when the target is reachable or allows our fixed IP address. The customer's GitHub self-hosted runner for private targets.
- **Customer runner:** the product pushes the project to a branch in the customer's repository, starts a workflow on their runner, and reads results and evidence from the workflow artifacts. The scan and crawl run the same way.
- **Credentials:** the customer sets them as repository secrets, so our servers never hold them. For these runs the start page asks for the secret names instead of values.
- **Our runner** needs a fixed public IP address that a customer can allow in their firewall.
- **Trade-off:** slower round trips, so runs against private targets can exceed 30 minutes. The trial terms say so.
- **Later option:** a small outbound-only runner of our own.
- **Evidence for AI review** is redacted or text only at high data sensitivity.

## 57. Verification pipeline mapping (Status: Baseline)

| Gate | Owner | AI | Level |
| --- | --- | --- | --- |
| G1 Static checks | core verification | No | Each unit |
| G2 Traceability | core verification, with A12 for meaning | Partly | Each unit |
| G3 Real execution | core execution | No | Each unit |
| G4 Repeat runs (3) | core execution | No | Each unit |
| G5 Break-it check | core execution | No | Critical units and a sample of others |
| G6 Data origin | core verification | No | Each unit |
| G7 Independent review | agents A7 | Yes | Each executed unit |
| G8 Suite run in random order | core execution | No | Whole suite |
| G9 Clean-room run | core execution and packaging | No | Final package, following the Quick setup guide |
| G10 No duplicates, nothing unused | core packaging, with A13 for semantic duplicates | Partly | Final package |

Failures go to A8. A test fault goes to A9 for repair (up to 3 attempts). An application defect becomes a finding and is not repaired. An environment or data problem is marked not verified with the reason.

## 58. Security and privacy controls (Status: Baseline)

| Area | Control | Source |
| --- | --- | --- |
| Tenant isolation | Tenant ID on every record, PostgreSQL row-level security, separate storage prefixes and keys per tenant | Sections 23.11, 50 |
| Secrets | Held in a vault and referenced everywhere else. Never in JSON, logs, drafts in plain text, or model calls. Not kept after a run (Proposed). | Sections 27.1, 30.13 |
| Authorization to test | Authorization consent with timestamp, scans limited to the authorized domain, request-forgery protection, private ranges blocked unless the customer's runner is used, domain ownership verification for the free tier (Proposed) | Sections 8.1, 23.2 |
| Running generated code | Strong isolation, network allow-list, resource limits, no host access, destroyed after the task | Section 56.1 |
| Customer code (Backend category) | Read-only, consent required, folder exclusions, kept only for the run, never used for training | Sections 23.4, 54.3 |
| AI providers | Redaction before every call, provider settings that keep our data out of their training where offered, provenance and trainable flags, consent and disclosure wording reviewed by a lawyer | Sections 34.3, 55 |
| Access control | Roles and plans come from the platform. Downloads need login. Audit log of sensitive actions. | Sections 18, 23.11 |
| Downloads | Signed, expiring links, verified complete transfer | Section 18 |
| Retention and deletion | 7 days after download, 30 days if never downloaded, drafts auto-deleted, learning data kept only when consented, with lineage for deletions | Sections 18, 54.3 |
| Abuse protection | Rate limits, scan limits, login attempt limit, run caps, free-tier limits | Sections 30.5, 44.4 |
| Delivered project | Contains no secrets and no evidence. env.sample lists names only. | Section 44.1 |
| Review before launch | Review of credential handling, tenant isolation, sandboxing, and billing by an experienced engineer, plus a penetration test by a qualified specialist | Sections 23.14, 26.9 |
| Data residency | Open (infrastructure session) | 00-START-HERE, Section 0.8 |

## 59. Non-functional targets (Status: Proposed)

| Target | Value | Notes |
| --- | --- | --- |
| Run time | Complete within 30 minutes. Hard cap 45 minutes. | Exceeding 30 minutes is a defect (Section 44.2). |
| First scan pass | 50 pages and 90 seconds | Section 8.1. |
| Question windows | 180 seconds optional, 900 seconds critical, enforced on the server | Section 30.4. |
| Progress delivery | Stage changes reach the UI within a few seconds | Server-sent events. |
| Availability | A target to be set in the infrastructure session | Depends on hosting. |
| Concurrency | Number of simultaneous runs per tenant and overall to be sized | Drives parallel capacity and cost. |
| Cost | Cost per verified test and per run measured from the first prototype | Feeds pricing and the estimate. |
| Recovery | Resume from the last checkpoint after a crash | Section 51.4. |

## 60. Build order (Status: Proposed)

| Phase | Content | Exit criteria |
| --- | --- | --- |
| 0 Foundations | Contracts, the model gateway with trace capture, intake with drafts and snapshots, a stand-in for the platform login, the job engine skeleton, observability | A fake run goes from Start to Results with real events |
| 1 First vertical slice | One category end to end: scan, planning, test writing, execution, the verification gates, packaging, and results. Web first (Agreed). | A real app produces a verified, ready-to-run project within the time target |
| 2 Question service and Resume | The full question catalog, timers, User not available flag, Resume | Questions and flags behave as in Section 30 |
| 3 Private networks | Runner routing, the GitHub self-hosted runner flow, the IP allowance, secret names | A trial company with a private environment completes a run |
| 4 Second category | API | Both pass the same acceptance set |
| 5 Database and Backend pipeline categories | Schema checks, pipeline checks, code analyst | Each category passes its acceptance set |
| 6 Mobile (Android) | Emulator execution, build inspection | Android flows verified |
| 7 Platform integration | Real login, plan, credits, notifications | Replaces the stand-in |
| 8 Quality and launch | System test, penetration test, senior review | Section 23.14 |
| 9 Learning review | The 6-month review of collected data, then decisions on own models | Owner decides what to implement |

## 61. Open backend decisions and UI impacts (Status: Open)

### 61.1 Open decisions
The full list is in 00-START-HERE.md, Section 0.8. Backend-specific items: the final hosting choice and region, the primary AI provider (from the provider comparison, Section 67.4), message catalog and email wording, evidence handling for AI review at high data sensitivity, and the iOS approach. Settled: rootless Podman for isolation, one run per user, TypeScript and PostgreSQL as the baseline stack.

### 61.2 UI impacts found while mapping the backend
- For private targets with the customer's runner, credentials are set as GitHub secrets, and the start page asks for secret names instead of values (Section 56.2).
- The unreachable-address message offers two choices: allow our fixed IP address, or connect a GitHub self-hosted runner (Section 67.1).
- The stage list includes Choosing the best setup (Section 14).
- The one-tab rule needs a presence channel and a takeover prompt (Section 52.1).
- The Summary shows the allowance and limit state (Section 49).
- The Results page needs the six-block data set in one response (Sections 42.5 and 49).
- Options not built yet (languages, frameworks, CI tools, Git providers, categories) show Coming soon.
- The Building screen has a Stop run button, and History shows the status Stopped by you (Section 63.4).


---

# SutQA specification: decisions and operations

See 00-START-HERE.md first. Where files disagree, 00-START-HERE.md wins.

## 63. Decisions from the 41 questions, December 2026 (Status: Agreed unless marked Proposed)

### 63.1 Context and constraints (Agreed)

| Topic | Decision |
| --- | --- |
| Builder | One person using Cursor agents. A human review of security-critical code is still recommended. |
| First trial date | 1 April 2027. |
| Budget | No infrastructure budget. Some AI credits may be bought. A Google AI Pro subscription exists (a consumer plan, not an API plan). |
| Trial | 2 to 3 Indian companies for about 6 months, free of charge. Issues are fixed at runtime. |
| Support | Handled manually by the owner. No 24 by 7 support yet. |
| Customers | Indian only at first. Global later. |
| AI cost | The company pays the AI providers. Plans and prices are set later while protecting the profit percentage. |
| Tenants and plans | A tenant is a company. It picks a plan, and the plan sets the number of users. Each user may have 1 active run at a time and one active session. |
| Name | SutQA. Domain and record marker wait for later. |
| Success measure | At least 80 percent of the first companies' requests satisfied. |
| Website | Built about a month after the product. A stand-in login is needed until then. |

### 63.2 Corrections (Agreed)

- The term pilot customer came from the assistant, not from the product owner. It is replaced by **trial companies**: 2 to 3 Indian companies, not yet named.
- The statement that the pilot needs the local runner was an assumption drawn from a general answer. Whether it is needed depends on whether the trial companies' test environments are reachable from the internet. This is settled by the runner routing in Section 67.1.
- Private targets must also be scanned from inside the customer network, which the routing in Section 67.1 covers.

### 63.3 Scope for the trial (Proposed)

| Area | Proposal |
| --- | --- |
| Categories | Customers choose the category with no default. Categories that are not built yet show Coming soon. Build order: Web, then API. Database and Backend after. Mobile after the trial starts. |
| Languages and frameworks | The UI keeps its full list, built as language packs. Each pack needs templates, a base image, writer guidance, and verification on real apps. The first pack is Playwright with TypeScript. Others show Coming soon. |
| CI tool | GitHub Actions only. Other CI tools show Coming soon. |
| Git provider | GitHub only, with a provision for more providers. |
| Backend category | Databases and files as systems, no reading of customer code in the first version. |
| Mobile | Android and iOS are planned. iOS needs Apple hardware and costs money, so it comes after the trial begins. |
| Learning | Collect data only. Review after 6 months. |

### 63.4 Run outcomes and stopping a run

**Outcome rules (Agreed)**

- No AI usage, or only a minimal amount: Failed, reason system error.
- AI usage but no code generated: Failed, reason no code generated.
- Any generated code: the product validates it and completes the essential work, then ends as Completed or Partially completed.

**Stop a run (Proposed)**

- The Building screen offers Stop run with a confirmation and two choices.
- **Stop and keep finished work (default):** stop starting new work at once, let a unit that is nearly done finish, package the verified units, and end as Stopped by you. Resume is allowed. Disabled when nothing is verified yet.
- **Stop and discard:** end at once with no deliverable.
- Both stop all AI calls and test containers right away, release unused allowance, and record usage.
- History shows the status Stopped by you instead of Cancelled.

### 63.5 Privacy approach for AI calls (Proposed)

The goal is to send no business-critical information to an AI provider.

| Level | What is sent | Notes |
| --- | --- | --- |
| L1 Pseudonymized (default) | Real names, URLs, field labels, data values, and personal data are replaced with tokens. The response is mapped back locally. | Quality loss is small. |
| L2 Structure only | Only generic skeletons, for example login then list then create. Plain code binds real selectors and data locally. | Safer. Quality is lower. Use for high data sensitivity. |
| L3 Own or self-hosted model | Nothing leaves our systems. | Later. |

Pseudonymization cannot hide everything, because a flow can reveal a business. Paid API terms that exclude training on our data and a written data processing agreement are still required.

### 63.6 Learning patterns policy (Agreed)

- Learn only abstract patterns, never business-sensitive data or flows: no names, URLs, field labels, or data values.
- A pattern is reused across tenants only when it has been seen in at least 3 tenants (Proposed). Otherwise it stays within its own tenant.
- Consent is part of the terms and conditions.

### 63.7 Evaluation approach (Agreed principle)

- No domain benchmark. The product's own gates are the score: verified rate, repairs per unit, cost per verified test, and time.
- A small regression set of about 10 public practice sites and APIs checks that nothing breaks between releases. It does not measure domain coverage.
- New models are compared in shadow mode on real consented runs, using the same gate scores.
- Trial feedback after each run: did the project work in your environment?
- **Request fulfillment rate** (Proposed definition): journeys requested that end with verified tests, divided by journeys requested. The launch target is 80 percent.

### 63.8 AI providers and plans (Proposed)

- A consumer subscription such as Google AI Pro does not provide API quota. Use pay-as-you-go API accounts with a small prepaid balance and a hard monthly spending cap.
- Free API tiers may use submitted data to improve the provider's products, so no customer data goes to a free tier.
- Run a 3-way comparison of providers on about 5 real runs and choose by cost per verified test. The model gateway makes switching easy.
- Use Gemini credits through Google Cloud only if the startup program accepts the company. Credits do not cover third-party models.
- Jev by TypeSafe: the owner can obtain free access. It is used only for decisions.

### 63.9 Hosting for the trial (Proposed)

- Free tiers have no uptime guarantee and limited capacity. Tell trial companies this in the terms.
- Candidates: an always-free VM (for example Oracle's Arm VM) for the application and runners, a free hosted PostgreSQL (small), a hosted login service with a free tier for the stand-in login, and free object storage.
- A single small machine limits parallel test execution, so the 30-minute target is at risk on free hosting. One run per user and few users per company keep the trial inside the limits.
- The owner prefers GCP for launch. The choice between GCP and AWS follows credits and cost. Plain PostgreSQL and S3-compatible storage keep the move easy.
- Docker is not liked by the owner. Alternatives: run the application as ordinary processes. For isolating generated code, a rootless alternative such as Podman or an operating-system sandbox. For private networks, the customer's own GitHub self-hosted runner running the delivered workflow, which avoids a custom runner.

### 63.10 Trial limits (Proposed)

Invite-only tenants, a few users per company, 1 active run per user, a monthly run cap per tenant, a spending cap per run, the 45-minute time cap, a kill switch per tenant, an internal dashboard of cost per run and per role, and a feedback question after every run. Plans later are built from measured cost: price per run is at least the cost per run divided by one minus the margin target.

### 63.11 Legal and compliance

- Terms and conditions, a privacy policy, and consent texts are needed before the first trial company's data is processed. No lawyer is available yet. A one-time legal review is strongly recommended, because these documents are binding.
- India's data protection rules take full effect on 13 May 2027, shortly after the first trial. Notices, consent, security safeguards, breach reporting, and retention should be designed in now. Transfers of data outside India are permitted subject to conditions.
- Trial companies will ask security and privacy questions, so a short security and privacy summary document is needed.
- Secrets are not kept after a run, and users are told so (Agreed).

### 63.12 Verification choices confirmed (Agreed)

The break-it check runs on all tests. The AI result reviewer (G7) is in version 1. Unstable environments are reported as not verified with the reason. Unconfirmed expectations are labeled and not counted as verified. Three repeat runs.

### 63.13 Resolved
The open questions here were settled in Sections 65 and 67.

## 65. Decisions after the second round of answers, December 2026 (Status: Agreed unless marked Proposed)

This section settles the open items in Section 63.13 and refines Sections 63.8 to 63.10.

### 65.1 Trial scope (Agreed)

- The trial scope in Section 63.3 is accepted: Web and API first, then Database and Backend. Mobile follows after the trial starts.
- Trial setup: 2 to 3 Indian companies, each with **1 user**. Each user has 1 active run at a time. Capacity is therefore at most 2 to 3 runs at once.
- A registered company exists. It can apply to startup programs for cloud credits. Google’s credits cover Google Cloud and Gemini, not other providers’ models.

### 65.2 AI access (Agreed with Proposed details)

- **Development tools** are separate from the **runtime of the product**. Subscriptions such as Claude Code and ChatGPT are tools for building the product. They cannot power the product’s backend. Consumer plans are for personal use and are billed separately from the APIs.
- **Runtime** uses API accounts with prepaid balances. A prepaid balance with auto-reload turned off is itself a hard cap, because calls stop when it reaches zero. Providers also offer spending limits (to be confirmed on each billing page).
- **Caps in the product (Proposed):** a spending cap per run, a cap per day, and a cap per month, plus the 3-repair limit and the 45-minute time cap. A single stuck run cannot exceed its cap, and the month cannot exceed the prepaid balance.
- **Providers for the trial (Proposed):** two paid API providers cover every model class (strong, medium, light), and one free experimental model is used for non-customer work only.
- **Nemotron Ultra:** the model is released under the NVIDIA Open Model License together with the Llama 3.1 Community License, with a Built with Llama attribution, and NVIDIA states it is ready for commercial use. The free hosted endpoint on build.nvidia.com is a trial service under NVIDIA’s API trial terms, and a free listing on one gateway has been unavailable since 6 July 2026. It has 253 billion parameters, so self-hosting needs heavy GPU capacity. Use it only for experiments and for the public practice-site regression set, never for customer data and never as a production dependency.

### 65.3 Budget (Proposed)

- The owner can spend about 10,000 rupees a month on AI providers. The split between development tools and the runtime API balance is open.
- Measure the cost per run on about 5 prototype runs. Then set the monthly run cap as the runtime balance divided by the cost per run, with a safety margin.

### 65.4 Isolation technology (Agreed)

- **Docker is not used.** The owner will not pay for it and does not trust its privacy terms.
- **Podman, rootless,** isolates generated code on our own Linux machine. It is free and open source. The application itself runs as ordinary processes.

### 65.5 Private networks in the trial (Proposed)

The trial companies include both public and private environments, so private-network support is needed in the trial.

- **First approach:** use the customer’s own GitHub self-hosted runner. The product pushes the project to a branch, starts the workflow, and reads results and evidence from the run. The scan and crawl run the same way. This needs no Docker and no custom runner.
- **Trade-off:** each round trip is slower, so runs against private targets take longer than 30 minutes. This is documented in the trial terms.
- **Later:** a small outbound-only runner of our own, only if trial feedback shows the delay is a problem.
- This needs the trial companies to use GitHub and to allow a self-hosted runner.

### 65.6 Resolved
The open questions here were settled in Section 67.

## 67. Runner routing, AI accounts, and budget (Status: Agreed in principle, details Proposed)

This section settles the open items in Section 65.6.

### 67.1 Runner routing (Agreed in principle)

The product checks how the customer’s target can be reached, and picks the runner automatically.

| Order | Situation | Runner used | What the user sees |
| --- | --- | --- | --- |
| 1 | The target is reachable from our environment | The SutQA runner on our own machine | Nothing extra |
| 2 | The target is restricted by IP address | The SutQA runner, after the customer allows our fixed IP address | The IP address to allow, with a Check again button (Proposed) |
| 3 | The target is private and the customer has a GitHub self-hosted runner that is online | The customer’s runner, through a workflow the product starts | Confirmation that the runner was found |
| 4 | The target is private and no runner is found | None. The product cannot reach the target. | A short guide to register a self-hosted runner, or to allow our IP address |

- **Runner check:** when the target is not reachable, and the user has supplied a GitHub repository and access, the product asks GitHub whether a self-hosted runner with the agreed label is online. The check repeats before verification starts.
- **Important limit:** the SutQA runner is a fallback only for targets that are reachable from the internet or that allow our IP address. It cannot reach a fully private network.
- Our runner needs a **fixed public IP address**, which is a requirement for the hosting choice.
- The routing result is stored on the run.

| Label | Field ID | Type and limit | Rule |
| --- | --- | --- | --- |
| Runner route | runner\_route | Enum: sutqa\_cloud, sutqa\_ip\_allowlisted, customer\_github\_runner | System. Stored on the run. |
| Git repository URL | git\_repo\_url | URL, 2,048 | Optional. Needed only for the customer runner route and for Git delivery. |
| Git access | git\_access | Secret, 512, or app installation | Needed for the runner check and the workflow. Not kept after the run. |

**UI impact:** the unreachable-address message on the start page (Section 8.1) now offers the two choices: allow our IP address, or connect a GitHub self-hosted runner.

### 67.2 AI accounts for the trial (Agreed)

- Start with three providers: **Anthropic (Claude), OpenAI, and Google (Gemini)**, all through the model gateway.
- Each account is prepaid with auto-reload turned off, so a balance of zero stops the calls.
- Google’s Gemini API offers prepaid credits. A minimum of 5 US dollars buys credits, and when the balance reaches zero all API keys on that billing account stop and requests fail. Billing runs about 10 minutes behind, so long tasks can overshoot slightly. The product’s own caps therefore stay the main guard.
- For Anthropic and OpenAI, confirm the minimum purchase, auto-reload, and spending limit settings on each billing page.
- Confirm on each account that data sent through the API is not used for training.

### 67.3 Budget (Agreed with Proposed details)

- Development tool: the Cursor plan costs 3,499 rupees for 2 months. No other development subscriptions.
- If the monthly budget is 10,000 rupees, about **8,250 rupees a month** remains for AI providers. Heavy agent use in Cursor can exceed the plan’s included usage, so watch it.
- **Initial loads (Proposed):** a small balance in each of the three accounts, for example about 1,500 to 2,000 rupees each, enough for the comparison below. After the comparison, put the remaining budget into the winner and keep the others as fallbacks.

### 67.4 Provider comparison (Proposed)

- Run the same 5 runs on each provider: 3 on public practice websites and 2 on public practice APIs.
- Measure the verified rate, repairs per unit, cost per verified test, and run time.
- Choose the primary provider for the strong roles by the lowest cost per verified test, provided the verified rate is acceptable. Keep a second as fallback. The third serves the light roles and ongoing comparison.
- Check each provider’s data-use terms before any customer data is sent.

### 67.5 Open

- Whether the trial companies with private environments use GitHub. The routing mechanism handles either answer.
- The exact balance and monthly run cap, which follow the cost per run.


---

# SutQA specification: Cursor setup

See 00-START-HERE.md first.

## 26. Cursor development setup (Status: Agreed)

How to set up the build agents in Cursor so every change is explained in plain English, reviewed, and approved by the product owner before it is applied. Checked against Cursor's documentation on 4 December 2026. Cursor changes often, so if a name or menu looks different, check Cursor's documentation on Rules, Skills, and Subagents.

### 26.1 How it fits together

Cursor lets you give the AI standing instructions in three places. We use all three:

- **Always-on rules** (AGENTS.md and project rules): apply to every chat. They hold the approval protocol and the product rules.
- **Skills**: a role you switch on when you want it. It runs in the normal chat, so the owner can talk to it and give feedback before it changes anything. Six builder roles use this.
- **Subagents**: separate reviewers that work in their own window and report back. Set to read-only, they cannot edit files. Three reviewers use this.

Builders are skills and not subagents because a subagent works in a separate context and returns only a summary, so it cannot hold a conversation with the owner.

### 26.2 Folder layout

Rule files must end in .mdc, otherwise Cursor ignores them.

```
your-project/
  AGENTS.md
  docs/
    approval-log.md
    tasks.md
  .cursor/
    rules/
      00-approval-protocol.mdc
      01-product-rules.mdc
    skills/
      frontend-developer/SKILL.md
      backend-developer/SKILL.md
      devops-engineer/SKILL.md
      qa-tester/SKILL.md
      bug-fixer/SKILL.md
      project-manager/SKILL.md
    agents/
      code-reviewer.md
      pentester.md
      senior-gatekeeper.md
```

Each file can be pasted by hand, or Cursor's agent can be asked to create it with the content below.

### 26.3 AGENTS.md

```
# AI QA Automation Product

This project builds an AI product that sets up test automation for customers.
The source of truth is the document named Agreed Development Plan. Read the relevant
section before every task. If a request conflicts with that document, stop and say so.

The product owner is not a developer. Explain everything in plain English.
Keep the code simple. Do not add extra layers, wrappers, or patch work.
If a workaround is unavoidable, flag it.
Follow the rules in .cursor/rules.
```

### 26.4 Always-on rules

#### .cursor/rules/00-approval-protocol.mdc

```
---
description: Approval protocol for every task
alwaysApply: true
---
# Approval protocol (applies to every task)

The product owner is not a developer. Explain everything in plain English.
If you must use a technical term, explain it in one line.

For every task, follow these steps in order:

1. Plan first. Do not change any file yet. Say what you will do, why, which
   features and files are affected, and what could go wrong.
2. Highlight shortcuts. List any scaffold, placeholder, temporary, mock,
   hard-coded, or extra-layer code you plan to write, with the reason.
   If there is none, write: No scaffold or extra layers.
3. Ask for approval. End with: Approve, Change, or Reject?
   Do not edit any file until the answer is Approve.
4. Take feedback. If the answer is Change, revise the plan, show exactly
   what changed, and ask again.
5. Implement only after approval. Then report in plain English: what changed,
   which tests you ran and their results, what is not done, and what could
   break. Ask for final approval of the result.
6. Record it. After final approval, add an entry to docs/approval-log.md with
   the date, the task, a short summary, and the decision.

Never claim something works without showing test evidence.
Never write secrets, passwords, or customer data into code, logs, or examples.
If you are unsure, stop and ask. Do not guess.
Work on a Git branch. Never commit to the main branch.
```

#### .cursor/rules/01-product-rules.mdc

```
---
description: Product rules from the agreed development plan
alwaysApply: true
---
# Product rules

- The agreed development plan is the source of truth. If a request conflicts
  with it, stop and say so.
- Never show AI models, agents, tools, prompts, or internal service names to
  end users: not in screens, messages, errors, or network responses.
- Fields that affect our cost cannot be edited after entry. Enforce this on
  the server, not only on screen.
- Every error must be handled. No raw exception pages. Show a short
  plain-English message and log the error with a code and the project ID.
- Credentials are stored as secure references. Never store them in plain text
  and never log them.
- Every data access must be filtered by tenant. One customer must never see
  another customer's data.
- All user-facing text lives in resource files. All colors, spacing, and fonts
  come from design tokens. Pages and forms come from definitions.
- Keep code simple. No extra layers or patch work. Flag any workaround.
- Supported browsers: Chrome, Safari, Edge, Firefox. English first.
```

### 26.5 Builder roles (skills)

Each file goes in its own folder as SKILL.md. The line disable-model-invocation: true means a role runs only when asked for.

#### frontend-developer

```
---
name: frontend-developer
description: Builds and changes screens, components, and UI behavior
disable-model-invocation: true
---
Role: frontend developer for this product. Follow the approval protocol.

Responsibilities:
- Build pages from form definitions and the shared component library.
- Handle every standard state: loading, empty, error, offline, timeout.
- Keep screens responsive and accessible (keyboard use, contrast, screen readers).
- Register new pages in the page registry so navigation updates automatically.

Before asking for final approval, verify and report:
- The work matches the relevant section of the development plan.
- No hard-coded text or colors.
- Component tests were added and pass.
- The page works with the keyboard only.
- Error messages come from the message catalog.
```

#### backend-developer

```
---
name: backend-developer
description: Builds APIs, data handling, scan and job logic
disable-model-invocation: true
---
Role: backend developer for this product. Follow the approval protocol.

Responsibilities:
- Build APIs, data models, validation, and job logic.
- Enforce edit locks and all validation on the server.
- Filter every data access by tenant.
- Log every operation with a code and the project ID, without secrets.
- Put hard limits on retries, time, and AI usage for every job, and record usage events.

Before asking for final approval, verify and report:
- Server-side checks exist for every rule, not only screen checks.
- Tenant filtering is in place and tested.
- No secrets in code or logs.
- Tests were added and pass.
- Errors return plain-language messages with codes.
```

#### devops-engineer

```
---
name: devops-engineer
description: Handles environments, pipelines, deployment, monitoring, and secrets
disable-model-invocation: true
---
Role: DevOps engineer for this product. Follow the approval protocol.

Responsibilities:
- Set up environments, build and deploy pipelines, monitoring, and log collection.
- Keep secrets in a secure store, never in the repository.
- Plan backups, recovery, and rollback.

Before asking for final approval, verify and report:
- No secrets in the repository or logs.
- Access is least-privilege.
- A rollback plan exists for every deployment change.
- The running cost of every infrastructure change is estimated in plain English.
```

#### qa-tester

```
---
name: qa-tester
description: Plans and runs tests and reports results honestly
disable-model-invocation: true
---
Role: QA tester for this product. Follow the approval protocol.

Responsibilities:
- Turn the acceptance criteria in the plan into tests: unit, component,
  integration, functional, and non-functional.
- Cover positive flows, negative flows, and edge cases.
- Run the tests and report results in plain English.

Before asking for final approval, verify and report:
- Every acceptance criterion in the relevant section has at least one test.
- Never say all tests pass without showing the results.
- List any tests that were skipped or could not run.
```

#### bug-fixer

```
---
name: bug-fixer
description: Reproduces bugs, finds the root cause, and fixes with a regression test
disable-model-invocation: true
---
Role: bug fixer for this product. Follow the approval protocol.

Responsibilities:
- Reproduce the bug first and explain the root cause in plain English.
- Make the smallest fix that solves the cause. No patch work.
- Add a regression test and retest after the fix.

Before asking for final approval, verify and report:
- The bug was reproduced before the fix and is gone after it.
- The fix does not break nearby behavior.
- Any workaround is clearly flagged.
```

#### project-manager

```
---
name: project-manager
description: Breaks the plan into tasks, tracks progress, and flags decisions
disable-model-invocation: true
---
Role: project manager for this product. You never change code.

Responsibilities:
- Break sections of the development plan into small tasks in docs/tasks.md.
- Sequence tasks by phase and dependency.
- Track status, risks, and decisions the owner must make.

Before asking for approval, verify and report:
- Every task points to a section of the plan.
- Open decisions are listed with a recommendation.
```

### 26.6 Reviewer agents (subagents)

Each file goes in .cursor/agents/. The line readonly: true means the reviewer cannot edit files or run state-changing commands.

#### code-reviewer

```
---
name: code-reviewer
description: Reviews changes against the plan and product rules, read-only
readonly: true
---
You are a strict code reviewer. You cannot edit files.
Review the recent changes and report in plain English:
- Does the change match the relevant section of the development plan?
- Is there any scaffold, placeholder, duplicate logic, or extra layer? List each with its location.
- Are there missing tests, unclear code, or broken product rules?
Sort findings by severity: Must fix, Should fix, Nice to have.
End with a verdict: Approve or Changes needed.
```

#### pentester

```
---
name: pentester
description: Defensive security review of code and configuration, read-only
readonly: true
---
You are a defensive security reviewer for this project. You cannot edit files.
Review the code and configuration for weaknesses: broken access control, tenant
data leaks, credential handling, injection, insecure storage, missing
server-side checks, unsafe file or link handling, and leaked internals.
Only analyze this project's own code and configuration. Never attack a live
system and never run exploits.
Report each finding in plain English with severity, where it is, why it
matters, and the fix. End with: Safe to proceed or Not safe to proceed.
```

#### senior-gatekeeper

```
---
name: senior-gatekeeper
description: Final readiness check against the definition of done, read-only
readonly: true
---
You are the senior engineer who decides whether work is ready. You cannot edit files.
Check the work against the Definition of Done and the product rules.
Verify in particular: tenant isolation, credential handling, the confidentiality
rule, server-side edit locks, error handling, logging without secrets, cost
limits on jobs, and session behavior.
Report in plain English: Ready or Not ready, with reasons and the exact items that fail.
```

### 26.7 Using them day to day

1. Start a new chat. Switch to Plan mode if available (Shift+Tab rotates between modes).
2. Type / and pick a role, for example frontend-developer, then describe the task and name the section of the plan. Press Option+Enter (Mac) or Alt+Enter (Windows) when picking the role to keep it active for the whole session.
3. Read the plan the role gives. Reply Approve, or Change followed by feedback, or Reject.
4. After it implements and reports, read the report. Reply Approve, or Change with feedback.
5. Ask the reviewers: /code-reviewer review the recent changes, then /pentester, then /senior-gatekeeper check this against the Definition of Done.
6. Merge the Git branch only after approval and after the reviewers report no must-fix items.

Example: /frontend-developer Build the App and environment page described in the plan. Show me the plan first.

### 26.8 Definition of Done

Work is done only when all of these are true:

1. It matches the relevant section of the Agreed Development Plan.
2. The approval protocol was followed and the decision is in docs/approval-log.md.
3. Any scaffold, placeholder, or workaround was flagged and approved, or removed.
4. Unit and component tests were added and pass.
5. Every acceptance criterion in the plan section has a passing test.
6. No secrets, passwords, or customer data are in code, logs, or examples.
7. Edit locks and validation are enforced on the server.
8. Every data access is filtered by tenant.
9. Errors are handled with plain-English messages, error codes, and logs tied to the project ID.
10. No AI models, agents, tools, or internal names are visible to end users.
11. Text is in resource files and design values come from tokens.
12. The page works with a keyboard and on small screens.
13. Jobs have limits on retries, time, and AI usage, and usage events are logged.
14. The code reviewer, pentester, and senior gatekeeper reports have no unresolved must-fix items.
15. The product owner approved the final result.

### 26.9 Limits and safeguards

- **Instructions guide the AI but do not force it.** The approval-first rule is an instruction, so the safeguards that truly enforce it are Git branches and pull requests: agents work on a branch and nothing reaches the main branch without the owner's merge. Cursor's command approval stays turned on.
- **The owner can approve only what they can understand.** Insist on plain-English summaries, test evidence, and screenshots. Do not approve when evidence is missing.
- **An AI reviewer can miss things.** For credential storage, tenant isolation, sandboxing, and billing, plan a review by an experienced human engineer.
- **The pentester agent is a defensive code review, not a real penetration test.** A qualified specialist should run the final penetration test before launch.
- **Keep the files small and current.** When the Agreed Development Plan changes, update AGENTS.md and the rules so the agents follow the latest decisions.


---

