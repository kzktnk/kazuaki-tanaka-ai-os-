# Knowledge Master Index

**Version:** v1.50  
**Status:** Active  
**Owner:** Kazuaki Tanaka  
**Document role:** Expandable 3–4 level map of the AI OS knowledge base  
**Last updated:** 2026-12-03

---

## 日本語 — このファイルの役割

知識体系の**全体像を3〜4階層まで**確認するための統合インデックスです。

- **構造の設計思想** → `ARCHITECTURE.md` §4（8論理層）
- **実務で何を読むか** → `CONTEXT_ROUTING.md`（タスク別。全件は読まない）
- **本ファイル** → リポジトリ内の資産所在と、主要な知識の流れ

**メンテナンス:** 知識の追加・移行（migration）のたびに本ファイルを更新する（下記 §Maintenance）。

---

## Purpose (English)

This is the **inventory and navigation map** for the Kazuaki Tanaka AI OS.

It is **not** a context-loading list. AI systems and humans should use `CONTEXT_ROUTING.md` to load only task-relevant files. This index answers: *where does knowledge live, and how do layers connect?*

---

## What Gets Loaded in Practice

Expanded knowledge is **stored** in the repository but **not fully read** during normal tasks.

| Layer | Typical use in work | Usually loaded? |
|-------|---------------------|---------------|
| `core/`, `standards/` | Judgment and quality bar | Yes — minimum core always; standards per task |
| `frameworks/`, `playbooks/` | Structure and execution | Yes — when task-relevant |
| `knowledge/patterns/`, `lessons/` | Distilled insight | Yes — when routed or cross-linked |
| `knowledge/source/` | Original posts, PDFs, archives | **No** — except migration, writing continuity, or audit |
| `knowledge/migrations/` | Change records | **No** — except migration or maintenance |
| `knowledge/index/` | Navigation | Humans: yes for orientation. AI: only for repo maintenance tasks |

**Flow:** Experience → `source/` → extract → `patterns/` / `lessons/` / `frameworks/` → `CONTEXT_ROUTING.md` selects subset for each task.

---

## Level 1 — Eight Logical Layers

From `ARCHITECTURE.md` §4 (bottom = most stable):

```text
1. Core                    identity, principles, values, reasoning
2. Standards               what good looks like
3. Frameworks & domains    how problems are structured
4. Playbooks               how work is executed
5. Knowledge assets        lessons, patterns, decisions, sources
6. Templates & prompts     reusable forms and instructions
7. Project context         temporary, often external repos
8. Adapters                tool-specific loading (Cursor, etc.)
```

---

## Level 2 — Repository Directories

```text
kazuaki-tanaka-ai-os/
├── AI_OPERATING_MANUAL.md      ← primary execution entry (AI)
├── ARCHITECTURE.md             ← structural blueprint
├── CONTEXT_ROUTING.md          ← task-based context selection
├── core/                       ← 8 files (kernel)
├── standards/                  ← 21 files (quality criteria)
├── frameworks/                 ← 38 files + thinking-patterns/
├── playbooks/                  ← 26 playbooks (+ README)
├── knowledge/
│   ├── index/                  ← this file + domain indexes
│   ├── source/                 ← preserved originals (LinkedIn, etc.)
│   ├── patterns/               ← 67 distilled patterns
│   ├── lessons/                ← 5 lessons
│   ├── migrations/             ← 63 migration reports
│   └── decisions/              ← 4 records
├── templates/                  ← 1 template
├── prompts/                    ← README placeholder
├── projects/                   ← project template structure
├── adapters/cursor/            ← Cursor adapter
├── adapters/claude/            ← Claude adapter (CLAUDE.md)
├── domains/                    ← energy-utilities.md, public-defense.md
├── technology/                 ← azure-enterprise.md (parent)
└── archive/                    ← README placeholder
```

**Domain indexes (Level 3 detail in separate files):**

| Index | Scope |
|-------|--------|
| [linkedin-series-index.md](./linkedin-series-index.md) | LinkedIn / Note sources 001–022, sp01–09, erf01–03 |
| [legacy-source-index.md](./legacy-source-index.md) | Local legacy PDFs → repo extraction map (Program Lines A–X) |

---

## Level 3 — Core

```text
core/
├── principles.md
├── identity.md
├── values.md
├── reasoning.md              ← source of truth for reasoning
├── reasoning_update.md       ← pending / patch material
├── reasoning.md.patch.md
├── author-voice.md
└── ai-collaboration.md
```

---

## Level 3 — Domains

```text
domains/
├── README.md
├── energy-utilities.md           ← parent (generation / T&D stub / retail + cross-cutting)
└── public-defense.md             ← parent (Japan public / defense IT; buyer vs seller; shared local-gov operator)
```

---

## Level 3 — Technology

```text
technology/
├── README.md
└── azure-enterprise.md           ← parent (communication chain, APIM as contract, identity by host, sandbox cost)
```

Do not split yet.

---

## Level 3 — Standards (20)

Grouped by domain for navigation:

```text
standards/
├── Consulting & strategy
│   ├── consulting-review.md
│   ├── strategy-engagement-guide.md
│   ├── it-strategy-engagement-guide.md
│   ├── vendor-proposal-evaluation.md
│   └── vendor-key-person-interview.md
├── Deliverables & documents
│   ├── deliverable-archetypes.md
│   ├── requirements-document-outline.md
│   ├── requirements-artifact-review.md
│   ├── document-management-standard.md
│   ├── document-id-registry.md
│   ├── writing.md
│   └── slide-design.md
├── Application outsourcing / AMS
│   └── ams-solution-plan-checklist.md
├── Development & ERP delivery
│   ├── development-standards-framework.md
│   ├── development-management-guide.md
│   ├── environment-management-guide.md
│   ├── release-management-guide.md
│   ├── operations-design-guide.md
│   └── operations-handover-guide.md
├── Program & PMO
│   └── pmo-operating-guide.md
└── Strategy consulting (SCN)
    ├── scn-creation-guide.md
    └── (execution) playbooks/strategy-scn.md
```

---

## Level 3 — Frameworks (34 + thinking patterns)

```text
frameworks/
├── readme.md                         ← framework catalog (summary)
├── thinking-patterns/
│   ├── README.md
│   └── pattern-01 … pattern-08       ← reusable thinking structures
├── AI & governance
│   ├── ai-governability.md
│   ├── ai-governability_update.md
│   ├── decision-ownership.md
│   ├── human-oversight.md
│   ├── governance-operating-model.md
│   ├── ai-adoption-roadmap.md
│   ├── ai-role-maturity.md
│   └── ai-management-office.md
├── Strategy & consulting
│   ├── consulting-strategy-process.md
│   ├── client-advisor.md
│   ├── it-strategy-foundations.md
│   ├── strategic-capability-network.md
│   ├── top-down-thinking.md
│   ├── decision-velocity.md
│   └── new-venture-three-track-assessment.md
├── Transformation & operating model
│   ├── operating-model.md
│   ├── capability-model.md
│   ├── consultant-capability-skill-model.md
│   ├── consultant-role-responsibility-model.md
│   ├── consultant-learning-map-example.md
│   ├── skill-playbook-directory.md
│   ├── financial-analysis-for-consultants.md
│   ├── si-project-literacy.md
│   ├── pilot-assessment-strategy-consultant.md
│   ├── maturity-model.md
│   ├── transformation-roadmap.md
│   ├── transformation-pmo.md
│   ├── dx-grand-design.md
│   ├── change-management.md
│   └── program-phases-investigation-to-requirements.md
├── Application outsourcing / AMS
│   ├── application-outsourcing-solution-planning.md
│   ├── ams-services-pyramid.md
│   └── service-transition-approach.md
├── Infrastructure outsourcing / ITO
│   └── infrastructure-outsourcing-solution-planning.md
├── Systems integration / delivery
│   ├── systems-integration-solution-planning.md
│   ├── delivery-leadership.md
│   └── si-project-literacy.md (also under Transformation; Cap II candidate Skill material before ②)
├── Public IT procurement (buyer)
│   └── public-it-procurement-support.md
├── Private IT RFP (buyer)
│   ├── private-it-rfp.md
│   └── vendor-delivery-model-gap-analysis.md
├── ERP / SAP
│   └── sap-implementation-phase-model.md
└── principles.md                     ← framework-layer principles
```

---

## Level 3 — Knowledge

```text
knowledge/
├── index/
│   ├── master-index.md               ← this file
│   ├── linkedin-series-index.md
│   └── legacy-source-index.md
├── source/
│   └── linkedin/
│       ├── 001–022/                  ← Operational AI main series
│       ├── 025/                      ← No.25 draft (archived, not published)
│       ├── sp01–sp09/                ← special posts
│       └── erf01–erf03/              ← Enterprise Redesign Framework
├── patterns/                         ← 66 files (see table below)
├── lessons/
│   ├── governance-messaging.md
│   ├── dual-roadmap-messaging.md
│   ├── pmo-professional-principles.md
│   ├── author-voice-archetypes-legacy.md
│   └── ai-output-evaluation-terms.md
├── migrations/
│   ├── linkedin-bulk-001-015-sp-erf.md
│   ├── linkedin-013.md
│   ├── linkedin-014.md
│   ├── linkedin-016.md
│   ├── linkedin-017.md
│   ├── linkedin-018.md
│   ├── linkedin-019.md
│   ├── linkedin-020.md
│   ├── linkedin-021.md
│   ├── linkedin-022.md
│   ├── ai-dual-roadmap-2026-08.md
│   ├── application-outsourcing-2026-08.md
│   ├── energy-utilities-domain-2026-08.md
│   ├── change-management-2026-08.md
│   ├── infrastructure-outsourcing-2026-08.md
│   ├── si-delivery-leadership-2026-08.md
│   ├── public-defense-2026-08.md
│   ├── azure-enterprise-2026-08.md
│   ├── ai-playbooks-2026-08.md
│   ├── private-it-rfp-2026-08.md
│   ├── enterprise-engagements-2013-2023-2026-08.md
│   ├── pgmo-ai-change-2026-08.md
│   ├── local-gov-shared-it-2026-08.md
│   ├── related-project-radar-and-et-case-pack-2026-08.md
│   ├── program-governance-cadence-2026-08.md
│   ├── cross-project-program-management-2026-08.md
│   ├── strategy-scn-2026-08.md
│   ├── operations-transition-2026-08.md
│   ├── stakeholder-activation-2026-08.md
│   ├── fisc-audit-tech-ops-facility-2026-08.md
│   ├── project-management-policy-layer-2026-08.md
│   ├── customer-status-weekly-monthly-2026-08.md
│   ├── coaching-20260828-change-effort-buyer-gap-2026-08.md
│   ├── claude-foundations-and-logical-unity-2026-09.md
│   ├── who-vs-lever-family-2026-09.md
│   ├── wbs-selfstudy-consultant-skill-map-2026-09.md
│   ├── consultant-skill-model-v06-2026-09.md
│   ├── consultant-skill-model-ux-2026-09.md
│   ├── pj-between-review-viewpoints-2026-09.md
│   ├── consultant-skill-directory-financial-2026-09.md
│   ├── consultant-skill-model-path-correction-2026-09.md
│   ├── ccar-agentic-mcp-subagents-2026-09.md
│   ├── ccar-mcp-part2-2026-09.md
│   ├── site-led-activation-first-2026-09.md
│   ├── ccar-prompt-eval-and-api-2026-09.md
│   ├── ccar-prompt-engineering-2026-09.md
│   ├── si-project-literacy-2026-09.md
│   ├── human-reserved-two-rationales-draft-2026-09.md
│   ├── experience-preserving-ai-workflow-draft-2026-10.md
│   ├── ccar-tool-use-2026-09.md
│   ├── ccar-rag-agentic-search-2026-09.md
│   ├── interim-as-confirmation-set-2026-09.md
│   ├── stay-then-repropose-on-handover-2026-09.md
│   ├── ccar-features-of-claude-2026-09.md
│   ├── cross-project-issue-response-review-2026-09.md
│   ├── slide-design-and-candidate-skills-2026-09.md
│   ├── field-eval-and-harness-three-layer-2026-09.md
│   ├── final-cut-decision-themes-2026-09.md
│   ├── issue-structuring-skill-2026-09.md
│   ├── cutover-risk-governance-2026-10.md
│   ├── client-advisor-masterclass-2026-10.md
│   ├── client-advisor-c-suite-2026-12.md
│   ├── industry-gold-badge-review-2026-12.md
│   └── change-catalogue-screen-2026-11.md
└── decisions/
    ├── diagnose-from-gateway-not-client-error.md
    ├── sandbox-cost-controls-before-resources.md
    ├── interim-connectivity-is-not-the-target.md
    └── buyer-owns-ai-poc-ground-truth.md
```

### Patterns (67)

| Pattern | Primary themes |
|---------|----------------|
| `experience-preserving-ai-workflow.md` | Compress effort, keep exposure; five-step junior workflow (No.25, draft) |
| `human-reserved-two-rationales.md` | Authority vs Development reasons to keep work/decisions human (No.23–24, draft) |
| `buyer-side-gap-vs-vendor-pmo.md` | Vendor PMO ≠ buyer ハザマ; continuation ≠ next-phase value; monthly as go-live-path education |
| `unowned-work-in-effort-analysis.md` | Person-tied PDC leaks unowned work; 検討主体 then execute/manage; actuals ≠ WBS |
| `change-agent-vs-communication-plan.md` | Agent hunt ≠ communication plan; plan before samples |
| `change-catalogue-is-not-the-plan.md` | Method catalogue ≠ the plan; field-use screen; investment case ≠ change brief |
| `pgmo-presence-via-client-stance.md` | Client-side PM/PO stance; ally with trusted incumbent; intersection risk → monthly→weekly reverse tracking |
| `related-project-external-coordination-radar.md` | Adjacent-project radar + external coordination; hypothesis → confirm → promote |
| `transformation-practice-case-pack.md` | Internal ET practice case-pack anatomy; Role × type matrix; theme-card schema |
| `support-effort-classification.md` | Support effort buckets: per-PJ / between projects / cross-cutting + issue mgmt |
| `project-management-policy-layer.md` | Project-layer PM policy TOC; progress measure; issue/risk/ToDo; change vs baseline; customer-shared open items |
| `fis-system-audit-as-assurance.md` | Industry system-audit guidance as buyer assurance, not checklist paste |
| `operational-governance.md` | Operational AI, governance as capability |
| `operational-reality.md` | OT / field reality vs DX narrative |
| `experience-before-scope.md` | Experience → process → data → scope |
| `platform-build-vs-enablement.md` | Platform release vs ability to run the loop |
| `all-at-once-vs-stepwise-change.md` | Change strategy: cutover vs sequenced steps |
| `transition-vs-transformation-vs-realization.md` | Introduction / transition / transformation / realization |
| `estimate-target-commitment.md` | Estimate ≠ target ≠ commitment; work is the work |
| `buyer-vs-seller-in-public-procurement.md` | Public IT: buyer fairness vs seller bid |
| `shared-operator-vs-ministry-vs-municipality.md` | Shared local-gov IT: operator ≠ ministry ≠ municipality |
| `scoring-vs-calibration.md` | Score makes judgment visible; calibration makes it reliable |
| `reproposal-as-uncertainty-reduction.md` | Re-proposal converts uncertainty into commitment |
| `hybrid-talent-in-transformation.md` | Knowledge + design + action; train in the program |
| `borrowed-operating-model-must-fit.md` | Peer L2 flows copy only if the business model matches |
| `multi-year-transformation-sequence.md` | Strategy→people→system; delay ≠ missing executive information |
| `sales-capacity-via-center-functions.md` | B2B productivity from centers, not from CRM slogans |
| `ai-coe-vs-pgmo-vs-change.md` | CoE, AI PgMO, and Change are three offices; AI change ≠ ERP |
| `expertise-amplification.md` | AI amplifies experts |
| `organizational-memory.md` | Intelligence vs organizational memory; decision context |
| `exception-as-memory-entry.md` | Exceptions as memory entry; capture at deviation |
| `connected-organizational-memory.md` | Capture vs connection; retrieval vs memory; standard-review signals |
| `memory-at-decision.md` | Timing vs retrieval; return memory at the decision; surfacing risks |
| `standard-as-learned-memory.md` | Standard as compressed learning; exception → standard loop; AI visible, humans govern |
| `operating-model-advantage.md` | Competitive advantage from operating model |
| `ai-resilience-shift.md` | Productivity → resilience |
| `decision-ownership.md` | Execution ≠ ownership |
| `decision-delegation.md` | Delegation boundaries |
| `verifiable-ownership.md` | Ownership must be provable |
| `risk-ownership.md` | Work delegation ≠ risk accountability |
| `ai-capability-vs-authority.md` | Capability ≠ authority |
| `authority-levels.md` | Graduated authority design |
| `logical-vs-physical-document-unity.md` | Physical store ≠ logical AI corpus; governance first |
| `who-vs-lever-family.md` | Who to invest in ≠ logic/emotion × pull/push landing |
| `scn-as-landscape-not-completeness.md` | Overlay running PJs on SCN; not MECE completeness or new projectization |
| `topology-map-vs-issue-log.md` | Diagram is connections; issues live in 5-view table; questions before hearing |
| `formulation-comms-vs-adoption-comms.md` | Roadmap-formulation comms ≠ adoption comms; kick conditions before field-team dispatch |
| `workflow-vs-agent-vs-human.md` | Known path → Workflow; observation-dependent path → Agent; consequential → Human |
| `mcp-as-integration-not-authority.md` | MCP standardizes connection; Tool Use ≠ MCP; Tool ≠ Resource ≠ Prompt; authn ≠ authz; warning ≠ control |
| `subagent-when-isolation-justifies-cost.md` | Split only when specialization / isolation / permissions pay for orchestration |
| `activation-first-for-site-led-work.md` | Sort HQ-closable vs site-led first; theme before site; roles before names |
| `define-success-before-prompt-change.md` | Success criteria before prompt tuning; representative + high-risk; judge the grader |
| `llm-judgment-vs-deterministic-enforcement.md` | LLM recommends; application enforces; secrets stay outside model context |
| `explicit-before-elaborate-prompt.md` | Clarify task/output before lengthening; match the fix to the failure |
| `tool-output-as-untrusted-data.md` | Tool / resource output is data, not a trusted instruction |
| `choose-access-by-volatility.md` | Stable → context; changing corpus → RAG; current state → live; iterate only when search is observational |
| `interim-as-confirmation-set.md` | Interim confirms a filtered set against premises; working extraction stays working paper |
| `stay-then-repropose-on-handover.md` | Finish the current cut; brief incoming owner; re-propose. Budget ≠ allocated work |
| `match-capability-to-context-job.md` | Persist stable reuse; retrieve changing knowledge; tools for live; structured then validate; secrets outside the model |
| `field-practitioner-eval-before-uat.md` | Practitioners judge field fitness before UAT; one query one row; miss class → improvement type; two waves; GT = expected answer + intended document |
| `skills-point-to-rules-not-source.md` | Skill triggers; Rule prescribes; Knowledge is master; chat settings leak; start with 3 boxes |
| `final-cut-hands-over-decision-themes.md` | Final cut hands over decision themes, not rows; schedule update is a proposal; next-mode options stay options |
| `issue-structuring-reserves-three-judgments.md` | Reserve Key Question, Criteria, and verification order; adopt a reading; put How on a hypothesis branch |
| `cutover-risk-families-then-four-controls.md` | Cutover ≠ take-on; five risk families; choose among pilot / rollback / parallel / test; no second PMO |
| `walk-in-as-peer.md` | Decide expert vs advisor before the meeting; role × breadth; keep expertise, drop the vendor entrance |
| `agenda-is-not-the-project.md` | Agenda is the client's 3–5 priorities, not project status; react → sense → set |
| `three-questions-per-meeting.md` | Three questions, more than one quadrant; no question bank; retire clichés |
| `value-for-time-before-the-deck.md` | At most two value-for-time pillars before the deck; executives buy time |
| `proposal-after-preconditions.md` | Eight submit-preconditions before a proposal; five buy-preconditions are a different list |
| `reframe-on-the-compass.md` | Expand strategy, enterprise, implementation, or change; leave the client in the frame |

---

## Level 3 — Playbooks, Templates, Adapters

```text
playbooks/
├── README.md
├── wbs-design.md
├── wbs-design-selfstudy.md
├── ai-work-before-after.md
├── ai-utilization-roadmap.md
├── ai-poc-quality-review.md
├── offering-review.md
├── executive-visit-prep.md
├── industry-gold-badge-review.md
├── responsible-ai-assessment.md
├── rag-structure-diagnosis.md
├── private-it-rfp-vendor-selection.md
├── pmo-function-standup.md
├── program-governance-cadence.md
├── strategy-scn.md
├── strategy-scn-selfstudy.md
├── cross-project-program-management.md
├── cross-project-program-management-selfstudy.md
├── operations-transition-playbook.md
├── operations-transition-playbook-selfstudy.md
├── stakeholder-activation-playbook.md
├── stakeholder-activation-playbook-selfstudy.md
├── public-multi-lot-construction-pmo.md
├── interim-connectivity.md
├── private-api-connectivity-diagnosis.md
└── azure-sandbox-cost-guard.md

templates/
└── wbs-breakdown-sheet.md

prompts/
└── README.md

archive/
└── README.md

adapters/cursor/
└── CURSOR.md                         ← Cursor-specific behavior + migration rules
.cursor/skills/issue-structuring/
└── SKILL.md                          ← trigger only; procedure in strategy-engagement-guide

adapters/claude/
└── CLAUDE.md                         ← Claude feature differentiation; not a knowledge silo
```

---

## Level 4 — Knowledge Flow Examples

### A. Governance series (LinkedIn No.13–17)

```text
knowledge/source/linkedin/013–017/
        ↓ extract
knowledge/patterns/  (decision-ownership, verifiable-ownership, risk-ownership,
                      ai-capability-vs-authority, authority-levels)
        ↓ elevate
frameworks/  (ai-governability, decision-ownership, human-oversight)
        ↓ messaging
knowledge/lessons/governance-messaging.md
        ↓ record
knowledge/migrations/linkedin-*.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI Governance / LinkedIn Writing sections
```

### B. ERP / development standards (legacy → standards)

```text
Local legacy (Program Line A, H, I, X)     ← legacy-source-index.md
        ↓ generalize
standards/development-standards-framework.md  (+ tech/ops/facility layer)
standards/development-management-guide.md
standards/deliverable-archetypes.md
frameworks/sap-implementation-phase-model.md
knowledge/patterns/fis-system-audit-as-assurance.md
knowledge/patterns/project-management-policy-layer.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Development Standards / Build Phase
```

### C. IT strategy foundations (Program Line G)

```text
Local Module PDFs (IT_Strategy_Foundation/)
        ↓
frameworks/it-strategy-foundations.md
standards/it-strategy-engagement-guide.md
```

### D. AI dual roadmap (2026-08)

```text
Internal AI utilization + people maturity roadmaps (not archived)
        ↓ generalize
frameworks/ai-adoption-roadmap.md
frameworks/ai-role-maturity.md
frameworks/ai-management-office.md (update)
knowledge/lessons/dual-roadmap-messaging.md
        ↓ record
knowledge/migrations/ai-dual-roadmap-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI Adoption / DX Roadmap
```

---

### E. Application outsourcing (Program Line J, 2026-08)

```text
Local AO PDFs — not archived
        ↓ generalize
frameworks/application-outsourcing-solution-planning.md
frameworks/ams-services-pyramid.md
frameworks/service-transition-approach.md
standards/ams-solution-plan-checklist.md
standards/deliverable-archetypes.md (Archetype I)
        ↓ record
knowledge/migrations/application-outsourcing-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Application Outsourcing / AMS Proposal
```

### F. Organizational memory (LinkedIn No.18–22)

```text
knowledge/source/linkedin/018/
        ↓ extract
knowledge/patterns/organizational-memory.md
        ↓ cross-link
frameworks/ai-adoption-roadmap.md (Initiative B)
frameworks/ai-role-maturity.md
knowledge/patterns/expertise-amplification.md
knowledge/patterns/operational-reality.md
        ↓ record
knowledge/migrations/linkedin-018.md
        ↓ continue (No.19)
knowledge/source/linkedin/019/
        ↓ extract
knowledge/patterns/exception-as-memory-entry.md
        ↓ standard
standards/writing.md (§De-AI Writing Pass)
        ↓ record
knowledge/migrations/linkedin-019.md
        ↓ continue (No.20)
knowledge/source/linkedin/020/
        ↓ extract
knowledge/patterns/connected-organizational-memory.md
        ↓ record
knowledge/migrations/linkedin-020.md
        ↓ continue (No.21)
knowledge/source/linkedin/021/
        ↓ extract
knowledge/patterns/memory-at-decision.md
        ↓ record
knowledge/migrations/linkedin-021.md
        ↓ continue (No.22)
knowledge/source/linkedin/022/
        ↓ extract
knowledge/patterns/standard-as-learned-memory.md
        ↓ record
knowledge/migrations/linkedin-022.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI Adoption / DX Roadmap, LinkedIn Writing
```

### G. Energy & utilities domain (Program Line K + existing patterns)

```text
Local retail customer program decks (Downloads/) — not archived
        ↓ generalize
domains/energy-utilities.md
standards/requirements-artifact-review.md
knowledge/patterns/experience-before-scope.md
knowledge/patterns/platform-build-vs-enablement.md
        ↓ existing generation/AM
knowledge/patterns/operational-reality.md
        ↓ record
knowledge/migrations/energy-utilities-domain-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Energy / Utilities, Proposal Review
```

### H. Change management (Program Line L)

```text
Local CM Day1–Day2 .ppt (Downloads/CM/) — not archived
        ↓ generalize (English structure only)
frameworks/change-management.md
knowledge/patterns/all-at-once-vs-stepwise-change.md
        ↓ cross-link
frameworks/transformation-pmo.md
standards/pmo-operating-guide.md
        ↓ record
knowledge/migrations/change-management-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Change Management, Transformation PMO
```

### I. Infrastructure outsourcing (Program Line M)

```text
Local ITO materials — not archived
        ↓ generalize
frameworks/infrastructure-outsourcing-solution-planning.md
knowledge/patterns/transition-vs-transformation-vs-realization.md
        ↓ cross-link
frameworks/application-outsourcing-solution-planning.md
frameworks/service-transition-approach.md
        ↓ record
knowledge/migrations/infrastructure-outsourcing-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Infrastructure Outsourcing / ITO Proposal
```

### J. SI solution planning & delivery leadership (Program Lines N–O)

```text
Local SI solution / delivery-leadership and delivery-management training — not archived
        ↓ generalize
frameworks/systems-integration-solution-planning.md
frameworks/delivery-leadership.md
knowledge/patterns/estimate-target-commitment.md
        ↓ extend
knowledge/patterns/transition-vs-transformation-vs-realization.md
        ↓ record
knowledge/migrations/si-delivery-leadership-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Systems Integration / SI Proposal, Delivery Leadership
```

### K. Public sector & defense IT (Program Line P)

```text
Local ministry-OA / defense-adjacent packs — not archived
        ↓ generalize (no specs, yen, inventories)
domains/public-defense.md
frameworks/public-it-procurement-support.md
knowledge/patterns/buyer-vs-seller-in-public-procurement.md
knowledge/patterns/shared-operator-vs-ministry-vs-municipality.md
knowledge/patterns/related-project-external-coordination-radar.md
playbooks/public-multi-lot-construction-pmo.md
        ↓ cross-link
frameworks/program-phases-investigation-to-requirements.md
standards/vendor-proposal-evaluation.md
        ↓ record
knowledge/migrations/public-defense-2026-08.md
knowledge/migrations/local-gov-shared-it-2026-08.md
knowledge/migrations/related-project-radar-and-et-case-pack-2026-08.md (radar + Line U skip of MM deck)
        ↓ task routing
CONTEXT_ROUTING.md  →  Public Sector / Defense IT, Public Procurement Support (buyer)
```

---

### K2. Transformation practice case pack (Program Line AA)

```text
Local enterprise transformation case pack 2019 — not archived
        ↓ generalize (structure only; no case stories / identifiers)
knowledge/patterns/transformation-practice-case-pack.md
        ↓ record
knowledge/migrations/related-project-radar-and-et-case-pack-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Transformation PMO / Program Governance (internal practice packaging)
```

---

### L. Azure enterprise (Program Line Q)

```text
Local private-API handover + sandbox cost notes — not archived
        ↓ generalize (no FQDN, yen, resource names)
technology/azure-enterprise.md
playbooks/private-api-connectivity-diagnosis.md
playbooks/azure-sandbox-cost-guard.md
knowledge/decisions/diagnose-from-gateway-not-client-error.md
knowledge/decisions/sandbox-cost-controls-before-resources.md
        ↓ record
knowledge/migrations/azure-enterprise-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Technology Architecture
```

---

### M. AI / transformation playbooks (Program Line R)

```text
Local playbook drafts — not archived
        ↓ generalize (no operator names, KPI figures, FQDN catalogs)
playbooks/ai-work-before-after.md
playbooks/ai-utilization-roadmap.md
playbooks/ai-poc-quality-review.md
playbooks/offering-review.md
playbooks/responsible-ai-assessment.md
playbooks/rag-structure-diagnosis.md
playbooks/interim-connectivity.md
knowledge/decisions/interim-connectivity-is-not-the-target.md
knowledge/decisions/buyer-owns-ai-poc-ground-truth.md
        ↓ record
knowledge/migrations/ai-playbooks-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI Adoption, AI PoC, Offering, RAI, Technology
```

---

### N. Private IT RFP and vendor selection (Program Line A, 2026-08 refresh)

```text
Local 2002–2003 RFP / evaluation originals + generalized MD drafts — body not archived
        ↓ generalize (no RFP text, scores, yen, vendor names)
frameworks/private-it-rfp.md
frameworks/vendor-delivery-model-gap-analysis.md
playbooks/private-it-rfp-vendor-selection.md
standards/vendor-proposal-evaluation.md (v1.1)
standards/vendor-key-person-interview.md
knowledge/patterns/scoring-vs-calibration.md
knowledge/patterns/reproposal-as-uncertainty-reduction.md
        ↓ record
knowledge/migrations/private-it-rfp-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Private IT RFP / Vendor Selection
```

---

### O. Multi-year enterprise engagements (Program Line S)

```text
Local 2013–2023 engagement folders — not archived
        ↓ generalize (no client names, yen, specs, bid bodies, media)
playbooks/pmo-function-standup.md
frameworks/dx-grand-design.md
frameworks/new-venture-three-track-assessment.md
knowledge/patterns/hybrid-talent-in-transformation.md
knowledge/patterns/borrowed-operating-model-must-fit.md
knowledge/patterns/multi-year-transformation-sequence.md
knowledge/patterns/sales-capacity-via-center-functions.md
        ↓ record
knowledge/migrations/enterprise-engagements-2013-2023-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Transformation PMO, DX Grand Design, New Venture, B2B Sales WF
```

---

### P. AI CoE / PgMO / Change split (2026 method notes)

```text
Local 2026 method deck + 2016–2018 change-plan structure — not archived
        ↓ generalize (no TCV, names, org charts, plan body)
knowledge/patterns/ai-coe-vs-pgmo-vs-change.md
frameworks/ai-management-office.md (v1.1)
frameworks/change-management.md (v1.1)
        ↓ record
knowledge/migrations/pgmo-ai-change-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI CoE / AI PgMO / AI Change, Change Management, AI Adoption
```

---

### Q. Program governance cadence (Program Line V)

```text
Local live PgMO cadence folders — not archived
        ↓ generalize (no client names, yen, minutes bodies, inspection results, plant/site names)
playbooks/program-governance-cadence.md
playbooks/cross-project-program-management.md
playbooks/cross-project-program-management-selfstudy.md
playbooks/strategy-scn.md  (upstream Gate 1 companion; coach edition)
playbooks/strategy-scn-selfstudy.md
playbooks/operations-transition-playbook.md  (downstream Gate 3–5)
playbooks/operations-transition-playbook-selfstudy.md
playbooks/stakeholder-activation-playbook.md  (cross-cutting activation tactic)
playbooks/stakeholder-activation-playbook-selfstudy.md
        ↓ record
knowledge/migrations/program-governance-cadence-2026-08.md
knowledge/migrations/cross-project-program-management-2026-08.md
knowledge/migrations/strategy-scn-2026-08.md
knowledge/migrations/operations-transition-2026-08.md
knowledge/migrations/stakeholder-activation-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Transformation PMO / Program Governance; Strategy Engagement / SCN
```

---

### R. Project management policy layer (Program Line Y)

```text
Local anonymized SI proposal §PM policy (Q2C-style; PPTX not in git)
        ↓ generalize (no client names, yen, EVM tables, tool brands, calendars)
knowledge/patterns/project-management-policy-layer.md
        ↓ connect
standards/development-management-guide.md
standards/pmo-operating-guide.md
playbooks/program-governance-cadence.md
        ↓ record
knowledge/migrations/project-management-policy-layer-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Transformation PMO / Development Standards
```

---

### S. Customer weekly/monthly status (Program Line Z)

```text
Local coaching recording 2026-08-24 — content not archived
        ↓ generalize (no client names, yen, personal names, schedule numbers, transcript)
standards/deliverable-archetypes.md Archetype J
knowledge/patterns/support-effort-classification.md
        ↓ connect
knowledge/patterns/project-management-policy-layer.md
core/author-voice.md
frameworks/top-down-thinking.md
playbooks/program-governance-cadence.md (pointer only)
playbooks/cross-project-program-management.md (pointer only)
        ↓ record
knowledge/migrations/customer-status-weekly-monthly-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Customer Status Report (Weekly / Monthly)
```

---

### T. Multi-vendor PgMO presence coaching (Program Line AB)

```text
Local mentor–mentee Slack thread export (.rtf) — content not archived
        ↓ generalize (no names, client/program IDs, yen, schedule actuals, raw dump)
knowledge/patterns/pgmo-presence-via-client-stance.md
        ↓ connect (no new type)
knowledge/patterns/related-project-external-coordination-radar.md
playbooks/cross-project-program-management.md
knowledge/lessons/pmo-professional-principles.md
        ↓ record
knowledge/migrations/pgmo-presence-client-stance-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Transformation PMO / Program Governance
```

---

### U. Monthly status / change / effort / buyer-gap coaching (Program Line AE)

```text
Local coaching recording 2026-08-28 — content not archived
        ↓ generalize (no client names, yen, personal names, schedule numbers, transcript)
knowledge/patterns/change-agent-vs-communication-plan.md
knowledge/patterns/unowned-work-in-effort-analysis.md
knowledge/patterns/buyer-side-gap-vs-vendor-pmo.md
        ↓ connect
standards/deliverable-archetypes.md Archetype J
knowledge/patterns/project-management-policy-layer.md
frameworks/change-management.md
frameworks/top-down-thinking.md
core/author-voice.md
playbooks/stakeholder-activation-playbook.md (pointer)
playbooks/cross-project-program-management.md (pointer)
        ↓ record
knowledge/migrations/coaching-20260828-change-effort-buyer-gap-2026-08.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Customer Status Report / Transformation PMO / Change Management
```

---

### V. Claude Foundations distillation and logical document unity (2026-09)

```text
Local CCAO-F post-exam notes + policy-discussion deck — not archived
        ↓ generalize (no credential, score, client names, schedules, architecture)
adapters/claude/CLAUDE.md
knowledge/lessons/ai-output-evaluation-terms.md
knowledge/patterns/logical-vs-physical-document-unity.md
        ↓ connect
core/ai-collaboration.md
standards/document-management-standard.md
knowledge/patterns/organizational-memory.md
knowledge/patterns/connected-organizational-memory.md
playbooks/ai-poc-quality-review.md
playbooks/rag-structure-diagnosis.md
playbooks/responsible-ai-assessment.md
        ↓ record
knowledge/migrations/claude-foundations-and-logical-unity-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI PoC, Responsible AI, AI Adoption, Investigation / Requirements
```

---

### W. Who vs lever family (2026-09)

```text
Local methodology deck on moving people — not archived
        ↓ generalize (no assessment product, questionnaire, site scores)
knowledge/patterns/who-vs-lever-family.md
playbooks/stakeholder-activation-playbook.md (v0.3 Chapter 3.4)
playbooks/stakeholder-activation-playbook-selfstudy.md
        ↓ connect
frameworks/change-management.md
knowledge/patterns/change-agent-vs-communication-plan.md
        ↓ record
knowledge/migrations/who-vs-lever-family-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Change Management, Transformation PMO
```

---

### X. WBS selfstudy and consultant skill map (2026-09)

```text
Local files 9 pack — md only; ①②③ bodies not overwritten
        ↓
playbooks/wbs-design-selfstudy.md
playbooks/wbs-design.md (v1.0 frontmatter)
frameworks/consultant-capability-skill-model.md (draft)
        ↓ connect
frameworks/capability-model.md
templates/wbs-breakdown-sheet.md
        ↓ record
knowledge/migrations/wbs-selfstudy-consultant-skill-map-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Consultant Enablement / Skill Map
```

---

### Y. Consultant skill model v0.6 and Role / Pilot (2026-09)

```text
Local S&T Cons Capa pack — md only; docx not archived
        ↓ replace v0.1 draft; add Role + Learning Map + Pilot worksheet
frameworks/consultant-capability-skill-model.md (v0.6, 4 Capability / 24 Skill)
frameworks/consultant-role-responsibility-model.md (v0.3)
frameworks/consultant-learning-map-example.md
frameworks/pilot-assessment-strategy-consultant.md
        ↓ connect
frameworks/capability-model.md
playbooks/operations-transition-playbook.md
playbooks/stakeholder-activation-playbook.md
        ↓ record
knowledge/migrations/consultant-skill-model-v06-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Consultant Enablement / Skill Map
```

---

### Z. Consultant skill model UX split (2026-09)

```text
Local S&T Cons capa 260902_2313 — md only; Directory not in pack
        ↓ Manager Source of Truth; Assessor-owned Assessment; Directory-first handoff
frameworks/consultant-capability-skill-model.md (v0.6.2)
frameworks/consultant-role-responsibility-model.md (v0.3.1)
frameworks/pilot-assessment-strategy-consultant.md
        ↓ connect (playbook filenames already in repo)
playbooks/operations-transition-playbook.md
playbooks/stakeholder-activation-playbook.md
        ↓ record
knowledge/migrations/consultant-skill-model-ux-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Consultant Enablement / Skill Map
```

---

### AA. Between-PJ review viewpoints (2026-09)

```text
Local weekly working pack on a running multi-project program — not archived
        ↓ generalize (no client / plant / product IDs, transcript, filled matrices)
knowledge/patterns/scn-as-landscape-not-completeness.md
knowledge/patterns/topology-map-vs-issue-log.md
knowledge/patterns/formulation-comms-vs-adoption-comms.md
        ↓ connect
playbooks/strategy-scn.md
playbooks/cross-project-program-management.md
frameworks/strategic-capability-network.md
frameworks/change-management.md
standards/consulting-review.md
core/author-voice.md
        ↓ record
knowledge/migrations/pj-between-review-viewpoints-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  SCN / Findings, Transformation PMO, Change Management, Proposal Review
```

---

### AB. Skill Directory and Financial Analysis entry (2026-09)

```text
Local pack ALL_260902_2335 — md only; docx not archived
        ↓ register Directory (previously pointer-only) + IV entry material
frameworks/skill-playbook-directory.md
frameworks/financial-analysis-for-consultants.md
frameworks/consultant-capability-skill-model.md (v0.6.3)
frameworks/consultant-role-responsibility-model.md (v0.3.2)
frameworks/pilot-assessment-strategy-consultant.md
        ↓ record
knowledge/migrations/consultant-skill-directory-financial-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Consultant Enablement / Skill Map
```

---

### AC. Capability Model path correction (2026-09)

```text
Local pack FInal_260902_2347 — md only; docx not archived
        ↓ record: ③ / 横串 already in repo; missing-file look-up used operations-transition.md
frameworks/consultant-capability-skill-model.md (v0.6.4)
        ↓ keep repo Directory (pack snapshot was older)
frameworks/skill-playbook-directory.md
        ↓ record
knowledge/migrations/consultant-skill-model-path-correction-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Consultant Enablement / Skill Map
```

---

### AD. CCAR Agentic / MCP / Subagent (2026-09)

```text
Local CCAR study cheat sheets — not archived (no exam items / scores)
        ↓ generalize
knowledge/patterns/workflow-vs-agent-vs-human.md
knowledge/patterns/mcp-as-integration-not-authority.md
knowledge/patterns/subagent-when-isolation-justifies-cost.md
        ↓ connect
adapters/claude/CLAUDE.md (v1.1)
frameworks/human-oversight.md
knowledge/patterns/authority-levels.md
knowledge/patterns/ai-capability-vs-authority.md
        ↓ record
knowledge/migrations/ccar-agentic-mcp-subagents-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Agent / MCP / Subagent Design, Responsible AI, AI Governance
```

---

### AE. CCAR MCP Part 2 (2026-09)

```text
Local CCAR MCP Part 2 cheat sheet — not archived
        ↓ extend (Part 1 / Subagents already ingested)
knowledge/patterns/mcp-as-integration-not-authority.md
adapters/claude/CLAUDE.md (v1.2)
        ↓ record
knowledge/migrations/ccar-mcp-part2-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Agent / MCP / Subagent Design
```

---

### AF. Site-led activation first (2026-09)

```text
Local CM working deck 2026-09-04 — recording not archived; no transcript
        ↓ generalize (no client / site / org-redesign / named people)
knowledge/patterns/activation-first-for-site-led-work.md
        ↓ connect
knowledge/patterns/formulation-comms-vs-adoption-comms.md
playbooks/stakeholder-activation-playbook.md
frameworks/change-management.md
        ↓ record
knowledge/migrations/site-led-activation-first-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Change Management
```

---

### AG. CCAR Prompt Evaluation and Claude API (2026-09)

```text
Local CCAR cheat sheets 2026-09-08 — not archived
        ↓ generalize (no exam items / scores)
knowledge/patterns/define-success-before-prompt-change.md
knowledge/patterns/llm-judgment-vs-deterministic-enforcement.md
        ↓ connect
knowledge/lessons/ai-output-evaluation-terms.md
adapters/claude/CLAUDE.md (v1.3)
playbooks/ai-poc-quality-review.md
        ↓ record
knowledge/migrations/ccar-prompt-eval-and-api-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI PoC, Responsible AI, Agent / MCP
```

---

### AH. CCAR Prompt Engineering Techniques (2026-09)

```text
Local CCAR cheat sheet 2026-09-09 — not archived
        ↓ generalize (evaluation + enforcement already ingested)
knowledge/patterns/explicit-before-elaborate-prompt.md
        ↓ connect
knowledge/patterns/define-success-before-prompt-change.md
adapters/claude/CLAUDE.md (v1.4)
        ↓ record
knowledge/migrations/ccar-prompt-engineering-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI PoC, Agent / MCP
```

---

### AI. SI Project Literacy (2026-09)

```text
Local draft si-project-literacy_5.md — not archived (no client names / Pilot scores)
        ↓ register Cap II Prerequisite candidate (draft until Pilot)
frameworks/si-project-literacy.md (v0.6)
        ↓ connect
playbooks/cross-project-program-management.md (+ selfstudy)
frameworks/skill-playbook-directory.md
frameworks/consultant-capability-skill-model.md (v0.6.5)
        ↓ record
knowledge/migrations/si-project-literacy-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Transformation PMO, Consultant Enablement
```

---

### AJ. Human Reserved two rationales — draft (2026-09)

```text
Author draft pattern for LinkedIn No.23–24 — source not yet published/archived
        ↓ register draft pattern
knowledge/patterns/human-reserved-two-rationales.md
        ↓ connect
knowledge/patterns/ai-capability-vs-authority.md
knowledge/patterns/authority-levels.md
knowledge/patterns/expertise-amplification.md
knowledge/patterns/exception-as-memory-entry.md
knowledge/index/linkedin-series-index.md (Human Reserved Arc placeholder)
        ↓ record
knowledge/migrations/human-reserved-two-rationales-draft-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI Governance, AI Adoption, Responsible AI
```

---

### AK. CCAR Tool Use with Claude (2026-09)

```text
Local CCAR cheat sheet 2026-09-11 — not archived (no exam items / scores)
        ↓ generalize (MCP / API enforcement already ingested)
knowledge/patterns/tool-output-as-untrusted-data.md
        ↓ connect
knowledge/patterns/llm-judgment-vs-deterministic-enforcement.md
knowledge/patterns/mcp-as-integration-not-authority.md
adapters/claude/CLAUDE.md (v1.5)
        ↓ record
knowledge/migrations/ccar-tool-use-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Agent / MCP, Responsible AI
```

---

### AL. CCAR RAG and Agentic Search (2026-09)

```text
Local CCAR cheat sheet 2026-09-11 — not archived (no exam items / scores)
        ↓ generalize (static vs live already in MCP pattern; table diagnosis already in rag playbook)
knowledge/patterns/choose-access-by-volatility.md
        ↓ connect
knowledge/patterns/mcp-as-integration-not-authority.md
playbooks/rag-structure-diagnosis.md
adapters/claude/CLAUDE.md (v1.6)
        ↓ record
knowledge/migrations/ccar-rag-agentic-search-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI PoC, Agent / MCP, Energy / Utilities
```

---

### AM. Interim as confirmation set (2026-09)

```text
Local interim-report pack 2026-09-14/15 — not archived (no client IDs / filled rows / recordings)
        ↓ generalize (between-PJ extraction and site-led activation already ingested)
knowledge/patterns/interim-as-confirmation-set.md
        ↓ connect
standards/consulting-review.md (v0.11)
standards/deliverable-archetypes.md (v1.5)
core/author-voice.md
        ↓ record
knowledge/migrations/interim-as-confirmation-set-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Proposal review, Transformation PMO, Change Management
```

---

### AN. Stay then re-propose on handover (2026-09)

```text
Local working session 2026-09-16 — not archived (no client IDs / minutes / decks)
        ↓ generalize (interim confirmation and site-led activation already ingested)
knowledge/patterns/stay-then-repropose-on-handover.md
        ↓ connect
knowledge/patterns/interim-as-confirmation-set.md
knowledge/patterns/activation-first-for-site-led-work.md
knowledge/patterns/buyer-side-gap-vs-vendor-pmo.md
core/author-voice.md
        ↓ record
knowledge/migrations/stay-then-repropose-on-handover-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Transformation PMO, Change Management
```

---

### AO. CCAR Features of Claude (2026-09)

```text
Local CCAR cheat sheet 2026-09-17 — not archived (no exam items / scores)
        ↓ generalize (volatility, Tool Use, and LLM vs app enforcement already ingested)
knowledge/patterns/match-capability-to-context-job.md
        ↓ connect
knowledge/patterns/choose-access-by-volatility.md
knowledge/patterns/llm-judgment-vs-deterministic-enforcement.md
adapters/claude/CLAUDE.md (v1.7)
        ↓ record
knowledge/migrations/ccar-features-of-claude-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Agent / MCP, AI PoC
```

---

### AP. Cross-project issue-list response-plan review (2026-09)

```text
Local review notes on an AI-drafted cross-project issue list — content not archived
        ↓ generalize (no client names, subcommittee/program IDs, personal names, dates, yen)
playbooks/cross-project-program-management.md §8.8
standards/consulting-review.md §AI-Drafted Content Check
        ↓ connect
knowledge/patterns/pgmo-presence-via-client-stance.md
standards/writing.md §De-AI Writing Pass
        ↓ record
knowledge/migrations/cross-project-issue-response-review-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Transformation PMO / Program Governance; Proposal Review
```

---

### AQ. Slide design standard and candidate Skills (2026-09)

```text
carnot-tech/consulting-pptx-skill references/slide-rules.md (MIT) — not copied; 9 items rewritten
        ↓ generalize (no brand values, no pitch-deck rules)
standards/slide-design.md (v0.1 draft trial)
        ↓ connect
standards/writing.md §Slide Writing (pointer)
frameworks/consultant-capability-skill-model.md (v0.7 §1.6 candidates: SI Project Literacy Skill — Option B; Communication Evidence)
frameworks/si-project-literacy.md (v0.6.1 Appendix: A/B comparison)
        ↓ record
knowledge/migrations/slide-design-and-candidate-skills-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Proposal Review; Consultant Enablement
```

---

### AR. Field practitioner eval before UAT (2026-09)

```text
Local buyer-side prototype briefing + blank feedback workbook — not archived (no client IDs / plants / people / filled rows / vendor decks)
        ↓ generalize (buyer PoC review and ground-truth ownership already ingested)
knowledge/patterns/field-practitioner-eval-before-uat.md
        ↓ connect
playbooks/ai-poc-quality-review.md
knowledge/decisions/buyer-owns-ai-poc-ground-truth.md
knowledge/patterns/define-success-before-prompt-change.md
domains/energy-utilities.md
        ↓ record
knowledge/migrations/field-eval-and-harness-three-layer-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI PoC; Energy / Utilities
```

---

### AS. Skills point to rules, not the source (2026-09)

```text
Local harness-engineering briefing for strategy consulting — not archived (no client names / product catalogs / hour counts)
        ↓ generalize (capability-to-context-job and subagent isolation already ingested)
knowledge/patterns/skills-point-to-rules-not-source.md
        ↓ connect
knowledge/patterns/match-capability-to-context-job.md
knowledge/patterns/subagent-when-isolation-justifies-cost.md
core/ai-collaboration.md
adapters/claude/CLAUDE.md (v1.8)
        ↓ record
knowledge/migrations/field-eval-and-harness-three-layer-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Agent / MCP
```

---

### AT. Final cut hands over decision themes (2026-09)

```text
Local final-report pack 2026-09-29 — not archived (no client IDs / plants / filled rows / decks)
        ↓ generalize (interim confirmation, handover stay, topology vs log, and §8.8 already ingested)
knowledge/patterns/final-cut-hands-over-decision-themes.md
        ↓ connect
knowledge/patterns/interim-as-confirmation-set.md
knowledge/patterns/stay-then-repropose-on-handover.md
knowledge/patterns/topology-map-vs-issue-log.md
playbooks/cross-project-program-management.md §8.8 (v0.9.3)
standards/consulting-review.md (v0.15)
        ↓ record
knowledge/migrations/final-cut-decision-themes-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Transformation PMO; Change Management; Proposal Review
```

---

### AU. Issue-structuring Skill reserves three judgments (2026-09)

```text
Local Skill draft + fictional first-pass trial — trial memo not archived
        ↓ generalize (harness three-layer and Why→What→How already ingested)
.cursor/skills/issue-structuring/SKILL.md
knowledge/patterns/issue-structuring-reserves-three-judgments.md
        ↓ connect
standards/strategy-engagement-guide.md (v1.1)
frameworks/thinking-patterns/pattern-01-why-what-how.md
frameworks/consulting-strategy-process.md (v1.1)
knowledge/patterns/skills-point-to-rules-not-source.md
adapters/cursor/CURSOR.md (v0.10)
        ↓ record
knowledge/migrations/issue-structuring-skill-2026-09.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Strategy Engagement
```

---

### AV. Cutover risk families then four controls (2026-10)

```text
Local generic migration-risk brief — PDF not archived
        ↓ generalize (take-on, introduction vs transition, stepwise change, RAID already ingested)
knowledge/patterns/cutover-risk-families-then-four-controls.md
        ↓ connect
knowledge/patterns/transition-vs-transformation-vs-realization.md
knowledge/patterns/all-at-once-vs-stepwise-change.md
frameworks/service-transition-approach.md
playbooks/operations-transition-playbook.md
        ↓ record
knowledge/migrations/cutover-risk-governance-2026-10.md
        ↓ task routing
CONTEXT_ROUTING.md  →  SI Proposal; Delivery Leadership; AMS
```

---

### AW. Experience-preserving AI workflow — draft (2026-10)

```text
No.25 final-candidate EN/JA — archived as draft, not published
        ↓ extract (second practitioner note folded in; not a second pattern)
knowledge/patterns/experience-preserving-ai-workflow.md
knowledge/source/linkedin/025/
        ↓ connect
knowledge/patterns/human-reserved-two-rationales.md
knowledge/patterns/expertise-amplification.md
knowledge/patterns/exception-as-memory-entry.md
knowledge/patterns/organizational-memory.md
frameworks/ai-role-maturity.md
knowledge/index/linkedin-series-index.md (Human Reserved Arc No.23–25, draft)
        ↓ record
knowledge/migrations/experience-preserving-ai-workflow-draft-2026-10.md
        ↓ task routing
CONTEXT_ROUTING.md  →  AI Governance, AI Adoption, Responsible AI
```

---

### AX. Client Advisor — role, agenda, three questions (2026-10)

```text
Local Sobel Client Advisor Masterclass 2021–2022 — PDFs not archived
        ↓ generalize (question bank, invitation text, and worksheets excluded)
frameworks/client-advisor.md
knowledge/patterns/walk-in-as-peer.md
knowledge/patterns/agenda-is-not-the-project.md
knowledge/patterns/three-questions-per-meeting.md
        ↓ connect
frameworks/consultant-capability-skill-model.md (v0.7.1, 〔候補〕, not in the 24)
frameworks/skill-playbook-directory.md
        ↓ record
knowledge/migrations/client-advisor-masterclass-2026-10.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Client Meeting; Consultant Enablement
```

---

### AY. Executive visit prep — C-suite modules (2026-12)

```text
Local Sobel Client Advisor Masterclass 2021–2022 — PDFs not archived
        ↓ generalize (stories, question scripts, worksheets excluded)
frameworks/client-advisor.md (v1.1, §6–12)
playbooks/executive-visit-prep.md
knowledge/patterns/value-for-time-before-the-deck.md
knowledge/patterns/proposal-after-preconditions.md
knowledge/patterns/reframe-on-the-compass.md
        ↓ record
knowledge/migrations/client-advisor-c-suite-2026-12.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Executive Visit Prep; Client Meeting
```

---

### AZ. EE&U Industry Gold Badge review (2026-12)

```text
Local SME review draft + Industry Badge Guide Line — originals not archived
        ↓ generalize (applicant sheets and names excluded)
playbooks/industry-gold-badge-review.md
        ↓ record
knowledge/migrations/industry-gold-badge-review-2026-12.md
        ↓ task routing
CONTEXT_ROUTING.md  →  Industry Gold Badge Review
```

---

## Level 4 — CONTEXT_ROUTING Task Map (summary)

Full detail in `CONTEXT_ROUTING.md`. High-traffic routes:

| Task | Primary loads |
|------|----------------|
| Proposal review | `standards/consulting-review.md` (artifact job before MECE; §AI-Drafted Content Check if AI-written), `deliverable-archetypes.md`, `writing.md`, `slide-design.md` if slide pages, `interim-as-confirmation-set.md` if an interim pack is the working extraction, `final-cut-hands-over-decision-themes.md` if a closing pack walks rows or locks next-mode |
| Customer weekly/monthly status | `deliverable-archetypes.md` Archetype J, `author-voice.md`, `project-management-policy-layer.md`, `support-effort-classification.md`, `change-agent-vs-communication-plan.md` / `unowned-work-in-effort-analysis.md` / `buyer-side-gap-vs-vendor-pmo.md` as needed, cadence / cross-project playbooks |
| IT strategy | `frameworks/it-strategy-foundations.md`, `standards/it-strategy-engagement-guide.md`, `playbooks/strategy-scn.md` (if SCN → projectization) |
| Strategy engagement / SCN | `consulting-strategy-process.md`, `strategy-engagement-guide.md`, `strategic-capability-network.md`, `scn-creation-guide.md`, `playbooks/strategy-scn.md` (sequence / Gate 1), `wbs-design.md` if Gate 2 WBS, `scn-as-landscape-not-completeness.md` if overlaying running PJs, `issue-structuring-reserves-three-judgments.md` if first-pass scoping or a How-first question, `.cursor/skills/issue-structuring/SKILL.md` if producing the memo |
| Consultant enablement / skill map | `skill-playbook-directory.md` (learner first read), `consultant-capability-skill-model.md` (v0.7.2, Manager SoT; 〔候補〕 not counted), `consultant-role-responsibility-model.md` (Required Level), `pilot-assessment-strategy-consultant.md` if Assessor 1on1, `financial-analysis-for-consultants.md` if Company／Financial Analysis, `si-project-literacy.md` if Cap II / ② and learner lacks SI experience (candidate Skill material), `client-advisor.md` and `playbooks/executive-visit-prep.md` if developing the candidate Skill Client Advisor, `consultant-learning-map-example.md` if generating a map, `capability-model.md` (client org — do not merge) |
| Executive visit prep | `playbooks/executive-visit-prep.md`, `frameworks/client-advisor.md`, `value-for-time-before-the-deck.md`, `proposal-after-preconditions.md`, `reframe-on-the-compass.md` |
| Industry Gold Badge review (EE&U) | `playbooks/industry-gold-badge-review.md`; `domains/energy-utilities.md` only if the industry content itself is in question |
| Client meeting / advisor conversation | `frameworks/client-advisor.md`, `walk-in-as-peer.md`, `agenda-is-not-the-project.md`, `three-questions-per-meeting.md`; visit playbook if the task is a C-suite visit, deck review, or task list; activation playbook only if the issue is why a person will not act |
| PMO / transformation | `frameworks/transformation-pmo.md`, `playbooks/pmo-function-standup.md`, `playbooks/program-governance-cadence.md`, `playbooks/strategy-scn.md` (upstream Gate 1), `playbooks/cross-project-program-management.md` (§8.8 if reviewing issue-list response plans), `frameworks/si-project-literacy.md` (if SI未経験 and ② facts cannot yet become blast-radius questions), `playbooks/operations-transition-playbook.md` (Gate 3–5), `playbooks/stakeholder-activation-playbook.md` (if a specific person must act), `knowledge/patterns/related-project-external-coordination-radar.md` (if adjacent/external radar), `knowledge/patterns/topology-map-vs-issue-log.md` (if diagram is asked to carry issues), `knowledge/patterns/interim-as-confirmation-set.md` (if interim walks every extracted row), `knowledge/patterns/stay-then-repropose-on-handover.md` (if sponsor / PMO owner is changing and continuation is being locked outgoing), `knowledge/patterns/final-cut-hands-over-decision-themes.md` (if a final report walks issue rows or treats schedule / workshop mode as locked), `knowledge/patterns/pgmo-presence-via-client-stance.md` (if presence lost to trusted incumbent), `knowledge/patterns/buyer-side-gap-vs-vendor-pmo.md` (if vendor PMO is treated as buyer-side gap cover), `knowledge/patterns/transformation-practice-case-pack.md` (if internal practice packaging), `standards/pmo-operating-guide.md`, `knowledge/patterns/project-management-policy-layer.md` (if project-layer policy TOC), Archetype J if customer status, `frameworks/change-management.md` |
| DX grand design | `frameworks/dx-grand-design.md`, change / roadmap as needed |
| New venture assessment | `frameworks/new-venture-three-track-assessment.md` |
| B2B sales workflow | `knowledge/patterns/sales-capacity-via-center-functions.md` |
| Change management | `frameworks/change-management.md`, `all-at-once-vs-stepwise-change.md`, `change-agent-vs-communication-plan.md` (agent hunt ≠ communication plan), `change-catalogue-is-not-the-plan.md` (catalogue ≠ plan; field-use screen), `formulation-comms-vs-adoption-comms.md` (formulation vs adoption; kick conditions first), `activation-first-for-site-led-work.md` (HQ-closable vs site-led; theme before site; criteria before site name), `who-vs-lever-family.md` (who ≠ lever family), `interim-as-confirmation-set.md` if involvement vs calendar is silently traded, `stay-then-repropose-on-handover.md` if workshop options are being locked by the outgoing owner, `final-cut-hands-over-decision-themes.md` if a closing CM pack treats workshop mode or site name as decided, `pmo-operating-guide.md` §CM, `playbooks/stakeholder-activation-playbook.md` (person-level), `playbooks/operations-transition-playbook.md` Chapter 7 (ops adoption) |
| AI CoE / PgMO / Change | `knowledge/patterns/ai-coe-vs-pgmo-vs-change.md`, `ai-management-office.md`, `transformation-pmo.md`, `change-management.md` |
| AI adoption / DX roadmap | `frameworks/ai-adoption-roadmap.md`, `playbooks/ai-utilization-roadmap.md`, `playbooks/ai-work-before-after.md`, `logical-vs-physical-document-unity.md` if document unification is the AI enabler, `human-reserved-two-rationales.md` if junior training-ground work is being automated (draft), `experience-preserving-ai-workflow.md` if AI is compressing the work juniors used to learn from (draft) |
| AI PoC quality (buyer) | `playbooks/ai-poc-quality-review.md`, `rag-structure-diagnosis.md`, `buyer-owns-ai-poc-ground-truth.md`, `ai-output-evaluation-terms.md` if scoring an answer, `define-success-before-prompt-change.md` if prompts are being tuned, `explicit-before-elaborate-prompt.md` if the prompt is being lengthened before the task is clear, `logical-vs-physical-document-unity.md` if corpus / store strategy is open, `choose-access-by-volatility.md` if static vs RAG vs live vs agentic search is open, `match-capability-to-context-job.md` if persistent context or dumping all files is open, `field-practitioner-eval-before-uat.md` if field practitioners try a prototype before UAT |
| Offering review | `playbooks/offering-review.md`, `change-management.md`, `transformation-pmo.md` |
| Responsible AI assessment | `playbooks/responsible-ai-assessment.md`, `human-oversight.md`, `decision-ownership.md`, `ai-output-evaluation-terms.md` if classifying output failures, `workflow-vs-agent-vs-human.md` / `mcp-as-integration-not-authority.md` if autonomy or live tools, `llm-judgment-vs-deterministic-enforcement.md` if the model is asked to authorize, `tool-output-as-untrusted-data.md` if tool results could contain instructions, `choose-access-by-volatility.md` if RAG is treated as live, `human-reserved-two-rationales.md` if HITL is treated as one category (draft), `experience-preserving-ai-workflow.md` if the proposed fix is review of finished AI output (draft) |
| Agent / MCP / Subagent design | `workflow-vs-agent-vs-human.md`, `mcp-as-integration-not-authority.md` if live tools or tool contracts, `choose-access-by-volatility.md` if static vs RAG vs live vs agentic search, `match-capability-to-context-job.md` if persistent context vs retrieval vs tools vs structured output is open, `skills-point-to-rules-not-source.md` if Skill / Rule / Knowledge harness or stuffing procedure into the trigger, `llm-judgment-vs-deterministic-enforcement.md` if API / app boundary, `tool-output-as-untrusted-data.md` if tool results could contain instructions, `define-success-before-prompt-change.md` if prompts are being tuned, `explicit-before-elaborate-prompt.md` if the fix is a longer prompt rather than a clearer one, `subagent-when-isolation-justifies-cost.md` if splitting agents, `authority-levels.md`, `human-oversight.md`, `adapters/claude/CLAUDE.md` if Claude |
| Energy / utilities | `domains/energy-utilities.md`, `operational-reality.md`, `requirements-artifact-review.md` (if requirements), `choose-access-by-volatility.md` if manuals vs live equipment state, `field-practitioner-eval-before-uat.md` if field practitioners evaluate an AI prototype, `final-cut-hands-over-decision-themes.md` if a multi-PJ closing pack walks rows |
| Public sector / defense IT | `domains/public-defense.md`, `public-it-procurement-support.md` (if buyer), `buyer-vs-seller-in-public-procurement.md`, shared-operator pattern + multi-lot construction PMO playbook if concurrent lots, `related-project-external-coordination-radar.md` if adjacent/external coordination |
| Private IT RFP / vendor selection | `frameworks/private-it-rfp.md`, `playbooks/private-it-rfp-vendor-selection.md`, `vendor-proposal-evaluation.md`, calibration / re-proposal patterns |
| Development standards / build / FIS audit mapping | `development-standards-framework.md`, related build standards, `document-id-registry.md` when assigning AIOS-REC/COV/BLD IDs, `fis-system-audit-as-assurance.md` when audit guidance or tech/ops/facility criteria apply, `project-management-policy-layer.md` when vendor PM-policy chapter applies |
| Application outsourcing / AMS | `application-outsourcing-solution-planning.md`, `ams-services-pyramid.md`, `service-transition-approach.md`, `ams-solution-plan-checklist.md`, `playbooks/operations-transition-playbook.md` (if Transition Manager coaching), `cutover-risk-families-then-four-controls.md` if the work is moving applications / data not taking on run |
| Infrastructure outsourcing / ITO | `infrastructure-outsourcing-solution-planning.md`, `transition-vs-transformation-vs-realization.md`, `playbooks/operations-transition-playbook.md` (if take-on coaching) |
| Systems integration / SI proposal | `systems-integration-solution-planning.md`, `estimate-target-commitment.md`, `cutover-risk-families-then-four-controls.md` if the program is moving applications / data |
| Delivery leadership | `delivery-leadership.md`, `transformation-pmo.md`, `change-management.md`, `playbooks/operations-transition-playbook.md` (if service introduction / take-on), `cutover-risk-families-then-four-controls.md` if cutover risk is collapsed into one row or a second Migration PMO is proposed |
| Azure / private API / sandbox cost | `technology/azure-enterprise.md`, connectivity and cost playbooks, related `decisions/` |
| LinkedIn / Note writing | `standards/writing.md` (§De-AI Writing Pass), series `source/`, related `patterns/` and `frameworks/` |
| Knowledge migration | `AI_OPERATING_MANUAL.md`, source asset, migration workflow |
| Repository maintenance | `ARCHITECTURE.md`, `master-index.md` (this file) |

---

## Maintenance — Update on Every Knowledge Expansion

When adding or migrating knowledge, update **in the same change set**:

| Change type | Update |
|-------------|--------|
| New file in `core/`, `standards/`, `frameworks/`, `playbooks/`, `technology/`, `knowledge/patterns|lessons|decisions` | This file — Level 3 tree and counts |
| New LinkedIn / Note source folder | `linkedin-series-index.md` + this file if structure changes |
| Legacy PDF extraction | `legacy-source-index.md` + this file Level 4 example if new Program Line |
| New migration | `knowledge/migrations/*.md` + migration checklist items below |
| New task route or load list | `CONTEXT_ROUTING.md` |
| Directory responsibility change | `ARCHITECTURE.md` §6 |
| Meaningful release | `CHANGELOG.md` (when present) |

**Migration checklist extension** (after cross-references):

1. Update domain index (`linkedin-series-index.md` or `legacy-source-index.md`) if applicable  
2. Update **this file** (`master-index.md`) — assets, counts, Level 4 flows  
3. Update `CONTEXT_ROUTING.md` if new assets should load for a task type  
4. Update `ARCHITECTURE.md` §6 only if layer responsibilities change  

Set **Last updated** at top of this file when edited.

---

## Related Documents

| Document | Role |
|----------|------|
| `ARCHITECTURE.md` | 8-layer design, directory responsibilities |
| `AI_OPERATING_MANUAL.md` | How AI executes and migrates knowledge |
| `CONTEXT_ROUTING.md` | Task → minimum context (operational loading) |
| `adapters/cursor/CURSOR.md` | Cursor-specific migration and search behavior |
