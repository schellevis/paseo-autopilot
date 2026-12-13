# Model routing

Runtime discovery is authoritative. Never launch a remembered model, mode, thinking level, or profile name without confirming that the current Paseo installation exposes it. Exposure is not entitlement: discovery must also establish whether the signed-in account may actually run the model, and every launch must be confirmed to have started. See "Model availability" and "Launch verification" in `paseo-runtime.md`.

## Precedence

Resolve each role in this order:

1. the user's explicit role-to-model mapping, provided the requested choice exists now;
2. a matching configured Paseo profile and its human-authored notes;
3. current discovered capabilities matched to the role;
4. the role requirements below, matched against discovered capabilities.

Use this order to build the proposal table shown in intake step 3 (`intake.md`). The user's answer sets `config.routing_mode`:

- `confirmed`: the user accepted the proposed table as shown;
- `explicit`: the user replaced one or more cells or supplied a full mapping;
- `automatic`: the user explicitly delegated routing to the orchestrator, or the run is genuinely non-conversational.

In `confirmed` and `explicit` mode every routing row, including its fallback chain, carries `approved_by: user`, and the run may not leave `INTAKE` until all six required roles (`spec-reviewer`, `plan-reviewer`, `builder`, `verifier`, `repairer`, `spike`) have an approved row. `validate_run.py` enforces this.

If an explicit choice is unavailable, do not silently substitute. Report the discovery result and ask again in a conversational run; an unattended run records the unavailable mapping and uses the already-authorized automatic policy only when the user allowed fallback.

An empty profile list, no matching profile, or a CLI-only host without profile access is not an error; record that fact and continue with current discovered capabilities at precedence 3.

Persist three separate facts for every choice: Paseo transport/provider, underlying model vendor and account/quota scope, and exact actual model ID. The second is one value in the `<vendor>:<account-key>` form defined in `artifacts.md`, and it names an account, not just a vendor: where one vendor is signed in several times, each login is its own quota window. OpenCode is a transport/provider, not a model family; routing through it does not by itself provide vendor diversity.

## Role requirements

- **Specification and architecture:** reliable long-horizon reasoning matched to the actual interfaces, data, security risks, and systems involved; a capable mid-tier model suffices for narrow, well-scoped changes. Select model and effort separately, escalating only for a stated task-specific need.
- **Spec/plan review:** strong critical reasoning from a different underlying family/vendor/account scope than the orchestrator that authored the document when possible; a mid-tier model often suffices for routine review of bounded scope. Across each configured review set, prefer genuinely different underlying vendors/model families and account scopes when available within approved routing and budget. Varying only thinking depth on one family is not review diversity; a different transport or account alone does not provide a different reasoning family. This matters most where it is cheapest to get wrong: on a host with several accounts of one vendor, a review set drawn from two of those accounts has a second quota window but no second opinion, and it is recorded as having no reasoning diversity. Never present account diversity to the user, or in a resolution document, as though it were vendor diversity. When no diverse option is available within the approved routing and budget — for example the only distinct-vendor alternative is unavailable, unentitled, or over budget — a reviewer sharing the orchestrator's vendor, family, or account scope is an acceptable alternative rather than a blocker: use it as an independent agent with its own unique report, and record the absent diversity and its cause. Record the set's actual diversity and any unavailable or budget/routing-constrained alternatives in the brief and the document's resolution. Preserve configured review counts and independent review; this preference does not authorize extra reviewers or unapproved models.
- **Implementation:** strong coding and tool use matched to repository complexity. Efficient models are suitable for narrow, mechanical, independently verifiable tasks; default to mid-tier and escalate only when the task demands it.
- **Integration and debugging:** reliable repository-wide reasoning and tool use. Put the most reliable, fast option that fits the approved budget and routing on critical-path integration, preferring the account scope with more measured headroom when options are otherwise comparable, comparing accounts rather than vendors; escalate effort for a stated subtle or cross-file problem. The controller retains coordination; integration tasks use existing builder/repairer roles, not a new routing role. Use cheaper or experimental alternatives only on parallel, low-risk, independently verifiable assignments, not as an unproven critical-path dependency.
- **Verification:** strong independent reasoning; avoid reusing the implementation model when a credible diverse option is available. A mid-tier model suffices for deterministic, scoped verification.
- **Research spike:** reliable tool use and source citation, with web access when granted; a capable mid-tier model is usually sufficient because the output is a bounded factual report.

Select the lowest discovered reasoning/thinking level that fits each assignment, independently of model selection. High-impact architecture needs demonstrated planning capability; its label alone does not mandate high-or-higher effort. Before escalating model cost or effort, record the concrete complexity, unresolved risk, or observed failure that requires it in the brief or current resolution, and stay within the approved routing and budget. For providers without an effort control, record that fact rather than inventing a thinking value: write the literal `provider-default` as the `thinking` value in the proposal table, the brief, and `run.json.routing`, and pass no thinking option at launch. A transport whose discovery exposes thinking options for some models but refuses them at launch is handled under "Launch verification" in `paseo-runtime.md`. Bounded static-app reviews and deterministic verification do not by themselves justify xhigh/max effort.

## Cost awareness and usage budget

The strongest available model is not the default for every role. Match model cost and reasoning level to task complexity. The intake proposal table includes a cost-tier column (for example `high`, `mid`, `low`) so the user can see the cost implications of each choice before confirming. Default each role to the least expensive model and reasoning level that satisfies the role requirements above, where "least expensive" means least costly against the account's actual available budget/headroom for that vendor/account scope when a meter reading exists (per "Usage meters and wave audits" in `agent-observation.md`), and the generic cost tier only when no reading is available; escalate to a higher tier only when the task genuinely needs it or the user explicitly requests maximum capability. When two discovered options both satisfy a role within the approved budget, prefer the account scope with more measured headroom, comparing accounts rather than vendors: two accounts of one vendor routinely differ in remaining quota and in reset time, so "the vendor is busy" is not a reading and the quieter account is the default.

A request for thoroughness, deep review, or the overengineering preset means more review coverage and approved rounds, not maximum thinking on every agent. Keep the preset counts and targeted re-review cap in `intake.md`; further rounds still require approval. Explain the cost implications of the proposed models, effort, review counts, and concurrency before intake confirmation.

Read the actual available provider/account usage meter before and after every wave and whenever an agent stalls, following "Usage meters and wave audits" in `agent-observation.md`. Record timestamped scope and remaining/reset information, or explicit unavailability, in the brief. Account for the controller's own usage when it shares a vendor/account window with workers. A new session or another model in that same scope does not replenish the window. Use observed headroom to set the primary default and critical-path placement, to order approved fallbacks, and to avoid launching work into a known exhausted scope; never infer quota exhaustion from silence or a missing meter.

Record the user's usage budget or cost preference in the brief. When the user expresses one, honour it: never launch a model outside the user's stated cost ceiling without explicit approval. When the user declines to specify, apply the default cost-aware selection above. A vendor/account's subscription plan tier constrains concurrency directly, not only per-call cost; see the plan-tier concurrency cap in `intake.md`'s Step 2 and "Effective builder concurrency," and do not let spare per-call budget headroom justify exceeding it.

## Availability before proposal

A model list is not an entitlement list. Before a model reaches the intake proposal table, record its availability per `(transport provider, vendor/account scope, model)` as defined in `paseo-runtime.md`: `verified`, `listed`, or `unavailable`. Use a confirmed, cheap probe when the installation exposes one; when none exists, propose the model as `listed` and show that in the table rather than implying it was checked. Prefer a `verified` option over a `listed` one of equal fit, and give every role at least one fallback whose availability is established at least as well as the primary's.

When a launch is rejected because the model is unknown, unsupported for the account type or plan, or not entitled, mark that triple `unavailable` and never select it automatically again in this run, for any role, as primary or as fallback. In `confirmed` or `explicit` mode the user approved that cell, so report the provider's exact message, name the fallback actually used, and, when no approved fallback remains, create the pending category-5 decision and enter `AWAITING_USER` instead of substituting silently.

## Diversity and fallback chains

At intake, propose an ordered fallback chain for every delegated role as part of the step-3 table. Each entry records `(transport provider, underlying vendor/account scope, model, mode, thinking level)`. Order it as follows:

1. a capable model in a distinct underlying quota scope. Another account of the same vendor qualifies: it has its own window, so it is a legitimate first entry, provided the scope is genuinely a different account and not the same account reached through another transport;
2. another capable distinct-vendor option;
3. a same-vendor different model only when evidence shows a model-specific failure, or no diverse option exists.

In `confirmed` or `explicit` mode the chain the user approved is the only chain. An automatic replacement must use the approved primary or one of its approved fallbacks; `validate_run.py` rejects an automatic attempt outside that set. When the chain is exhausted, stop, record the evidence, create a pending category-5 decision proposing the next available option, and enter `AWAITING_USER`. A user-authorized attempt (`initiated_by: user`) may use any currently discovered model; its decision record is the authorization.

Do not treat a new transport that reaches the same vendor/account as quota failover. Record when diversity is unavailable. For an explicit quota, rate, context, provider, vendor, or account failure, or for a startup rejection that proves the model is unavailable to this account, move to the next entry of the approved chain whose availability is not `unavailable` (in `automatic` mode, the next distinct scope) when possible. For a silent task failure, follow `workflow.md`; do not consume the fallback chain without evidence.

For confirmed shared quota exhaustion, skip every fallback that uses the exhausted vendor/account scope, even through another transport or model. If no approved distinct scope remains, persist a pending category-5 decision and enter `AWAITING_USER`. A model-specific failure may use a same-scope fallback only when the evidence establishes that narrower failure. Do not bypass approval, budget, or replacement limits to avoid a usage window.

Every replacement is a fresh Paseo agent with a new attempt-specific report and a complete handoff. Preserve valid partial work, record exact failure evidence, use reciprocal replacement links, and respect the two-automatic-replacement limit.

## Permissions are separate from capability

Choose model quality and process permissions independently. A powerful model does not need broad write access to review. Use the most restrictive discovered mode that can read inputs and write its one report without an unattended approval deadlock for reviewers and verifiers. Select a discovered broad local-write mode only for an authorized builder or repairer that actually needs it; no remembered mode name expands task scope.

Plan mode or any read-only mode is not suitable for write-capable roles because it triggers permission prompts that cause the unattended approval deadlock. The default is a write-capable mode per provider, discovered at runtime.

## Maintenance and controller rollover

Revise the role requirements above when provider capabilities, model quality, or vendor offerings change materially. Run results may recommend changes but must never self-edit this routing guide or override an explicit user mapping. Update the `routing-reviewed` date in `SKILL.md` only after both current Paseo runtime discovery and review of authoritative vendor information.

If the orchestrator approaches its own context or usage limit, persist all state and a handoff decision and stop launching work. A fresh controller session can address context pressure; shared quota exhaustion requires an authorized distinct vendor/account scope or a confirmed reset, not merely a fresh session. If no authorized transfer is available, enter `AWAITING_USER`. Any replacement must acquire/take over the lock and perform full resume reconciliation from `artifacts.md`; it does not inherit authority merely from being a new session.
