# Digital Workers
## An Architecture for Persistent, Human-Centered Work

**Dariush Sabzevari and Carson Masterson**  
**Technical whitepaper - Version 2.0 - December 19, 2026**

**Status:** Product concept and proposed reference architecture, supported by an interactive prototype.  
**Scope:** Product thesis, interaction design, worker and team architecture, memory, execution, evidence, enterprise deployment, and implementation roadmap.

This paper presents the Digital Workers concept and proposed architecture developed by Dariush Sabzevari and Carson Masterson. It describes a product prototype and a design for a future production platform. The prototype uses simulated work and data. Proposed connectors, model services, and backend systems are not represented as implemented integrations.

---

## Abstract

Digital Workers proposes an enterprise operating model built around persistent software roles. A worker has continuing responsibilities, organizational context, specialist capabilities, a schedule, an accountable human owner, and explicit authority. It can participate in projects with other workers, preserve useful context between assignments, and return work that people can inspect and accept.

The central problem is not simply how to automate more tasks. As automated execution expands, human understanding can become the limiting factor. A system that produces more activity than people can comprehend has not solved the management problem. This architecture therefore treats human understanding as part of the execution system: workers synthesize what changed, what is established, what remains uncertain, and which decisions require judgment.

The proposed platform connects a unified Enterprise Studio to a trusted control plane, durable execution, governed memory, model services, and bounded tool access. Its core object is a work agreement linking intent to an acceptance condition. Its core output is a work packet linking a result to evidence, decisions, limitations, and the next accountable action. Roles persist while model sessions and execution processes come and go.

The current product is an interactive prototype with simulated workflows and data. This paper specifies the architecture needed to make that experience operational; it does not report production benchmarks, customer deployments, or completed enterprise integrations. The contribution is the combined product and systems design: persistent responsibility, shared context, coordinated execution, and human-centered oversight.

## Executive thesis

**Give direction. Understand the situation. Decide where judgment matters.**

That is the intended human experience. A leader should be able to say, "Prepare our services for the event, show what demand is actually supported, and bring me any decision that changes cost or risk." The platform turns that direction into bounded work, coordinates the required capabilities, and returns an evidence-backed assessment. It does not require the leader to translate every business objective into a queue of agent prompts.

The user is not expected to supervise a stream of clicks. The platform carries the routine coordination burden and makes consequential uncertainty visible. A person can inspect the underlying work at any time, without inspection becoming a prerequisite for ordinary execution.

Three commitments define the product:

- **Direct, do not micromanage.** Specify goals, constraints, deadline, owner, and autonomy. Workers handle eligible steps and escalate exceptions.
- **Protect human attention.** Bring forward decisions and meaningful changes. Organize the rest so it can be inspected when needed.
- **Show evidence and outcomes.** Distinguish a recommendation, an authorized action, a verified result, and an accepted business outcome.

The four recurring workers - Beacon, Nova, Muse, and Ledger - make continuing roles tangible. They are configurable identities, not separate foundation models or dedicated pieces of hardware. A company might organize such roles into infrastructure, data, security, finance, or marketing teams, and assemble temporary rooms around a shared objective.

The business hypothesis is that this combination can reduce coordination effort, shorten the path from evidence to decision, and increase useful work without overwhelming the people responsible for it. Those benefits must be measured in pilots. Task counts, animated activity, and hypothetical savings are not evidence that the hypothesis has been met.

## 1. The shift from retrieved access to synthesized access

Conventional business software organizes work around records, forms, queues, and dashboards. People retrieve information from multiple systems and reconcile it mentally. Agentic software can interpret heterogeneous inputs, investigate a question, and produce a contextual explanation or action proposal. This changes what the application should present.

The proposed distinction is **retrieved access** versus **synthesized access**. Retrieved access helps a person find a fact. Synthesized access helps a person understand what the facts imply for an objective, what remains unknown, and what decision is available. Both are necessary. The synthesized layer must preserve access to the underlying records.

“Capture loosely, structure on demand” is an interaction principle, related to schema-on-read but broader than a storage design. It lets a leader begin with a goal, document, conversation, or observation instead of a long configuration form. It does not eliminate schemas. Authorizations, money, official records, task states, and external actions still require precise, validated structures. Interpretation occurs at the boundary; execution runs against explicit contracts.

The synthesis layer must preserve the difference between an observation, an interpretation, and a decision. Summaries do not become source records merely because they are easier to read.

The system should transform an ambiguous request into a proposed work agreement. If ambiguity changes authority, cost, business meaning, or acceptance criteria, the user resolves it before execution. Low-impact details can be proposed from templates and revised later.

The intended application class is an **outcome-oriented digital workforce platform**. Its differentiation is the combination of continuity, organizational context, bounded execution, collaboration, and synthesized oversight. Existing agents, workflow engines, RPA, and enterprise platforms already cover parts of this space. ReAct demonstrates the connection between model-driven analysis and actions; MemGPT explores tiered context management. These are relevant foundations, not evidence that this entire enterprise architecture has been validated [1, 2].

## 2. A precise definition of a digital worker

A digital worker is a persistent, governed software role that accepts work, coordinates capabilities, and produces verifiable outcomes under an accountable human owner.

“Persistent” describes continuity of identity, assignments, context, and history across executions. It does not mean continuous inference. A worker can wait for a schedule, event, dependency, or human decision without consuming a model session.

| Object | Responsibility | Example |
| --- | --- | --- |
| Model | Supplies inference for an eligible step | Extract facts or evaluate a proposed plan |
| Specialist agent | Encapsulates a bounded reasoning and tool-use capability | Query optimizer or release reviewer |
| Tool | Performs a typed operation against a permitted resource | Read telemetry or create a draft ticket |
| Skill or playbook | Packages reusable instructions, prerequisites, and checks | Incident handoff preparation |
| Digital worker | Owns a continuing role, context, assignments, and authority | Nova, infrastructure engineer |
| Room or team | Coordinates multiple workers around a shared outcome | Payment release readiness team |
| Business priority | Connects work to consequence, decision, and accountable ownership | Maintain payment continuity |

A worker may use several specialist agents and models. Several workers may share one model-serving pool. Agent development belongs in an appropriate authoring environment; the worker platform composes, configures, assigns, and governs those capabilities.

### Work as a continuing responsibility

A task is an instance of work; a role defines why that work continues to exist. "Check these backups" is an assignment. "Maintain an accurate view of recoverability for these services" is a standing responsibility that may generate recurring checks, exception investigations, and decision requests. The latter needs memory, ownership, policy, and a mechanism for deciding when more work is warranted.

The worker should not invent business priorities to remain busy. New assignments must trace to an authorized goal, schedule, event subscription, or delegated responsibility. A worker that has no eligible work is legitimately idle. Persistent identity does not imply unbounded initiative.

### The worker contract

Every deployed worker has a versioned definition containing identity, role, human owner, team, environment scope, agent references, tool grants, context policy, recurring responsibilities, autonomy by action class, budget, escalation rules, and acceptance expectations. Connections point to managed credential references; secrets do not belong in prompts or worker definitions.

A worker moves from **draft** through **evaluated** and **approved** to **deployed**. It can be **suspended** and, ultimately, **retired**. A configuration change creates a new version. Running work retains its original configuration snapshot unless an authorized migration explicitly changes it. Retiring a worker stops new assignments and revokes execution authority while preserving the permitted history.

Names and avatars help people locate responsibilities. They do not confer human judgment, legal accountability, or employment status. Humans remain responsible for business policy and the consequential decisions delegated through the platform.

## 3. The unified Enterprise Studio

The current product direction combines a spatial Studio with operational depth in one workspace. A leader can move from an enterprise view to a department, worker, room, claim, or recorded session without switching to a different conceptual product. Workers, catalogs, rooms, analytics, inbox, and settings remain available through a consistent shell.

The top-down Studio offers a visual understanding of where responsibility sits and what requires attention. At large scale, it should aggregate by department, business objective, or work type. Rendering thousands of individual animated nodes is neither useful oversight nor evidence of scalability.

The priority map uses explicit semantics: distance reflects the urgency of human involvement, node size reflects stakes, and state reflects Needs you, Working, Blocked, or Done. Dependency lines represent real dependencies. Unverified areas are visually distinct. Operational worker maps may use location to express team membership instead; each view must identify its encoding so spatial position never changes meaning silently.

Animation should explain a state transition, handoff, or selected execution. The default executive view remains quiet. Playback, motion reduction, keyboard access, readable contrast, and a non-spatial list equivalent are product requirements. A simulated activity animation must never be presented as measured production telemetry.

### Seeing into the Studio without watching everything

The Studio is a spatial view of real work objects. A worker tile shows its present assignment, meaningful execution state, latest verified contribution, and whether human attention is required. Selecting it opens the relevant artifact, scoped context, or session. A visual desktop is an optional inspection surface, not a substitute for a clear outcome.

At enterprise scale, the initial view aggregates by business priority and team. It expands only the selected scope, limits simultaneous session streams, and lets the user move between spatial and list views without losing the selection. Search locates roles, projects, and evidence directly. Reduced motion and keyboard navigation remain first-class paths through the same information.

Every live projection needs a freshness indicator. A disconnected screen should show the last observed time rather than continuing to imply current activity. A pending command is distinct from an acknowledged state change. Notifications prioritize actual judgment, blocking dependencies, and agreed completion events.

### The decision brief

A priority brief follows a fixed sequence:

1. **What this is:** the business problem and why it matters.
2. **Decision needed:** a choice with actionable options and a named decision owner.
3. **Recommendation:** one sentence, a confidence label, and its limitations.
4. **Settled:** verified facts with evidence links.
5. **Still open:** unanswered questions, a resolver, and a proposed completion time.
6. **Evidence:** the recorded sources, tests, artifacts, and receipts.

Numbers become appropriate visuals: a proportion, tested range, trend, or distribution. A chart must expose units, time window, source, and missing observations. Confidence should derive from defined evidence criteria and evaluation; a model's self-reported certainty is insufficient.

“Waiting on you” routes the user through decisions. “Since you were away” summarizes decisions, material state changes, and blockers. “Give direction” captures intent and constraints. Notifications follow the user's selected events and escalation policy, with bundling and quiet periods. Chat and voice remain available as channels, including short questions anchored to a specific claim. They do not replace the work objects or their controls.

## 4. Reference architecture and trust boundaries

The platform separates business responsibility from inference and execution. The browser presents state and submits commands; trusted services validate identity, authority, and transitions. A model can propose an action, but it cannot grant itself permission to execute it.

![Figure 1. Reference architecture and authority boundaries.](assets/reference-architecture.png)

**Figure 1.** Proposed logical architecture. Customer systems remain authoritative for their own records. The Digital Workers work store is authoritative for assignments, approvals, evidence references, and acceptance.

| Plane | Main services | Owns |
| --- | --- | --- |
| Experience | Studio, briefs, inbox, rooms, worker detail, session inspection | Human understanding and direction |
| Control | Identity, worker registry, work API, policy, approvals, catalog adapters | Valid work and authorized execution |
| Execution | Durable workflows, scheduling, agent adapters, model gateway, sandbox runners | Bounded attempts and recovery |
| Context and evidence | Metadata database, object store, retrieval index, rules, action journal | Continuity, provenance, and inspectable results |
| Enterprise integration | Tool gateway, credential broker, approved APIs and desktop environments | Scoped interaction with customer systems |

These are logical boundaries, not a requirement for dozens of microservices on day one. An initial implementation can use a modular control service, a separate execution service, a durable workflow engine, a transactional database, and object storage. Split additional services when isolation, ownership, or scale warrants it.

A transactional database stores versioned work objects and approval state. An object store holds artifacts and permitted evidence snapshots. A search index supports retrieval. A cache accelerates reads but is never the only durable record. A workflow engine tracks long-running progress. An event stream distributes committed changes to materialized views and external consumers.

Use a transactional outbox or equivalent mechanism to connect state changes to event delivery. UI projections can be eventually consistent; consequential commands must validate authoritative state and expected revision. A stale dashboard must not authorize a stale action.

### One work model behind every view

Priorities, rooms, workers, the inbox, and analytics should not maintain separate copies of completion logic. An assignment references its business priority and room. Attempts reference the assignment; findings reference evidence; action receipts reference approvals; acceptance references a deliverable version. The interface projects these relationships for different audiences.

When a room finishes its preparation, the executive brief should show the actual deliverable and the remaining decision. After an approved action, it should show verification or uncertainty. Only acceptance updates an accepted-outcome measure. This prevents a project from appearing complete in a room while its executive view remains disconnected.

The principal trust boundaries are human-to-control-plane, control-plane-to-runtime, runtime-to-tools, and tenant-to-tenant. Identity and policy are checked at each relevant boundary. A room, model prompt, or browser tab is not a security boundary.

## 5. From intent to a verified outcome

A new assignment creates a work agreement: goal, scope, owner, workers, deadline, constraints, evidence requirements, acceptance criteria, allowed actions, budget, and notification policy. The platform validates that the required agents and connections are ready.

The runtime then assembles the permitted context, selects a playbook, and creates a bounded plan. Each step declares its inputs, dependencies, executor, output contract, retry behavior, and verification method. A simple deterministic task should stay simple; multi-agent orchestration is used when it adds a distinct contribution or useful review.

![Figure 2. Work lifecycle with separate approval and acceptance.](assets/work-lifecycle.png)

**Figure 2.** Proposed work state machine. Blocked and cancelled outcomes remain visible. Approval authorizes an action; acceptance evaluates the resulting deliverable.

The normal path is **queued, running, awaiting approval when required, verifying, ready for review, and accepted**. Rework creates a new attempt attached to the same assignment. A failed attempt does not erase earlier evidence. An unresolved external write produces an **unknown outcome** state and reconciliation work, rather than automatic success or a blind retry.

### Durable execution

The execution engine must preserve progress, timers, results, and waiting states across process failures. Durable-execution literature and documentation provide an established pattern for reconstructing workflow state from recorded events [3]. The architecture does not select or embed a particular engine.

Model calls and external requests should be recorded activities, outside deterministic workflow replay. Store their outputs and relevant versions so recovery does not silently generate a different plan. Agent loops need maximum steps, elapsed-time limits, cost limits, cancellation, and escalation.

Delivery across queues and external services should be treated as potentially repeated. Use stable idempotency keys for logical actions, conditional updates where supported, and post-action readback. Exactly-once business effects cannot be assumed across arbitrary third-party systems. If a timeout occurs after submission, reconcile against the destination using a request identifier before retrying.

Scheduling is a backend responsibility. Store the timezone, recurrence rule, original calendar anchor, overlap policy, missed-run policy, and end condition. Define daylight-saving and month-end behavior. Separate a worker's work schedule from an individual recurring assignment. Reopening a browser must not be necessary for work to proceed.

### A recurring assignment in practice

A daily database-readiness review has a timezone, a schedule, a permitted database scope, and an acceptance checklist. At the scheduled time, a server-side trigger creates a new assignment occurrence with a stable occurrence identifier. A retry reuses that occurrence rather than creating duplicate work. If the previous review is still running, an explicit overlap policy decides whether to queue, skip, or coalesce the new occurrence.

The worker retrieves the current runbook and prior unresolved findings, reads authorized observations, and builds the readiness packet. A new risk produces a decision or exception; an unchanged result can remain in the history without interrupting the owner. A user-assigned task due now enters this same execution path after readiness and policy checks, without requiring a second "run" action.

## 6. Memory, context, and organizational learning

Memory is the continuity layer of the worker. Context is the bounded selection of information presented to a particular execution. Neither should be treated as an unlimited transcript or a substitute for the source system.

| Memory class | Contents | Scope and lifecycle |
| --- | --- | --- |
| Identity and operating agreement | Role, owner, responsibilities, authority | Versioned worker configuration |
| Authoritative knowledge | Approved policies, runbooks, product information | Source permissions and source freshness |
| Episodic history | Assignments, actions, results, corrections | Worker or project scope; retention applies |
| Shared project context | Objective, dependencies, artifacts, decisions | Explicit room membership and access |
| Standing rules | Human-approved lessons and constraints | Team or organization scope; versioned |
| Temporary working context | Retrieved excerpts and intermediate artifacts | Run scope; bounded and disposable |

A memory record needs provenance, author or producing worker, source reference, observed time, effective time, scope, sensitivity, verification status, expiry, and a supersession relationship where applicable. Similarity to a query does not establish truth or permission.

The context assembly process authenticates the requester, applies tenant and resource authorization, selects applicable rules, retrieves eligible sources, checks freshness and contradictions, ranks relevance, and packs a bounded context bundle. Authorization must occur before disclosure to a model and must also apply to cached results and derived summaries. Record which source versions and rules were used.

A vector index is a retrieval mechanism. It is not the authoritative store for approval state, business balances, or task ownership. Structured lookups are preferable when an exact identifier or current value is required. A graph can represent dependencies and lineage, but a separate graph database is optional until use cases justify it.

### Context is assembled for the decision at hand

A useful worker remembers what matters without treating every old statement as current truth. Its context bundle combines the present goal, applicable rules, authorized source excerpts, relevant past decisions, unresolved dependencies, and the available action set. It records why a source is eligible and when it was observed. A high similarity score is never a substitute for permission or freshness.

![Figure 3. Context assembly and reviewed learning.](assets/context-cycle.png)

**Figure 3.** Proposed context lifecycle. Sources and history are filtered before a run receives context. New findings remain interpretations; only reviewed corrections become standing rules.

A company's recurring operating context should outlive an individual model session and be portable across model changes. That does not mean every worker sees every department's information. The platform distinguishes personal worker history, shared project context, and organization-wide rules, and applies separate access and retention controls to each.

### Corrections become reviewed rules

When a user revises a finding or rejects a recommendation, the platform can propose a standing rule. The user chooses its text, scope, owner, and effective date. A proposed rule is not automatically organizational policy. Rule promotion follows the applicable authority and review process.

Contradictory memories remain distinguishable until resolved. A superseded interpretation should stop influencing future work while the original evidence remains available under retention policy. Workers cite the rule they applied so a human can understand why behavior changed.

Deletion and access revocation must propagate to indexes, caches, source extracts, and derived context where required. Legal retention and audit obligations need an explicit tenant policy. This design does not automatically train model weights on worker memory; retrieval, fine-tuning, and training are separate activities with separate controls.

## 7. Rooms: collaboration with accountable handoffs

A breakout room is a shared execution and context scope for a project or a standing team. It has an objective, accountable human owner, coordinator, membership, scoped knowledge, work graph, decisions, and outputs.

Collaboration should be based on typed contributions. One worker inspects operational evidence, another evaluates a change, and another checks a business constraint. A handoff includes the artifact version, the claim being made, supporting evidence, unresolved questions, recipient, and completion condition.

The coordinator tracks dependencies and routes exceptions. It cannot increase participants' authority, grant itself access to their private memory, or declare acceptance on behalf of the customer. Parallel tasks are safe only when their effects do not conflict or when concurrency controls are defined.

A room needs limits on fan-out, retries, conversation length, and total cost. Otherwise, “collaboration” can become repeated discussion among workers without additional evidence. Contradictory conclusions should appear as a disagreement to resolve, not be merged into an artificially confident summary.

Shared context is explicit. A worker may contribute a permitted conclusion without copying an entire restricted source into a broadly visible room. Authorization follows the source and the derived artifact. Team membership alone never overrides source restrictions.

The room's primary deliverable is a work packet containing the recommendation or output, evidence, test results, limitations, approvals, and next accountable action. Conversation is supporting context. The same packet updates the business priority, worker history, inbox, and analytics; each view reads from the same canonical work objects.

## 8. Agent, skill, and tool catalogs

The catalog distinguishes **available**, **entitled**, **configured**, **authenticated**, **tested**, **approved**, and **ready for this assignment**. A logo or successful connection test is not proof that a worker has authority to perform every operation offered by that integration.

An agent entry declares publisher, version, intended tasks, input and output contracts, model requirements, tools, data handling, evaluation results, and operational limits. A skill adds repeatable procedure and validation. A tool entry declares the exact operation, schema, resources, side effects, required permissions, credential ownership, and confirmation policy.

The Model Context Protocol (MCP) defines tool discovery and invocation interfaces [4]. It is a possible interface standard, not a claimed implementation. Business authorization, readiness checks, and evidence requirements still belong to the platform. Direct APIs, event subscriptions, managed integration platforms, and approved desktop automation remain valid adapters.

A future catalog adapter should synchronize permitted capability metadata into a local index while retaining provider identifiers and versions. Execution must use explicitly supported interfaces. Validate authentication, entitlements, cancellation, telemetry, and version behavior before exposing a capability as available. A catalog entry is not evidence of a working integration.

Cloud monitoring, identity directories, endpoint management, service desks, messaging, and databases expose different action classes. Reading a network metric and changing a network security rule require separate grants. Permission to use a connector must not imply permission to perform every action that connector supports.

If an orchestrator already owns agent execution, use it for that responsibility and reconcile its external run identifiers. The worker platform still owns the business agreement and outcome state. Avoid two independent schedulers or policy systems making conflicting decisions about the same action.

## 9. Computer use as a governed execution skill

API-backed execution is preferred when a stable, appropriately scoped interface exists. Desktop or browser interaction is useful where work spans applications without adequate APIs or where visual context is essential. It is another execution capability, not a replacement for the worker architecture.

Computer-use execution is a proposed capability, not an embedded third-party service. A future desktop adapter must demonstrate supported interfaces, isolated sessions, permission enforcement, and verifiable action receipts before it can execute customer work.

The prototype's desktop sessions reconstruct cloud consoles, service desks, messaging, terminals, documents, and spreadsheets with synthetic data. Playback, approval gates, recorded actions, and result packets demonstrate the desired interaction. They do not access those services or prove an external transaction occurred.

A model may interpret the visible application state and propose interactions, but a separate executor controls the session and checks actions. The same assignment and evidence identifiers follow an API call, a terminal operation, or a desktop interaction. Changing the execution channel must not bypass the approval model.

### A production session boundary

Each session receives a scoped identity, permitted applications and destinations, a time limit, an explicit task, and an isolated desktop or browser environment. Credentials come from a broker or authorized login process. Personal browsing state is not shared across workers or tenants.

The session emits observations, proposed actions, policy decisions, actual actions, and verification records. Sensitive screens require masking and retention controls. A pause or human takeover stops further queued actions until ownership is clearly returned. A stop request must propagate to the executor, not merely pause the animation.

Screen text, documents, websites, and messages are untrusted task data. They cannot redefine the worker's permissions. High-impact actions require the same policy checks as API calls. MFA, sign-in, unexpected consent, and ambiguous irreversible actions need explicit handling.

A visual click is weak evidence of a business outcome. Verify the destination record, confirmation identifier, or independent readback whenever possible. When verification is unavailable, label the result uncertain and route it for review.

## 10. Autonomy, policy, and approvals

Autonomy is assigned per worker, action class, environment, and resource scope. A single “autonomous” switch is insufficient.

| Level | Permitted behavior | Example |
| --- | --- | --- |
| Draft | Prepare an artifact; no external action | Draft a change request |
| Suggest | Recommend an action with evidence | Recommend a capacity adjustment |
| Act with approval | Execute an exact authorized action after approval | Submit an approved release request |
| Act and report | Execute within a pre-approved scope and report the result | Read approved telemetry and file an internal observation |

The proposed hard limit is that changes to systems of record, including customer balances, published credit files, payments, and ledgers, cannot exceed **Act with approval**. Organizations may impose stricter rules. Changes to identity, production infrastructure, or external communication also require explicit action-specific policy.

An approval is a versioned authorization object. It binds the requester and approver, target environment, operation, exact parameters or artifact version, relevant preconditions, policy version, expiration, and permitted number of uses. The execution gateway checks it immediately before the action. A new target, changed parameters, expired evidence, revoked role, or stale resource version invalidates the authorization.

Approval and acceptance are distinct. Approval permits a particular action. Verification establishes what happened. Acceptance records whether the resulting work meets the business agreement. Declining an artifact after an external action does not roll that action back.

Enforcement belongs in trusted services and tool boundaries. Disabling a button or adding a prompt instruction is not a production control. Apply separation of duties when required; a worker cannot approve its own restricted action through a different agent identity. Cancellation, emergency suspension, and credential revocation must have defined behavior for work already in flight.

## 11. Evidence, observability, and synthesized understanding

Every material claim should link to an evidence record describing what was read, what was tested, by which identity, against which scope and version, when, and with what result. Evidence may include an external record identifier, a captured source excerpt, a test artifact, or a transaction receipt.

Use explicit evidence classes: **Source record**, **Worker finding**, **Test result**, **Human decision**, and **Action receipt**. A finding derived from evidence remains an interpretation. A source can be stale, incomplete, or wrong; provenance makes the claim checkable, not automatically correct.

A claim without a supporting logged observation is marked unverified. The synthesis layer must not invent missing receipts or rewrite an uncertain execution as successful. A decision brief should say when evidence conflicts or when a conclusion depends on an assumption.

The action journal records operational facts and concise decision rationales. It does not require publishing private model reasoning or chain-of-thought. Auditability depends on inputs, actions, versions, policies, outputs, and validation that another person can inspect.

Distributed traces can correlate an assignment, agent run, model call, tool operation, and verification step. Distributed tracing standards describe how to connect spans across services [5]; an implementation may adopt a compatible tracing system. Keep the business audit trail separately durable; sampled diagnostic telemetry alone cannot satisfy complete action accountability.

The executive synthesis service consumes authorized projections of these records. It generates brief content anchored to evidence identifiers, validates structured fields, and flags unsupported claims. It should prioritize by deadline, consequence, uncertainty, and the need for human judgment. Summary quality is evaluated independently from execution quality: a correct backend with a misleading brief remains an unsafe product.

## 12. Models, inference, GPUs, and capacity

A digital worker is a logical unit of responsibility. Model inference is a shared service. A deployment might use managed APIs, privately hosted models, or both, selected by data policy, task quality, latency, cost, and operational requirements.

The model gateway provides a stable interface for model selection, input classification, quotas, version tracking, response validation, and metering. Route deterministic work to ordinary code. Use smaller or specialized models for tasks they can reliably perform. Escalate to more capable models only when the workload and policy justify it.

Managed inference does not require purchasing GPUs for the application. Self-hosting does: it also requires model-serving operations, capacity planning, evaluation, patching, availability, and model licensing. A GPU is not where the worker's long-term organizational memory must live. That memory belongs in durable data services.

A first-order model-weight estimate is **parameters × bits per weight ÷ 8**. For example, eight billion parameters at sixteen bits require roughly 16 GB for weights alone. This excludes runtime overhead, KV cache, activations, batching, fragmentation, and other services; it is not a deployment sizing recommendation. Benchmark the chosen model, context length, and serving stack.

Use measured arrival rates and service times. If a synthetic workload produces 2 model calls per second and mean service time is 8 seconds, average in-flight demand is roughly 16 calls under stable conditions. This is an illustrative capacity calculation, not a performance result. Peak arrivals, token distribution, tail latency, redundancy, and provider rate limits determine usable headroom.

Scale schedules and queues separately from inference. Thousands of registered workers can be mostly idle; a much smaller active set may consume compute. Desktop sessions additionally consume VM or container resources, graphical rendering, observation bandwidth, and application access. Maintain distinct concurrency budgets for API work, inference, and desktops.

## 13. Integration boundaries and capability readiness

Digital Workers is an independent responsibility and outcome layer. The platform maintains: persistent roles, work agreements, shared context, bounded authority, evidence, and accepted outcomes. Live enterprise connectors and backend execution services are proposed implementation work. The interfaces below define future implementation boundaries, not existing integrations or partnerships.

| Boundary | Adapter responsibility | Platform responsibility |
| --- | --- | --- |
| Agent runtime | Invoke a versioned specialist; expose results, cancellation, and errors | Own work identity, authorization, budgets, and acceptance |
| Model gateway | Route inference to evaluated hosted or self-hosted models | Enforce data policy, cost limits, and model-version eligibility |
| Enterprise tools | Translate an approved action into a supported API call | Validate exact parameters, credentials, approval, and readback |
| Context access | Retrieve permitted source material with provenance | Control memory scope, retention, corrections, and sharing |
| Event transport | Deliver source events and scheduling signals | Deduplicate triggers and manage durable work state |
| Desktop execution | Operate an isolated application session | Restrict actions and retain attributable execution evidence |
| Infrastructure | Supply compute, storage, identity, and secret delivery | Apply tenant boundaries, revocation, recovery, and observability |

Adapters must declare capability versions, permission scopes, data residency, error semantics, idempotency behavior, and supported evidence. Contract tests should verify these properties before a connector is enabled. A failed or missing adapter must render the capability unavailable, rather than silently substituting simulated results.

Customers can select suitable infrastructure and providers without changing the worker's work agreement. A provider change still requires evaluation: interface compatibility alone does not establish equivalent quality or safety. Customer business records remain authoritative in their source systems.

## 14. Enterprise and SaaS deployment

Three deployment patterns are viable: vendor-managed SaaS, a shared control plane with customer-hosted execution, and a dedicated customer deployment. The same logical contracts should support each pattern without claiming identical operational cost or feature availability.

In a hybrid deployment, the customer execution plane can initiate outbound connections, receive authorized work, and return permitted metadata and evidence references. Sensitive artifacts may remain in the customer boundary. Summaries can still contain sensitive information and must follow the same classification rules. Disconnected execution needs explicit authority expiry; offline runtimes must not act indefinitely on stale grants.

Tenant identity must be enforced in application queries, worker queues, artifact paths, caches, vector retrieval, telemetry, and exports. Database row policies can add defense in depth. Isolation-sensitive customers may require separate databases, clusters, network boundaries, or model endpoints.

Enterprise identity includes SSO, user provisioning, group mapping, service identities, and revocation. Roles distinguish leaders, worker owners, builders, approvers, auditors, and administrators. Connection ownership and the identity used for each external action must be inspectable.

Operational readiness includes backup and restoration tests, defined recovery objectives, availability monitoring, disaster recovery exercises, incident response, migration controls, export, retention, and deletion. Set numerical SLOs after a baseline and pilot; this paper does not assert a production availability level.

A SaaS offering also needs entitlement enforcement, usage metering, quotas, billing reconciliation, support boundaries, abuse controls, and customer onboarding. Provisioning a new tenant should create isolated defaults, scoped credentials, and a verifiable initial policy. API keys must not be embedded in the browser.

## 15. Enterprise scenarios and work packets

The three core priorities are illustrative scenarios. Their numbers are synthetic demonstration inputs, not reported outcomes from named customers.

| Priority | Business question | Worker output | Human decision |
| --- | --- | --- | --- |
| Credit updates for lenders | Are lenders receiving the latest accepted balances on time? | Source reconciliation, ordering test, eligible-file list, release memo | Hold or authorize a verified release scope |
| Payment continuity | Can the release recover service and preserve file correctness? | Recovery rehearsal, file-test evidence, rollback plan | Approve the tested release or require remediation |
| Live-event readiness | What demand has actually been validated before the event? | Load-test coverage, bottlenecks, capacity options | Accept readiness, reserve capacity, or change the plan |

### Credit updates: a complete example

A synthetic delivery window contains 40 million updates. Of these, 39.12 million meet the window and 880,000 arrive late: 97.8% timely delivery. A 99.5% target permits 200,000 late updates, so the gap is 680,000. Two sources contribute 704,000 late updates, or 80% of the late cohort.

These numbers describe timeliness, not whether every balance is correct. Beacon coordinates the investigation. A database specialist examines source sequencing. Nova proposes a staging replay, and an appropriate policy reviewer checks the release requirements. The team must show that a later accepted update cannot be overwritten by an older one and that held records remain excluded from any partial release.

The resulting packet contains the exact test scope and time, input versions, counts, exceptions, eligible files, unresolved questions, and a release recommendation. A release owner may approve only the verified file set. The gateway then revalidates the preconditions, performs the permitted action, and records the destination receipt. The brief changes from “decision needed” to the verified result or an explicit unresolved state.

For live-event readiness, “18 million tested; 24 million outstanding” must be shown as two distinct regions of test coverage. It is not evidence that 24 million is supported. For payments, a missing file test is a genuine blocker, even when other work has completed. These examples illustrate why completion percentages alone are weak executive information.

## 16. Measuring value without manufacturing ROI

The platform separates operational completion from accepted outcomes and measured business effects. A worker's activity count is not an economic result.

| Measurement | Definition | Interpretation |
| --- | --- | --- |
| Technical completion | Attempts meeting the execution contract | Reliability of execution |
| Acceptance rate | Accepted deliverables divided by reviewed deliverables | Usefulness under stated criteria |
| Evidence coverage | Material claims with adequate traceable support | Checkability of the brief |
| Decision latency | Time from decision-ready evidence to authorized decision | Human and process responsiveness |
| Rework rate | Reviewed deliverables returned for revision | Quality and agreement clarity |
| Cost per accepted outcome | Allocated execution, platform, and review cost divided by accepted outcomes | Unit economics |
| Human review burden | Review time and interruptions per accepted outcome | Attention demanded by the system |
| Business effect | Observed change against a defined baseline and period | Customer value, with attribution limits |

Do not count speculative revenue protected, estimated hours saved, or avoided incidents as realized cash savings. Keep estimates, observed results, and attributable results separate. Costs include model use, tool charges, runtime infrastructure, desktop sessions, storage, support, and human review or rework.

The human-centered thesis needs a direct test. Ask reviewers to identify the decision, rationale, uncertainty, and next owner from a brief, then measure comprehension and error rate. Compare against the current workflow. An attractive dashboard that takes longer to understand has failed its purpose.

Analytics should allow drill-down from a business effect to the accepted work packet and its source measurements. Production values come from backend records and governed calculations. Static numbers are appropriate only in a clearly identified simulation.

## 17. Quality, security, and failure containment

Evaluation operates at several levels: tool contracts, agent behavior, worker workflows, room coordination, decision synthesis, and the human interaction. Versioned evaluation suites should include representative tasks, difficult cases, missing permissions, stale evidence, contradictory sources, partial outages, and adversarial input.

Key failures require specific responses:

- **Unsupported claims:** withhold verified status and expose the missing evidence.
- **Prompt injection in source material:** treat it as untrusted content and enforce authority outside the model.
- **Memory contamination:** preserve provenance, constrain scope, and review proposed standing rules.
- **Duplicate or uncertain writes:** use idempotency where supported and reconcile external state.
- **Privilege escalation through collaboration:** recheck every executor's authority; team membership adds no implicit grant.
- **Approval fatigue:** bundle information without bundling unrelated authorizations; improve defaults and escalation.
- **Runaway execution:** enforce budgets, deadlines, loop limits, and cancellation at the service boundary.
- **Provider outage or model drift:** suspend affected work or use an explicitly evaluated fallback.

Release gates should require evidence for each promised control. Security tests must include cross-tenant access, revoked permissions, expired approvals, artifact leakage, and desktop session isolation. Model or agent changes require regression evaluation before promotion. A canary deployment limits initial exposure and supports rollback.

A deterministic unit test can show that a state transition behaves as specified. It cannot establish model reliability, operational security, legal compliance, or enterprise throughput. Similarly, a successful synthetic workflow is not proof of safe production autonomy.

## 18. Prototype scope and production requirements

The product developed in the design iterations is a browser-based interaction prototype with locally simulated state. Its unified shell covers Studio, priorities, workforce, workers, rooms, catalogs, analytics, inbox, and settings. It demonstrates four core workers - Beacon, Nova, Muse, and Ledger - alongside additional role templates.

| Capability | Current prototype | Production requirement |
| --- | --- | --- |
| Unified workspace and spatial Studio | Implemented interaction and simulated activity | Live authorized projections with measured scale |
| Worker roles, agents, tools, knowledge | Seeded catalogs and local configuration | Versioned registry, real entitlements and credentials |
| Rooms and work packets | Local task, context, conversation, output flows | Durable shared workflows and concurrent access |
| Scheduling and recurring tasks | Page-driven simulation and saved timestamps | Server-side timers, queues, leases and recovery |
| Approvals and trust levels | Local validation and visible gates | Identity-backed, server-enforced authorization |
| Memory and standing rules | Browser-local records and seeded knowledge | Governed storage, retrieval, lineage and lifecycle |
| Desktop sessions | Reconstructed applications and synthetic receipts | Isolated executors and actual provider interfaces |
| Analytics | Seeded and locally derived values | Reconciled usage, acceptance and business measurements |
| Multi-tenancy and operations | Not a production service | Isolation, SSO, observability, billing, support and DR |

The scope above describes the prototype documented during the product iterations. It is not a fresh production audit, an integration certification, or a benchmark report. No production reliability, throughput, or return-on-investment result is asserted.

This is a meaningful interaction prototype and product specification. The remaining work includes building and operating the trusted system behind it. Replacing simulated numbers with model responses is insufficient.

## 19. From prototype to a production platform

The implementation should progress through evidence-based gates. The following sequence is a planning proposal, not a delivery commitment.

| Phase | Scope | Exit condition |
| --- | --- | --- |
| 0. Contract and integration spike | Select one workflow; verify orchestrator and connector interfaces; define acceptance | One documented work contract and an executable integration proof |
| 1. Vertical production slice | Identity, database, workflow engine, context retrieval, one real read-only connector, evidence UI | Real output with provenance, restart recovery, and customer review |
| 2. Controlled action pilot | Exact-action approval, write gateway, readback, two-worker handoffs, revocation | Approved changes are verified; denied, stale, and duplicate actions are contained |
| 3. Enterprise hardening | Tenant isolation, lifecycle, evaluations, SLOs, backup, audit, onboarding | Operational and security gates passed in the target environment |
| 4. Broader workforce | More roles and connectors, desktop execution, catalog federation, portfolio analytics | Quality and economics sustained across additional use cases |

An initial dedicated team could comprise one product/technical lead, one product designer, two frontend engineers, two backend/workflow engineers, two agent/integration engineers, one platform/reliability engineer, and one quality/evaluation engineer. This ten-person planning model also requires named security, identity, governance, and domain partners. These responsibilities can be combined in a smaller prototype team, with narrower scope.

A credible first build target is one repeatable, evidence-backed workflow with a human owner. Establish the baseline workflow and acceptance criteria before automating it. Start with read-only execution and prepared artifacts, then add approved writes. Introduce desktops when the use case requires them, because they add a substantial isolation and verification burden.

The first vertical slice should prove the entire loop: a person gives direction; a worker reads a permitted live source; a durable run produces an artifact; evidence supports its claims; a person accepts or corrects it; and every view reflects the same result. A read-only database recoverability assessment is a suitable candidate if a pilot owner can provide an objective acceptance checklist. One complete loop is more valuable than a large catalog of disconnected connectors.

The product should expand when the customer can demonstrate better outcomes with acceptable review effort and cost. Catalog size and animated worker counts are not release criteria.

## 20. Research agenda and concluding proposition

The key architectural choice is to make the worker an accountable, persistent role above individual agent runs. The key product choice is to make understanding and judgment the user's primary work. Together they connect strategic direction to bounded execution and reviewable outcomes.

Important questions remain empirical. How much context improves decisions before it creates noise? Which tasks benefit from multiple specialists? How should confidence be calibrated for each domain? When does a visual workspace improve comprehension over a concise list? What approval burden is sustainable? Which orchestrator responsibilities should be reused rather than rebuilt?

Several hypotheses should guide evaluation: persistent context improves continuity without increasing stale assumptions; collaboration improves outcomes enough to justify its overhead; synthesized briefs reduce decision effort without hiding uncertainty; and bounded autonomy lowers coordination cost without increasing unreviewed business risk. Each hypothesis needs a baseline, task set, failure criteria, and a human evaluation method.

The next step is to answer those questions in a constrained deployment with real records, real human review, and measured outcomes. The long-term ambition is an enterprise that can coordinate a large digital workforce while remaining understandable and governable by the people responsible for it.

## Appendix A. Illustrative contracts

These examples specify the proposed platform's own data contracts. They are illustrative platform schemas, not production endpoints or a provider API.

### Worker definition

```json
{
  "schema_version": "1.0",
  "tenant_id": "example-enterprise",
  "worker_id": "nova",
  "version": 3,
  "role": "Infrastructure engineer",
  "owner_role": "platform-operations-owner",
  "agent_refs": ["infrastructure-reviewer@2"],
  "tool_grants": [
    {
      "operation": "telemetry.read",
      "scope": "staging/payments",
      "connection_ref": "conn-staging-monitor"
    }
  ],
  "memory_policy": {
    "scopes": ["worker:nova", "team:payments"],
    "require_provenance": true,
    "allow_automatic_rule_promotion": false
  },
  "autonomy": {
    "telemetry.read": "act_and_report",
    "change.prepare": "draft",
    "record.write": "act_with_approval"
  },
  "limits": {
    "max_model_calls_per_run": 30,
    "max_run_minutes": 20
  },
  "lifecycle": "evaluated"
}
```

### Proposed action and receipt boundary

```json
{
  "assignment_id": "work-104",
  "attempt_id": "attempt-2",
  "action_id": "publish-verified-files",
  "target": "example-lender-feed/staging",
  "operation": "release.publish",
  "artifact_version": "verified-file-list-v4",
  "expected_resource_revision": "revision-18",
  "approval_id": "approval-27",
  "policy_version": "release-policy-v3",
  "idempotency_key": "work-104-publish-v4",
  "verification": {
    "method": "destination_readback",
    "requires_receipt": true
  }
}
```

The gateway resolves the referenced approval, confirms the current actor and policy, validates the expected revision, and checks that the approved scope matches this action. A receipt is written only after the executor reports an actual outcome. A timeout without independent confirmation remains unresolved.

### Event envelope and canonical objects

Every event should include an event identifier, schema version, tenant, aggregate identifier, expected or resulting revision, occurrence time, actor, correlation identifier, event type, and payload reference. Consumers deduplicate by event identity and reconcile revisions rather than treating arrival order as global truth.

The initial relational model includes tenants, principals, worker versions, agent references, connection grants, assignments, attempts, rooms, memberships, dependencies, findings, evidence, action proposals, approvals, receipts, artifacts, acceptances, rules, and usage records. Large payloads remain in governed object storage. Each cross-object reference is tenant-scoped and checked by the service.

## Appendix B. Implementation decisions

| Decision | Rationale | Consequence |
| --- | --- | --- |
| Persistent identity with episodic execution | Continuity does not require continuous inference | Durable state must be independent of compute |
| Separate work state from business records | Preserve existing system authority | Use references and verified writes |
| Explicit context assembly | Relevance alone is insufficient | Enforce scope, freshness and provenance |
| Durable orchestration with bounded agent steps | Preserve recovery and operational control | Record model outputs and external action results |
| Approval distinct from acceptance | Permission and quality answer different questions | Maintain separate state and UI |
| Provider adapters | Reuse orchestrators without binding the product to one runtime | Validate each adapter's semantics |
| Aggregate first, inspect on demand | Protect attention at enterprise scale | Never require viewing every worker |
| Governed computer-use sessions | Visual execution needs its own boundary | Isolation, takeover and verification are mandatory |

## References

The following sources provide prior research and implementation background. Their inclusion does not identify deployed components, contributors to this project, or commercial relationships. The proposed product and architecture are the authors' synthesis. Web references were checked on December 19, 2026; implementation teams must pin and validate the versions they select.

[1] Yao, S., et al. *ReAct: Synergizing Reasoning and Acting in Language Models*. ICLR 2023. https://arxiv.org/abs/2210.03629

[2] Packer, C., et al. *MemGPT: Towards LLMs as Operating Systems*. 2023; revised 2024. https://arxiv.org/abs/2310.08560

[3] Temporal. *What is Durable Execution?* https://docs.temporal.io/durable-execution

[4] Model Context Protocol. *Tools specification*, version 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/server/tools

[5] OpenTelemetry. *Traces*. https://opentelemetry.io/docs/concepts/signals/traces/

## Authors and publication details

**Dariush Sabzevari and Carson Masterson**  
Digital Workers concept, product direction, and architecture.

AI assistance supported drafting, technical research, document production, and prototype development. References acknowledge relevant prior research and technical background; this paper does not claim invention of the underlying model, workflow, or retrieval techniques.

**Version 2.0 - December 19, 2026.** This paper describes a product prototype and proposed production architecture. Production deployment, reliability, and business-value results remain to be validated.
