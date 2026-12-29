# Jaret IT Practical Labs — Material Decisions

## Purpose

This file records **material decisions already made** that should remain understandable across conversations and future project stages.

It is not a current-status tracker and should not be updated for routine lesson, quiz, module, or lab progress.

Use:

- `PROJECT-STATUS.md` for current operational state;
- `ROADMAP.md` for future sequence and priorities;
- `docs/PROJECT-CONTINUITY-PROTOCOL.md` for durable working rules;
- `docs/CHATGPT-PROJECT-INSTRUCTIONS.md` for extended ChatGPT operating policy; and
- this file for decisions whose rationale should remain visible after current status changes.

---

## D-001 — GitHub repository is the canonical project source

**Status:** CONFIRMED

The canonical repository is:

`jaretabad/jaret-it-practical-labs`

Directly verifiable Git/GitHub/system/platform evidence takes precedence when available. Repository documentation summarizes and organizes that state but does not override stronger current evidence.

Conversation history and memory support continuity but are not the primary authority when verifiable sources exist.

---

## D-002 — Current-state details live in PROJECT-STATUS.md

**Status:** CONFIRMED

`PROJECT-STATUS.md` is the sole repository authority for detailed current operational state, including:

- active course/module/lab;
- completed learning blocks;
- immediate next action;
- cloud/resource state; and
- meaningful current blockers or constraints.

`README.md` and `ROADMAP.md` must not duplicate transient module-level progress. This decision exists specifically to reduce documentation drift.

---

## D-003 — Portfolio claims must distinguish learning from employment

**Status:** CONFIRMED

Labs, guided labs, simulations, self-directed projects, course exercises, Qwiklabs, and portfolio projects may demonstrate practical skill, but they must not be described as production employment experience.

Public evidence must be sanitized, reproducible where practical, and limited to results that were actually performed and can be explained.

---

## D-004 — Cloud / paid resources require a value and risk gate

**Status:** CONFIRMED

No Microsoft 365 tenant, Azure subscription/resource, paid license, cloud sandbox, or recurring-cost tool should be activated solely because it appears useful.

Before activation, evaluate:

- purpose;
- current price and recurring cost;
- unexpected-charge risk;
- free or lower-cost alternatives;
- practical learning value;
- portfolio value;
- readiness/prerequisites;
- monitoring; and
- cleanup/deletion plan.

Paid resources are acceptable when their professional value justifies the cost.

---

## D-005 — Support Operations Track is complementary, not a replacement path

**Status:** CONFIRMED

Mini-Module S1 — Microsoft Excel for IT Support Operations and Lab S1 — Help Desk Ticket Lifecycle Simulation are complementary learning blocks.

They may run in parallel in a limited way, but they must not unintentionally replace or delay the primary Google IT Support → Enterprise Identity → Microsoft Cloud progression unless the roadmap is deliberately revised.

---

## D-006 — Course study uses module-level operational conversations

**Status:** CONFIRMED

For structured courses with clear modules, use one operational conversation per module by default.

A new module conversation continues the same project rather than resetting it. The prior module must remain preserved, and the next module should begin only after the previous module's required coursework, review, practical work when applicable, glossary/weak-area review, and established completion artifact workflow are closed.

Detailed teaching and completion rules remain defined in `docs/PROJECT-CONTINUITY-PROTOCOL.md` and the extended ChatGPT operating policy.

---

## D-007 — ChatGPT instructions use a two-layer architecture

**Status:** CONFIRMED

To avoid local Project Instruction size pressure and preserve context quality as the Career Lab grows, ChatGPT instructions use two complementary layers:

1. **Local ChatGPT Project Instructions** — a compact always-loaded bootstrap containing only what must be known before repository access.
2. **`docs/CHATGPT-PROJECT-INSTRUCTIONS.md`** — the extended version-controlled canonical ChatGPT operating policy for teaching, labs, troubleshooting, PDFs, privacy, Git, career support, device continuity, paid/cloud gates, and future durable operating rules.

New durable ChatGPT operating rules normally belong in the GitHub policy rather than expanding the local bootstrap.

The local bootstrap changes only when a rule must be available before GitHub can be consulted or when the bootstrap/authority architecture itself changes.

Meaningful work should use progressive context loading rather than loading every project document into every conversation:

`Local bootstrap → verify current state → PROJECT-STATUS.md → extended ChatGPT policy → relevant canonical documents only`

This decision preserves context capacity without sacrificing established rules.

---

## D-008 — Public portfolio main-branch safeguards

**Decision date:** 2026-10-23
**Status:** OWNER-VERIFIED ACTIVE in GitHub UI on 2026-10-23; live ruleset enforcement not independently read through the available GitHub connector.

Keep `jaretabad/jaret-it-practical-labs` **public** for recruiters and portfolio reviewers while protecting its default branch (`main`) against accidental deletion and forced history rewrites, without adding unnecessary friction to legitimate incremental portfolio commits.

The owner reviewed GitHub `Settings → Rules → Rulesets`, saw no existing rulesets, then configured a **branch ruleset** named `Main Branch Protection`, targeting **Default** (`main`). Configuration shown in screenshots before submission:

- **Restrict deletions:** enabled.
- **Block force pushes:** enabled.
- **Restrict updates:** disabled, allowing ordinary authorized updates.
- **Require a pull request before merging:** disabled.
- **Require signed commits / required status checks / other listed restrictions:** disabled.
- **Bypass list:** empty.
- **Enforcement:** **Active**, explicitly confirmed by the owner in the GitHub UI after creation on 2026-10-23.

A preceding check by the owner showed **zero directly assigned collaborators**. That observation does not prove absence of GitHub Apps, fine-grained tokens or other integrations with write access. Public visibility grants reading/cloning/forking and the ability to propose pull requests, **not** direct writes by strangers.

**Verification boundary / next review:** The connected GitHub API tools available in this chat cannot directly inspect repository rulesets; attempts to read the public ruleset endpoint were unsuccessful. The owner **explicitly confirmed** seeing `Active` in GitHub UI; this is an owner-reported confirmation, not independent API attestation. If stronger assurance is later needed, inspect the ruleset with an authenticated GitHub API client with ruleset read permission. Test an ordinary permitted commit only when real work warrants it; do not run destructive force-push/delete tests.

**Rationale:** Minimal guardrails protect portfolio history while preserving an efficient owner-controlled GitHub/ChatGPT workflow. Reconsider required PRs/checks if external collaborators or CI/CD release needs emerge.

---

## D-009 — Separate academic AI learning, product Build-to-Learn and discovery reviews

**Decision date:** 2026-11-17  
**Status:** OWNER-APPROVED DIRECTION

Retain the Career Lab as the canonical home for structured professional study (Coursera, IT Support, Cloud, Identity, Cybersecurity and a future complementary AI & Intelligent Automation track), module progress, certification planning and sanitized professional portfolio evidence.

Keep learning acquired while implementing real business websites, CRM, SaaS, AI Agents and automation **inside the corresponding product/client repository**, under its own requirements, approval, security, QA, and deployment controls. Transfer only generalizable learning needs or safely sanitized demonstrations to the Career Lab. Personal development remains a private supporting practice, not public portfolio data.

Keep advertisements and emerging-tool reviews in the existing Ads ChatGPT project. The private Corporate HQ repository governs the cross-project Technology & Business Opportunity Radar. A radar finding cannot unilaterally change this roadmap or authorize product implementation.

**Why:** Academic instruction, product delivery and marketing discovery serve different goals and require different sources of truth. Reuse insights through references and curated learning gaps, not duplicated state or mixed private data.

**Effect on current priority:** No active-module change, paid resource activation or claim of AI study completion; the existing verified checkpoint remains in `PROJECT-STATUS.md`.

---

## D-010 — Real-world personal IT case studies complement the numbered labs

**Decision date:** 2026-12-27  
**Status:** OWNER-APPROVED DIRECTION

Create a permanent [Real-World IT Case Studies](case-studies/README.md) portfolio category for meaningful, authorized, owner-performed personal-system troubleshooting. Keep it separate from the numbered labs, guided coursework, simulated cases, product/client work and production employment claims.

Use a single self-contained sanitized document per case by default; the category index defines admission and publication criteria. Preserve original private evidence outside this public repository. Document facts, hypotheses, outcomes and limitations explicitly.

**Rationale:** Genuine troubleshooting can demonstrate transferable skills without inventing lab milestones or disrupting the learning path.

**Effect on priority:** No change to Course 3 checkpoints, Module 01, Lab 03, Support Operations or Lab 01–12 sequence; no new paid resources or learning-track activation.

---

## D-011 — Pilot AI-assisted technology immersion and competency-oriented learning

**Decision date:** 2026-12-29

**Status:** OWNER-APPROVED PILOT; permanent adoption pending evaluation

Pilot a practical, scenario-first learning method for four weeks from the first actual session. Favor focused theory at the point of need, guided AI-assisted execution, repeated practice in varied contexts, troubleshooting, evidence-based verification and progressively more independent problem solving over memorization or course completion alone. Use structured courses and certifications selectively without changing their formal completion criteria or restarting completed work.

Retain the primary IT Support / Systems / Cloud / Identity progression and entry-level employment objective; AI Engineering, Agentic AI and Business Automation remain complementary. Start with existing academic work and safe simulated examples; address gaps in HTTP, APIs, JSON, webhooks and integration fundamentals without copying product data, duplicating business projects or changing the scope of D-009. The roadmap defines flexible study allocations; the extended policy defines teaching behavior.

**Rationale:** The owner reports stronger engagement and retention from applying concepts repeatedly in real projects than from memorizing commands or interview answers. AI may accelerate execution but must not replace understanding, validation, debugging, security judgment or independent transfer of skills.

**Evaluation and boundaries:** Review demonstrated competence and remaining gaps after the pilot, then decide whether to adopt, revise or return to the prior method. Preserve all existing completed checkpoints, Lab 01–12 sequence, Support Operations, RW-01 and course status. No paid resources, production changes, new standalone projects or completion claims are authorized by this decision. Record live progress only in `PROJECT-STATUS.md`.

---

## Decision-log maintenance

Add a new decision only when the choice is material enough that a future conversation would benefit from knowing **what was decided and why**.

Do not use this file for:

- lesson completion;
- ordinary quiz results;
- temporary next steps;
- transient blockers;
- routine repository housekeeping; or
- information already better represented as current status or roadmap planning.
