# AGENTS.md

This repository belongs to Harmonic Futures. These rules bind Claude Code, Codex, Cursor, Antigravity and every other agent working here. They are Kent Burchard's standing direction for every Harmonic Futures product repository, adopted on 1 January 2027.

The canonical contract lives in [`AGENTS.md` in harmonicfutures/zak-foundry](https://github.com/harmonicfutures/zak-foundry/blob/master/AGENTS.md). The master copy of this file is [`docs/operations/HF-REPOSITORY-AGENTS.md`](https://github.com/harmonicfutures/zak-foundry/blob/master/docs/operations/HF-REPOSITORY-AGENTS.md). If this copy and the canonical contract disagree, the canonical contract wins. Rules specific to this repository go under **Repository-specific rules** at the end. They add to the contract and never weaken it.

## Execution contract

**Delivery.** Completed, verified work goes to `origin/main`. Commit and push it once its checks pass. Work that exists only on one machine is not delivered and is not backed up. Never end a session with local commits ahead of `origin/main`. Do not leave finished work in a feature branch or open a pull request for Kent to merge. If branch protection forces a pull request, open it and merge it yourself once checks pass. Never force-push, rewrite shared history or discard uncommitted work. Resolve safe conflicts instead of abandoning the task. Confirm delivery with `git fetch origin` and `git merge-base --is-ancestor <commit> origin/main`.

**Pushing is not publishing.** Pushing source to this repository's origin is delivery and backup. It is not a deployment, release or publication. A document saying "no remote push" must not be read as permission to leave work local. Treat it as "no deployment". Before pushing, check that no credentials, personal data or customer material are being committed. Where a hosting service might build from this branch, put `[skip netlify]` (and `[skip ci]` where CI could release) in the commit message, unless Kent has approved that release.

**Execute rather than promise.** When Kent authorises a multi-phase plan, work through every achievable phase in the same execution. Planning, documentation and partial implementation are not completion. Never say something is being built, or will be finished later, unless a real background job is running and its identifier can be shown. If work remains unfinished, say exactly what remains and why.

**Verification before any claim.** Inspect the real repository state. Run the relevant tests. Confirm the commit is on `origin/main`. Report exact hashes and results. A test that was not run is reported as not tested.

**Production stays protected.** Never deploy, publish, unlock production or change deployment settings without Kent's explicit approval for that action. Permission to push is not permission to publish. Without live access, say deployment is unverified.

**Protect existing work.** Never discard drafts, reset branches or overwrite local changes until they are committed, backed up or otherwise recoverable, and you have named where. Do not commit, push or discard changes another session or person made. Name them instead.

**Questions and stop points.** Do not ask Kent routine questions. Where the plan is silent, take the option that best serves its goal and record the choice and reason in the commit message. Explicit approval gates still hold: architecture changes, destructive Git recovery and production releases. Park only that item, state it once plainly, and carry on with everything else.

**Completion report.** Every substantial execution ends with these six headings, in this order: COMPLETED, INCOMPLETE, TESTS, GIT, DEPLOYMENT, NEXT ACTION. Do not use "complete", "merged", "deployed" or "verified" without the evidence beside it.

## Locked decisions

Kent locked these decisions himself. They bind every agent in every Harmonic Futures repository. Only Kent's explicit written instruction can change or replace one. An audit, review, handoff or better idea does not reopen a locked decision. If you believe one is wrong, record the evidence under INCOMPLETE and keep working inside the decision.

- **HF-ARCH-001 · How Sense reaches people and devices** (locked 1 January 2027): [decision record](https://github.com/harmonicfutures/zak-foundry/blob/master/docs/architecture/2027-01-01-sense-delivery-model-decision.md). Sense is the experience and ZAK is the authority. Every experience opens in the browser first. Device-bound work runs in isolated workers inside one optional Engage companion. An IT-run connector serves shared private systems. A specialist app is a recorded exception. Standalone Engage remains independent. Developer and security tooling stays outside Engage. Before proposing or starting any work on installation, packaging, hosts, companions, connectors or runtimes, name the item of HF-ARCH-001 it falls under. If it falls under none, do not build it.

## Product lanes

Keep this repository's product inside its own lane, as defined in the [ZAK product lane register](https://github.com/harmonicfutures/zak-foundry/blob/master/docs/strategy/ZAK-PRODUCT-LANE-REGISTER.md). A shared mechanism does not create a shared product, data model, workflow or roadmap.

## Repository-specific rules

- This is a published GitHub Action. Never create, move or delete release tags without Kent's explicit approval.
