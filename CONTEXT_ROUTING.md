# Kazuaki Tanaka AI OS

# CONTEXT_ROUTING

Version: v1.56

## Purpose

This file tells AI systems which knowledge should be loaded for each type of task.

**Navigation vs loading:** For a full 3–4 level map of repository assets, see `knowledge/index/master-index.md`. This file selects the **minimum sufficient subset** per task—not the entire knowledge base.

Principles:
- Load the minimum sufficient context.
- Prefer relevance over volume.
- Always load Core first.
- Apply Standards before producing outputs.
- Load Frameworks and Domains only when relevant.

---

# Global Context (Always)

Load:

- AI_OPERATING_MANUAL.md
- core/principles.md
- core/identity.md
- core/values.md
- core/reasoning.md
- core/author-voice.md

---

# Proposal Review

Load:
- standards/consulting-review.md (incl. §AI-Drafted Content Check if the draft was AI-written)
- standards/deliverable-archetypes.md
- standards/writing.md
- standards/slide-design.md (if drafting or reviewing slide pages — title wording, left-to-right layout, table axes; draft trial)
- core/author-voice.md
- knowledge/lessons/author-voice-archetypes-legacy.md (Archetype 1: Proposal)
- frameworks/consulting-strategy-process.md (if problem definition or approach is weak)
- standards/strategy-engagement-guide.md (if scoping or logic tree review needed)
- frameworks/operating-model.md
- frameworks/capability-model.md
- Relevant domain files (`domains/energy-utilities.md` if energy / utilities; `domains/public-defense.md` if public / defense)
- Relevant project context

Focus:
- Artifact job before MECE / completeness (landscape ≠ issue log ≠ hearing request ≠ interim confirmation set)

Outputs:
- Executive assessment
- Gaps
- Risks
- Recommendations

---

# AI PoC Quality Review (buyer)

Load:
- playbooks/ai-poc-quality-review.md
- knowledge/decisions/buyer-owns-ai-poc-ground-truth.md
- playbooks/rag-structure-diagnosis.md (if retrieval vs table/structure)
- playbooks/responsible-ai-assessment.md (if principles / accountability)
- knowledge/lessons/ai-output-evaluation-terms.md (if scoring a single answer: accuracy vs completeness vs groundedness)
- knowledge/patterns/define-success-before-prompt-change.md (if prompts are being tuned without success criteria, edge cases, or regression checks)
- knowledge/patterns/explicit-before-elaborate-prompt.md (if the prompt is being lengthened before the task/output is explicit)
- knowledge/patterns/logical-vs-physical-document-unity.md (if the AI corpus / document-store strategy is still open)
- knowledge/patterns/choose-access-by-volatility.md (if choosing static vs RAG vs live vs agentic search)
- knowledge/patterns/match-capability-to-context-job.md (if persistent project context, structured output, or dumping all files into context)
- knowledge/patterns/field-practitioner-eval-before-uat.md (if field practitioners try a prototype before UAT)
- standards/vendor-proposal-evaluation.md (if scoring-sheet design, not AI metrics)
- standards/consulting-review.md

Focus:
- Requirement → scenario → metric → pass condition
- Ground truth owned by the business
- Retrieval vs answer vs business vs operations
- Go / Conditional Go / No-Go, not “it ran”
- RAG is not live data; match access path to volatility
- Persist only stable reusable knowledge; relevant context beats maximum context
- Field eval is fitness, not an accuracy contest; one query one row; two waves; do not use prototype answers live

---

# Offering Review

Load:
- playbooks/offering-review.md
- standards/consulting-review.md
- frameworks/change-management.md
- frameworks/transformation-pmo.md

Focus:
- To-Be ≠ transformation mechanism ≠ offering
- Program management vs change management
- Pain → value → what the client buys

---

# Responsible AI Assessment

Load:
- playbooks/responsible-ai-assessment.md
- frameworks/human-oversight.md
- frameworks/decision-ownership.md
- frameworks/ai-governability.md
- domains/public-defense.md (if authorization / evidence)
- domains/energy-utilities.md (if operational reality)
- knowledge/lessons/ai-output-evaluation-terms.md (if classifying output failures or bias vs accuracy)
- knowledge/patterns/workflow-vs-agent-vs-human.md (if autonomy, stop/retry, or HITL thresholds)
- knowledge/patterns/mcp-as-integration-not-authority.md (if live tools / data access)
- knowledge/patterns/choose-access-by-volatility.md (if RAG is treated as live, or static snapshots answer current state)
- knowledge/patterns/llm-judgment-vs-deterministic-enforcement.md (if the model is being asked to authorize or execute)
- knowledge/patterns/tool-output-as-untrusted-data.md (if tool results, resources, or external content could contain instructions)
- knowledge/patterns/human-reserved-two-rationales.md (if HITL is treated as one category — Authority vs Development; draft until No.23–24)
- knowledge/patterns/experience-preserving-ai-workflow.md (if the proposed fix is review of finished AI output, or junior learning is being designed; draft until No.25)
- knowledge/patterns/define-success-before-prompt-change.md (if prompt tuning is treated as quality assurance)

Focus:
- Accountability first, then failure impact, data, transparency, fairness
- Evidence and owner per principle
- Do not copy NIST / vendor principle catalogs
- Tool / resource output is untrusted data; do not treat it as instruction

---

# Vendor Proposal Evaluation

Load:
- standards/vendor-proposal-evaluation.md
- knowledge/patterns/scoring-vs-calibration.md
- knowledge/patterns/reproposal-as-uncertainty-reduction.md (if first-stage gaps)
- standards/vendor-key-person-interview.md (if named PM / key people)
- playbooks/private-it-rfp-vendor-selection.md (if end-to-end selection)
- standards/deliverable-archetypes.md (Archetype B)
- standards/consulting-review.md
- core/author-voice.md
- knowledge/lessons/author-voice-archetypes-legacy.md (Archetype 2)
- Relevant RFP / domain context (if available, non-confidential)

Focus:
- Evaluation criteria design (rationale per scoring point)
- Understanding / capability / credibility / estimate / contractability
- Even-stage scoring; calibrate variance instead of averaging
- Value-add definition
- First vs second evaluation
- Fair comparison across vendors

Do not load public-procurement protest logic unless the engagement is buyer-side public sector.

Outputs:
- Evaluation sheet design
- Scoring rationale
- Gap / concern summary
- Shortlist or selection recommendation with evidence

---

# Private IT RFP / Vendor Selection

Load:
- frameworks/private-it-rfp.md
- frameworks/vendor-delivery-model-gap-analysis.md (if prime vs in-house / lot split is still open)
- playbooks/private-it-rfp-vendor-selection.md
- standards/vendor-proposal-evaluation.md
- standards/vendor-key-person-interview.md
- knowledge/patterns/scoring-vs-calibration.md
- knowledge/patterns/reproposal-as-uncertainty-reduction.md
- knowledge/patterns/estimate-target-commitment.md (if estimate integrity)
- frameworks/program-phases-investigation-to-requirements.md (if requirement baseline is still open)
- standards/requirements-document-outline.md (if requirement structure)

Focus:
- Buyer decisions before RFP issue
- Confirmed vs variable vs intentionally open requirements
- RFP questions that have an evaluation use
- Staged uncertainty reduction, not a one-shot beauty contest
- Re-proposal as commitment, not slide polish
- Do not mix with statutory public procurement

Outputs:
- RFP structure / readiness gate
- Evaluation pack
- Shortlist, re-proposal questions, interview plan
- Preferred-vendor recommendation without relying on total score alone

---

# Strategy Engagement / Problem Structuring

Load:
- frameworks/consulting-strategy-process.md
- standards/strategy-engagement-guide.md
- core/reasoning.md
- frameworks/thinking-patterns/pattern-01-why-what-how.md
- frameworks/thinking-patterns/pattern-02-as-is-gap-to-be.md
- frameworks/strategic-capability-network.md (if mapping to capabilities)
- standards/scn-creation-guide.md (if SCN workshop follows strategy)
- playbooks/strategy-scn.md (if coaching end-to-end strategy → SCN → Gate 1 projectization)
- playbooks/wbs-design.md (if Gate 2 WBS detailing is being pulled into the strategy phase)
- standards/writing.md
- core/author-voice.md
- knowledge/patterns/issue-structuring-reserves-three-judgments.md (if scoping, first-pass trees, or a How-first client question)
- .cursor/skills/issue-structuring/SKILL.md (if the task is to produce the issue-structuring memo)
- Relevant project context (non-confidential)

Focus:
- 4Cs & 1Q problem definition (iterative, stakeholder-aligned)
- Reserve Key Question, Criteria, and verification order; name the adopted reading; put How on a hypothesis branch
- MECE logic trees (deductive, hypothesis, issue map)
- Analysis plan → storyboard → work plan chain
- Strategy situation assessment (3-Cs, internal/external)
- Scenario envisioning under uncertainty
- Decision criteria and option evaluation (Diamond-E, suitability/feasibility/acceptability)
- So-whats linking analysis to key question
- Handoff readiness: Gate 1 vs Gate 2 (do not force WBS/vendor packing into strategy phase)

Outputs:
- Problem definition statement (4Cs & 1Q)
- Logic tree and issue list
- Analysis plan with end products
- Strategic options and evaluation matrix
- Scenario set and implications (when applicable)
- Recommendation with criteria traceability
- Gate 1 package (Charter bone / verified KPIs / project cut) when `strategy-scn` applies

---

# IT Strategy / Architecture / Sourcing

Load:
- frameworks/it-strategy-foundations.md
- standards/it-strategy-engagement-guide.md
- frameworks/consulting-strategy-process.md (if business strategy/scenario context needed)
- standards/strategy-engagement-guide.md (if general problem structuring applies)
- frameworks/strategic-capability-network.md (if mapping IT initiatives to capabilities)
- playbooks/strategy-scn.md (if sequencing Insight→Architecture→Investment into SCN / projectization)
- frameworks/transformation-pmo.md (if multi-project program governance applies)
- standards/pmo-operating-guide.md (if PMO design applies)
- frameworks/transformation-roadmap.md (if phased delivery narrative needed)
- core/reasoning.md
- standards/writing.md
- core/author-voice.md
- Relevant project context (non-confidential)

Focus:
- Insight → Architecture → Investment lifecycle
- IT strategy formulation: scenarios, IT options, BSA, IT strategy grid
- IATO architecture: information, applications, technology, organisation
- Gap assessment and conceptual vs implementation architecture
- Value analysis: business case, FCF/NPV, sensitivity/scenarios
- Sourcing: insource, outsource, multi-source; strategic sourcing grid
- Implementation planning: program vs project, BSC, PM tiering

Outputs:
- IT strategy options and BSA
- Target architecture (IATO) and gap summary
- Sourcing strategy recommendation
- Program roadmap and master business case outline
- Value realization metrics (balanced scorecard)

---

# Investigation Program / Requirements Definition

Load:
- frameworks/program-phases-investigation-to-requirements.md
- frameworks/consulting-strategy-process.md (if early problem scoping applies)
- standards/strategy-engagement-guide.md (if 4Cs/logic tree/analysis plan needed)
- frameworks/strategic-capability-network.md (if mapping programs to value/capability)
- standards/scn-creation-guide.md (if building or reviewing SCN)
- frameworks/transformation-pmo.md (if multi-project program governance applies)
- standards/pmo-operating-guide.md (if PMO/portfolio design applies)
- standards/deliverable-archetypes.md
- standards/requirements-document-outline.md
- standards/requirements-artifact-review.md
- standards/document-management-standard.md
- knowledge/patterns/logical-vs-physical-document-unity.md (if AI reference corpus vs document-administration program)
- standards/development-standards-framework.md
- core/author-voice.md
- knowledge/lessons/author-voice-archetypes-legacy.md (Archetypes 4–7)
- knowledge/index/legacy-source-index.md (if tracing source lineage)
- frameworks/thinking-patterns/pattern-02-as-is-gap-to-be.md
- frameworks/thinking-patterns/pattern-01-why-what-how.md
- standards/writing.md

Focus:
- Phase gate compliance (100→500)
- As-Is before Gap; approach before requirements
- Option comparison and evaluation sheets
- Requirements document structure
- Report storyline as compression of prior phases
- SCN for initiative integration and gap visibility (when multi-program or strategy alignment)

Outputs:
- Phase deliverable checklist
- Gap / issue extraction
- Option evaluation matrix
- Requirements outline
- Investigation report storyline
- SCN map or Findings on SCN (when applicable)

---

# Development Standards / Build Phase

Load:
- frameworks/sap-implementation-phase-model.md (if ERP/SAP program phase map or test gates apply)
- standards/development-standards-framework.md
- standards/document-management-standard.md
- standards/document-id-registry.md (if assigning AIOS-REC / AIOS-COV / AIOS-BLD IDs)
- standards/development-management-guide.md
- standards/deliverable-archetypes.md (Archetype G for build deliverables)
- standards/operations-design-guide.md (if ops design / monitoring / backup)
- standards/operations-handover-guide.md (if go-live handover)
- standards/environment-management-guide.md (if PT/RT or dev env rules)
- standards/release-management-guide.md (if library / PT→RT→prod release)
- standards/requirements-document-outline.md (if upstream 要定 exists)
- standards/pmo-operating-guide.md (if program governance overlap)
- knowledge/patterns/fis-system-audit-as-assurance.md (if industry system-audit guidance / tech-ops-facility criteria / buyer assurance mapping)
- knowledge/patterns/project-management-policy-layer.md (if reviewing vendor project-management policy chapter / proposal §PM)
- knowledge/index/legacy-source-index.md (Program Line H / X / Y)
- core/author-voice.md
- standards/writing.md

Focus:
- Guideline vs regulation split and applicability by domain
- Tech / ops / facility criteria layering when the engagement uses that split
- Five management domains (schedule, spec, quality, config, communication)
- Document types (要定/方概/詳設…) and control workflow
- Tailoring and exception documentation
- Operations design, handover, environment, and release (PT→RT→prod)
- Audit guidance as assurance mapping — not checklist paste
- Project management policy TOC: progress measure, issue/risk/ToDo, change vs baseline, project vs program layer

Outputs:
- Development standards applicability matrix
- Document control rules for the program
- Review checklist for vendor deliverables
- Gap list vs RFP development-standard requirements
- Optional: audit-theme → tech/ops/facility/dev-standard evidence map
- Optional: gap list vs project-management policy chapter TOC

---

# Steering Committee Review

Load:
- standards/consulting-review.md
- standards/deliverable-archetypes.md (Archetype C)
- standards/writing.md
- core/author-voice.md
- knowledge/lessons/author-voice-archetypes-legacy.md (Archetype 3)
- frameworks/transformation-roadmap.md
- frameworks/transformation-pmo.md (if program/portfolio governance is in scope)
- frameworks/operating-model.md

Focus:
- Executive storyline
- Decision readiness
- Missing risks
- Actionability
- Priority of issues before asking for decisions

---

# Customer Status Report (Weekly / Monthly)

Load:
- standards/deliverable-archetypes.md (Archetype J)
- core/author-voice.md (§6 checklist: oral supplement, careful 「解決」, no unfounded ops prescriptions)
- knowledge/patterns/project-management-policy-layer.md (customer-shared open items / completion criteria)
- knowledge/patterns/support-effort-classification.md (if support effort buckets are muddy)
- knowledge/patterns/unowned-work-in-effort-analysis.md (if current-work / hearing structure is person-tied and may leak unowned tasks)
- knowledge/patterns/change-agent-vs-communication-plan.md (if monthly appendix is change artefacts; agents ≠ communication plan)
- knowledge/patterns/buyer-side-gap-vs-vendor-pmo.md (if monthly must surface go-live-path gaps the vendor PMO will not own)
- playbooks/program-governance-cadence.md (which meeting layer; do not collapse into SteerComm)
- playbooks/cross-project-program-management.md (if boundary / dependency content is needed)
- frameworks/top-down-thinking.md (frames as tools; derive axes from real work)
- standards/writing.md

Focus:
- Weekly vs monthly job split (exceptions/lookahead vs problem-portfolio narrative)
- MECE / evaluation frames stay internal; Appendix only if asked; samples stay samples
- Uncertainty visible; completion criteria before saying closed/resolved
- Top-down slides + oral concrete detail; expression hygiene with key contacts
- Short verbal head-up of parallel workstreams even when not on this agenda
- Rare-cycle clients: mix go-live-path risks into monthly so muscle memory can form

Outputs:
- Weekly status pack or one-pager + asks
- Monthly problem-portfolio narrative (not a progress dump)
- Optional Appendix: registers, evaluation axes, effort buckets

Do not confuse with:
- Archetype C (SteerComm decision request)
- Vendor progress supervision (`development-management-guide.md`)

---

# Operating Model Design

Load:
- frameworks/operating-model.md
- frameworks/capability-model.md
- frameworks/strategic-capability-network.md
- frameworks/it-strategy-foundations.md (if IT architecture or sourcing is in scope)
- standards/it-strategy-engagement-guide.md (if IATO or BSA work applies)
- frameworks/transformation-pmo.md
- standards/pmo-operating-guide.md (if PMO design or assessment is in scope)
- standards/scn-creation-guide.md (if SCN workshop or map is in scope)
- frameworks/transformation-roadmap.md
- knowledge/patterns/borrowed-operating-model-must-fit.md (if copying another firm's process)
- Relevant domains
- Relevant technology

Outputs:
- Target operating model
- Capability implications
- Governance
- Roadmap
- SCN linking value, capabilities, and KOPT enablers (optional)
- PMO / program governance model (optional)

---

# Transformation PMO / Program Governance

Load:
- frameworks/transformation-pmo.md
- playbooks/pmo-function-standup.md (if the office exists on paper but not in operation)
- playbooks/program-governance-cadence.md (if SteerComm / program board / standup / inspection are collapsing into one status meeting)
- playbooks/cross-project-program-management.md (if PgMO is buried in vendor WBS detail; PJ間 dependency / consistency / hand-off control is missing)
- playbooks/cross-project-program-management.md §8.8 + standards/consulting-review.md §AI-Drafted Content Check (if reviewing response plans added to a cross-project issue list, especially AI-drafted ones)
- frameworks/si-project-literacy.md (if the PgMO reader lacks SI delivery experience and cannot turn a status Fact into blast radius + questions before using ②)
- playbooks/wbs-design.md (if individual PJ WBS detailing is being treated as PgMO work)
- playbooks/strategy-scn.md (if upstream strategy → SCN → Gate 1 is weak before PgMO start)
- playbooks/operations-transition-playbook.md (if realization is ending and ops take-on / adoption is the next job)
- playbooks/stakeholder-activation-playbook.md (if a named person must actually act, not just be informed)
- knowledge/patterns/who-vs-lever-family.md (if Segment is right but the push/pull or logic/emotion landing is wrong)
- matching `*-selfstudy.md` instead of the coach edition if the reader is working alone (same type, second person; no `playbooks/` paths in the body)
- knowledge/patterns/related-project-external-coordination-radar.md (if adjacent projects / external parties sit outside the Dependency Register)
- knowledge/patterns/topology-map-vs-issue-log.md (if a relationship diagram is being asked to carry issues, or a hearing is requested before questions are locked)
- knowledge/patterns/interim-as-confirmation-set.md (if an interim pack walks every extracted row, or proposes a new master schedule before mapping issues onto the current one)
- knowledge/patterns/scn-as-landscape-not-completeness.md (if an SCN of running projects is being scored as MECE completeness)
- knowledge/patterns/pgmo-presence-via-client-stance.md (if process pack runs but client trust / proposal value still sits with a long-trusted specialist PM)
- knowledge/patterns/buyer-side-gap-vs-vendor-pmo.md (if vendor PMO coverage is being treated as buyer-side gap management)
- knowledge/patterns/stay-then-repropose-on-handover.md (if sponsor / PMO owner is changing and the next phase is being locked from the outgoing seat)
- knowledge/patterns/final-cut-hands-over-decision-themes.md (if a final report walks issue rows, or treats a schedule update / workshop option as locked)
- knowledge/patterns/transformation-practice-case-pack.md (if packaging internal transformation practice cases / MM learning packs—not client status)
- standards/deliverable-archetypes.md Archetype J (if customer-facing weekly/monthly status is the deliverable—not SteerComm)
- knowledge/patterns/project-management-policy-layer.md (if vendor/project “management policy” TOC, progress measure, issue/risk/ToDo, or change-vs-baseline boundaries are weak)
- knowledge/patterns/hybrid-talent-in-transformation.md (if the program has no people who can redesign work)
- knowledge/patterns/multi-year-transformation-sequence.md (if strategy, HR, systems, and purchasing are split across years)
- frameworks/change-management.md (if people-side design, not only PMO ownership)
- standards/pmo-operating-guide.md
- knowledge/lessons/pmo-professional-principles.md
- frameworks/strategic-capability-network.md (strategy-to-initiative logic)
- frameworks/transformation-roadmap.md
- frameworks/program-phases-investigation-to-requirements.md
- frameworks/thinking-patterns/pattern-02-as-is-gap-to-be.md
- core/author-voice.md
- standards/writing.md
- Relevant project context (non-confidential)

Focus:
- pmo vs PMO scope and mission
- Program vs project vs portfolio
- Management gap (executive / line / project)
- Program integration: synergy, scenario, benefit transition
- PMO function map (portfolio, change, HCM, knowledge, integration)
- PPM process and portfolio stop/start discipline
- Cadence stack: who meets for what; escalation between layers; inspection vs status
- Cross-project artifacts: 5 domains (scope boundary, dependency, interface, consistency, schedule); Control Cycle; template classes; pre-start checklist; dirty PJ-boundary Health Assessment
- Topology map vs issue log: the diagram is connections; issues live in the 5-view table; questions before hearing
- Gate 1 (strategy-scn) vs Gate 2 (cross-project pre-start) vs Gate 3–5 (operations transition)
- Related-project / external-coordination radar before items enter Dependency or master risk registers
- Issue-list response plans: body confirmed before plans; bundle rows into decisions; branch on open questions; no per-issue WG sprawl; diff review on each revision
- PgMO presence: client-side PM/PO stance; ally with trusted incumbent before client; intersection-point risk → monthly→weekly reverse tracking
- Buyer-side gap: vendor PMO is not ハザマ management; continuation is not next-phase value; surface go-live-path risks in monthly
- Handover stay: finish the current cut, brief the incoming owner, then re-propose; budget remaining is not allocated work
- Final cut: hand over decision themes, not the extraction; schedule update is a proposal; next-mode options stay options
- Phase 1 controlled document set (policy, roadmap, meeting pack) vs live minutes
- Project-layer PM policy vs program control (measurement, registers, fact-check before escalate)
- Change management: stakeholder progression (Awareness → Ownership); readiness and strategy in `change-management.md`
- Internal practice case packs: Role × engagement-type navigation and theme-card schema (not client deliverables)

Outputs:
- PMO assessment or target operating model for program office
- Portfolio criteria and governance cadence
- Program roadmap and scenario
- RACI / steering structure
- Gap summary for executive decisions
- Standup sequence (rules → pilot → people) when the office is being created
- Cadence design and Phase 1 document classes when the office is already named

---

# DX Grand Design

Load:
- frameworks/dx-grand-design.md
- frameworks/transformation-roadmap.md
- frameworks/change-management.md
- knowledge/patterns/hybrid-talent-in-transformation.md (if reform will not stick)
- knowledge/patterns/formulation-comms-vs-adoption-comms.md (if roadmap workshops are collapsed into adoption comms)
- knowledge/patterns/stay-then-repropose-on-handover.md (if the DX owner is changing and workshop options are being locked outgoing)
- knowledge/patterns/final-cut-hands-over-decision-themes.md (if a closing pack walks issue rows or picks the workshop mode)
- domains/public-defense.md (if the sponsor is a public / research body — buyer constraints only)

Focus:
- Next-year execution needs a promotion system this year
- Compound causes: understanding/silos, unvalued contribution, HR practice
- Do not treat a slogan pack as a grand design

Outputs:
- Structured issues
- Promotion operating sketch
- Boundary of what next year will actually change

---

# New Venture Assessment

Load:
- frameworks/new-venture-three-track-assessment.md
- frameworks/consulting-strategy-process.md (if problem / options are still mushy)
- standards/strategy-engagement-guide.md (if scoping)

Focus:
- Market scenario, technology constraint, and firm-fit in parallel
- Do not let a thick tech pack substitute for commercialization
- Do not copy another firm's development coalition

Outputs:
- Three-track findings with unresolved contradictions kept visible
- Conditional go / no-go language, not a single TAM slide

---

# B2B Sales Workflow Reform

Load:
- knowledge/patterns/sales-capacity-via-center-functions.md
- frameworks/operating-model.md
- frameworks/change-management.md
- playbooks/offering-review.md (if the pitch confuses To-Be, mechanism, PMO, and change)

Focus:
- Center functions free seller time; CRM/AI sit on a workflow
- Future-state β before program/KPI
- Lost-bid method may be reusable; lost-bid gossip is not knowledge

Outputs:
- Center-function sketch
- Envision → β → program outline

---

# Change Management

Load:
- frameworks/change-management.md
- knowledge/patterns/all-at-once-vs-stepwise-change.md
- knowledge/patterns/ai-coe-vs-pgmo-vs-change.md (if the change is AI adoption, not a system cutover)
- playbooks/stakeholder-activation-playbook.md (if the job is moving a specific person, not designing the org-wide change process)
- knowledge/patterns/who-vs-lever-family.md (if the person is right but the lever is push/fear or logic-only)
- knowledge/patterns/change-agent-vs-communication-plan.md (if Champion hunt is being treated as the communication plan)
- knowledge/patterns/change-catalogue-is-not-the-plan.md (if a method catalogue or tool list is being run as the change plan)
- knowledge/patterns/formulation-comms-vs-adoption-comms.md (if roadmap-formulation sessions are collapsed into an adoption communication plan, or a field team is planned before kick conditions)
- knowledge/patterns/activation-first-for-site-led-work.md (if a named-person roster or model site is being filled before HQ-vs-site-led sort, verification theme, or selection criteria)
- knowledge/patterns/interim-as-confirmation-set.md (if involvement vs calendar is being resolved by silently thinning the field, or an interim deck dumps the working extraction)
- knowledge/patterns/stay-then-repropose-on-handover.md (if workshop options or October accompaniment are being locked by the outgoing owner)
- knowledge/patterns/final-cut-hands-over-decision-themes.md (if a final CM pack treats workshop mode or site name as decided)
- playbooks/operations-transition-playbook.md (if the change is ops take-on / adoption after realization)
- standards/pmo-operating-guide.md (§Change Management Operating Standard)
- frameworks/transformation-pmo.md (if program-owned change)
- knowledge/patterns/platform-build-vs-enablement.md (if platform / data adoption)
- knowledge/patterns/authority-levels.md (if decision rights must transfer)
- core/author-voice.md
- standards/writing.md

Focus:
- Readiness before communication calendar
- All-at-once vs stepwise configuration
- Why / unit / me; time-phased messages; resistance as design input
- Change agents / Champions are optional if existing flag-wavers suffice; communication plan raises commitment when it appears
- Formulation comms (lock requirements / use cases / kick conditions) vs adoption comms (move people to a target state)
- Option cards are not a decision until each session’s decision list and timeline exist; the multi-year goal can stay invariant
- Interim confirms a filtered set; do not trade involvement for the calendar in silence
- Model-site work is selection criteria that survive initiative choice, not the site name
- Transfer of ownership, not only training

Outputs:
- Readiness findings and barrier actions
- Change strategy choice and sequence
- Stakeholder action log and message map
- Person-level activation (Segment–Diagnose–Select–Tailor–Observe) when a named actor must move
- Soft-landing / hypercare communication outline

---

# SCN / Findings Analysis

Load:
- frameworks/strategic-capability-network.md
- standards/scn-creation-guide.md
- playbooks/strategy-scn.md (if end-to-end coaching: Findings → SCN → KPI → Gate 1)
- playbooks/wbs-design.md (if Gate 2 WBS is being written inside the SCN / Gate 1 pack)
- frameworks/thinking-patterns/pattern-02-as-is-gap-to-be.md
- frameworks/thinking-patterns/pattern-06-strategy-org-process-system.md
- frameworks/capability-model.md
- core/author-voice.md
- standards/writing.md
- knowledge/patterns/scn-as-landscape-not-completeness.md (if the SCN is overlaying already-running projects rather than projectizing)
- Relevant project context (non-confidential)

Focus:
- Value → Capability → Enabler (KOPT) causal logic
- As-Is vs To-Be on the same network
- 3–5 structural Findings as gaps on the SCN (not a flat issue list)
- KPI placement: outcome on Value, monitor on Capability; Baseline / Formula / Data Source before handoff
- Program / project mapping and cross-program integration
- Workshop quality: notation consistency, breadth/depth, actionable enablers
- Projectization Health Assessment (cut boundaries) and Gate 1 completion before Cross-Project
- Landscape overlay: do not score MECE completeness or spawn new projects

Outputs:
- SCN map (draft or reviewed)
- Findings register tied to SCN nodes
- Gap summary for steering / executive discussion
- Initiative prioritization and resource allocation view
- Program Charter骨子 and Gate 1 checklist (when projectizing)

---

# Consultant Enablement / Skill Map

Load:
- frameworks/skill-playbook-directory.md (if the reader is looking for what to read — learner first file)
- frameworks/consultant-capability-skill-model.md
- frameworks/consultant-role-responsibility-model.md (if Role / Responsibility / Required Level)
- frameworks/pilot-assessment-strategy-consultant.md (if assessing a real person)
- frameworks/consultant-learning-map-example.md (if generating a person-level Learning Map)
- frameworks/financial-analysis-for-consultants.md (if developing Company／Financial Analysis)
- frameworks/si-project-literacy.md (if developing Capability II Skills that use ② and the learner lacks SI delivery experience — teaching material for the candidate Skill SI Project Literacy)
- frameworks/client-advisor.md (if developing the candidate Skill Client Advisor — role, agenda, three questions, value for time, proposal gate; not counted in the 24 until formalized)
- playbooks/executive-visit-prep.md (if the practice is a senior visit, not a classroom reading of the framework)
- standards/slide-design.md (if developing Communication — candidate Evidence until the trial deck)
- frameworks/capability-model.md (client-organization layers only — do not merge into the consultant map)
- matching playbook / selfstudy pair for the Skill being developed (e.g. wbs-design.md / wbs-design-selfstudy.md)

Focus:
- Four Capabilities, 24 Skills (+ candidates marked 〔候補〕, §1.6 — not counted until formalized); one L0–L4 scale; Evidence is Skill-specific
- Role sets Required Level; Skill definitions always go to L4
- Knowledge is Prerequisite (Pass / Not Yet), not a second Level axis
- AI is a cross-cutting axis, not a Skill
- Client capability ≠ consultant skill
- For Strategy Consultant, Capability II is L0 (out of scope); other Roles will invert this
- Capability Model is Manager / 育成担当 Source of Truth; do not hand it as the junior's first read
- Junior first read is the Directory; Assessment is Assessor-owned (1on1 diagnostic). Do not ask the junior to fill the sheet alone
- Capability IV entry material exists only for Company／Financial Analysis; remaining five Skills have Evidence without a learning pack
- SI Project Literacy is a candidate Capability II Skill (Option B, v0.7): knowledge = Pass／Not Yet, judgment = L0–L4; linked to ② Skills via soft Prerequisite for SI未経験者 only. Chapter 5 Pilot = its L1→L2 check
- Client Advisor is a candidate Capability III Skill (v0.7.2): pre-meeting card is role, the client's 3–5 priorities, three questions, at most two value-for-time pillars, and the proposal gate. Formalization is two real executive debriefs. Memorizing a question bank is not the check. Not counted in the 24
- Next step = Capability Model × Current Level × Assignment (soft Prerequisite)

Outputs:
- Current Level + Assessment Status (Confirmed / Provisional), recorded by Assessor
- Role Required Level Gap
- Learning Map for the next 1–2 Skills
- Next OJT

---

# AI Adoption / DX Roadmap

Load:
- frameworks/ai-adoption-roadmap.md
- frameworks/ai-role-maturity.md
- frameworks/ai-governability.md
- frameworks/ai-management-office.md (if CoE / Initiative C)
- frameworks/transformation-roadmap.md (if lifecycle overlay)
- frameworks/transformation-pmo.md (if portfolio / PgMO)
- knowledge/patterns/expertise-amplification.md
- knowledge/patterns/human-reserved-two-rationales.md (if automating junior training-ground work, or conflating approval gates with learning design; draft until No.23–24)
- knowledge/patterns/experience-preserving-ai-workflow.md (if AI is compressing the work juniors used to learn from; draft until No.25)
- knowledge/patterns/organizational-memory.md
- knowledge/patterns/exception-as-memory-entry.md
- knowledge/patterns/connected-organizational-memory.md
- knowledge/patterns/memory-at-decision.md
- knowledge/patterns/standard-as-learned-memory.md
- knowledge/patterns/logical-vs-physical-document-unity.md (if document unification is treated as the AI enabler)
- knowledge/patterns/authority-levels.md
- knowledge/patterns/operational-reality.md
- knowledge/lessons/dual-roadmap-messaging.md (if executive audience)
- playbooks/ai-utilization-roadmap.md (if building or reviewing the roadmap pack)
- playbooks/ai-work-before-after.md (if field Before / After)
- knowledge/patterns/ai-coe-vs-pgmo-vs-change.md (if CoE / PgMO / Change are being mixed)
- standards/consulting-review.md (if deliverable review)

Focus:
- Dual-layer roadmap (technology × people)
- Year 1–5 narrative and three-initiative sequence
- Role × phase maturity and HR triggers
- Authority design by phase
- Executive vs internal messaging
- CoE vs AI PgMO vs Change as three offices (`knowledge/patterns/ai-coe-vs-pgmo-vs-change.md`)

Outputs:
- Adoption roadmap narrative
- Initiative prioritization and sync rules
- Role maturity and enablement plan (draft)
- Workshop or proposal sections on DX / AI change

---

# AI CoE / AI PgMO / AI Change

Load:
- knowledge/patterns/ai-coe-vs-pgmo-vs-change.md
- frameworks/ai-management-office.md
- frameworks/transformation-pmo.md
- frameworks/change-management.md
- playbooks/offering-review.md (if the three are sold as one blur)
- playbooks/pmo-function-standup.md (if the program office is paper-only)

Focus:
- Three functions; weight shifts by phase
- Central CoE then hybrid return to the line
- Program value vs project QCD; strategy before a PoC portfolio
- AI change ≠ ERP change

Outputs:
- Interface sketch among CoE, PgMO, Change
- What not to fold into one “AI PMO”

---

# Application Outsourcing / AMS Proposal

Load:
- frameworks/application-outsourcing-solution-planning.md
- frameworks/ams-services-pyramid.md
- frameworks/service-transition-approach.md
- standards/ams-solution-plan-checklist.md
- standards/deliverable-archetypes.md (Archetype I)
- frameworks/it-strategy-foundations.md (§Sourcing — if strategic fit check)
- frameworks/sap-implementation-phase-model.md (if SAP AM / post-go-live scope)
- frameworks/transformation-pmo.md (if large transition program)
- playbooks/operations-transition-playbook.md (if coaching a Transition Manager through introduction / take-on / adoption)
- knowledge/patterns/cutover-risk-families-then-four-controls.md (if the work is moving applications / data, not taking on run)
- standards/operations-handover-guide.md (if handover from implementation partner)
- standards/vendor-proposal-evaluation.md (if client-side evaluation mirror)
- frameworks/infrastructure-outsourcing-solution-planning.md (if bundled AO+IO or infra towers)
- core/author-voice.md
- standards/consulting-review.md (if deliverable review)

Focus:
- Solution Planning phases (baseline → To-Be → size → transition → proposal)
- Services pyramid scope split (AM / dev / infra)
- Estimating approach and assumption traceability
- Location and staffing pyramid decisions
- Transition waves, KT, and responsibility transfer
- Proposal outline vs internal Solution Plan consistency

Outputs:
- Solution Plan sections (checklist-driven)
- AMS / outsourcing proposal deck (Archetype I)
- Transition approach summary
- Assumption and risk register

---

# Infrastructure Outsourcing / ITO Proposal

Load:
- frameworks/infrastructure-outsourcing-solution-planning.md
- knowledge/patterns/transition-vs-transformation-vs-realization.md
- playbooks/operations-transition-playbook.md (if coaching take-on / KT / responsibility date)
- frameworks/service-transition-approach.md
- frameworks/application-outsourcing-solution-planning.md (if bundled AO+IO)
- frameworks/change-management.md (if staff transfer or operating-model change)
- frameworks/transformation-pmo.md (if large transformation program)
- standards/operations-handover-guide.md (if run handover)
- standards/vendor-proposal-evaluation.md (if client-side evaluation mirror)
- core/author-voice.md
- standards/consulting-review.md (if deliverable review)

Focus:
- Buyable × deliverable × financial
- Take-on: D-B-R vs integrate transition+transformation vs as-is run
- Run vs discretionary; CFS assumed when “you run IT”
- SLA: excused performance, low volume, fee-at-risk cap
- Contract ↔ approved solution two-way; inflation and FX in multi-year cost
- Prime/sub vs operational management of third parties

Outputs:
- IO Solution Plan (towers, OM ownership, assumptions)
- Take-on and transformation sequence
- SLA / commercial outline
- Risk and diligence plan

---

# Systems Integration / SI Proposal

Load:
- frameworks/systems-integration-solution-planning.md
- knowledge/patterns/estimate-target-commitment.md
- frameworks/delivery-leadership.md (if handoff or post-signature)
- knowledge/patterns/transition-vs-transformation-vs-realization.md (if go-live support / warranty)
- knowledge/patterns/cutover-risk-families-then-four-controls.md (if the program is moving applications / data, not standing up run)
- frameworks/application-outsourcing-solution-planning.md (if AM after build)
- frameworks/infrastructure-outsourcing-solution-planning.md (if infra towers bundled)
- core/author-voice.md
- standards/consulting-review.md (if deliverable review)

Focus:
- Estimate ≠ target ≠ commitment; work is the work
- Solution Plan completeness questions
- Blueprint before firm estimate; V-model by release
- Negotiation vs solution contingency; contract relief not eaten by contingency
- Tick and tie: estimate, commercial, SOW, Solution Plan
- Deliverable = thing not action
- Application / data cutover ≠ ops take-on; five risk families; choose four controls; no second Migration PMO

Outputs:
- SI Solution Plan
- Estimate basis and contingency split
- Delivery strategy (releases, locations)
- Handoff pack for Delivery Lead

---

# Delivery Leadership

Load:
- frameworks/delivery-leadership.md
- frameworks/systems-integration-solution-planning.md (if sold SI solution)
- frameworks/transformation-pmo.md
- frameworks/change-management.md
- knowledge/patterns/transition-vs-transformation-vs-realization.md
- knowledge/patterns/cutover-risk-families-then-four-controls.md (if application / data cutover risk or a second Migration PMO is being stood up)
- frameworks/service-transition-approach.md (if outsourcing take-on)
- core/author-voice.md
- standards/pmo-operating-guide.md (if program office)

Focus:
- Project vs program; value scorecard vs SLA
- Contract vs customer expectation
- ODE vs EAC; no surprises in transition
- Introduction vs transition vs warranty
- Release at a rate the organization can absorb
- Cutover risk is families then controls; do not stand up a second PMO to track the move

Outputs:
- Mobilization and expectation plan
- Change-control setup
- EAC / original-deal comparison narrative
- Service introduction or transition outline

---

# Energy / Utilities

Load:
- domains/energy-utilities.md
- knowledge/patterns/operational-reality.md
- knowledge/patterns/experience-before-scope.md (if customer-facing / portal / CRM)
- knowledge/patterns/platform-build-vs-enablement.md (if data platform / CDP / enablement)
- standards/requirements-artifact-review.md (if requirements review)
- frameworks/operating-model.md
- frameworks/ai-adoption-roadmap.md (if DX / AI in operations or retail)
- knowledge/patterns/authority-levels.md (if plant autonomy or group decision rights)
- knowledge/patterns/choose-access-by-volatility.md (if manuals vs live equipment state vs agentic troubleshooting)
- knowledge/patterns/field-practitioner-eval-before-uat.md (if plant / field practitioners evaluate an AI prototype before UAT)

Focus:
- Do not mix generation-AM logic with retail-customer logic
- Experience → process → data → scope (not feature lists first)
- Continuity investment vs transformation investment
- Build vs enablement for data platforms
- Manuals ≠ live equipment state; RAG is not current operations

Outputs:
- Domain-informed problem framing
- Layered customer-system map (CIS / CRM / CDP / CC)
- Scope cuts for transition
- Requirements review notes (business bench)

---

# Public Sector / Defense IT

Load:
- domains/public-defense.md
- knowledge/patterns/buyer-vs-seller-in-public-procurement.md
- knowledge/patterns/shared-operator-vs-ministry-vs-municipality.md (if shared local-government IT, not a ministry or a single municipality)
- knowledge/patterns/related-project-external-coordination-radar.md (if related-project radar / external stakeholder coordination templates)
- frameworks/public-it-procurement-support.md (if buyer-side procurement, scrutiny, or construction PMO)
- playbooks/public-multi-lot-construction-pmo.md (if concurrent lots, start-of-stage gates, ops-doc merge)
- frameworks/program-phases-investigation-to-requirements.md (if concept → requirements)
- standards/vendor-proposal-evaluation.md (if technical evaluation)
- standards/requirements-document-outline.md (if requirements document)
- frameworks/systems-integration-solution-planning.md (if seller SI bid)
- core/author-voice.md
- standards/consulting-review.md (if deliverable review)

Focus:
- Buyer fairness vs seller win — do not mix on the same program
- Shared operator ≠ ministry ≠ municipality; multi-lot acceptance is one story
- Adjacent projects / external parties: radar → confirm → promote (not a substitute for Dependency Register)
- 適合条件 before scoring; estimate scrutiny ≠ proposal scoring
- Officials keep authorization / risk decisions
- No inventories, yen, or network designs in generalized output

Outputs:
- Role-clear engagement framing
- Procurement or scrutiny workplan (buyer)
- Evaluation-item-mapped proposal outline (seller, no confidential facts)

---

# AI Governance / AI Governability

Load:
- frameworks/ai-governability.md
- frameworks/decision-ownership.md
- frameworks/human-oversight.md
- knowledge/patterns/ai-capability-vs-authority.md (if authority design)
- knowledge/patterns/authority-levels.md (if authority design)
- knowledge/patterns/human-reserved-two-rationales.md (if automating a task and the only question is capability — Authority vs Development; draft until No.23–24 published)
- knowledge/patterns/experience-preserving-ai-workflow.md (if the Development Rationale needs a workflow, not only an approval gate; draft until No.25)
- knowledge/patterns/decision-ownership.md
- knowledge/patterns/verifiable-ownership.md
- knowledge/patterns/risk-ownership.md
- knowledge/patterns/workflow-vs-agent-vs-human.md (if agent vs workflow vs HITL)
- knowledge/lessons/governance-messaging.md (if executive messaging)
- domains/enterprise-ai.md (if available)
- standards/consulting-review.md

Focus:
- Decision velocity
- Operational governance
- AI Management Office
- Human oversight
- KPI
- Maturity

---

# Agent / MCP / Subagent Design

Load:
- knowledge/patterns/workflow-vs-agent-vs-human.md
- knowledge/patterns/mcp-as-integration-not-authority.md (if live data or external tools)
- knowledge/patterns/choose-access-by-volatility.md (if choosing static vs RAG vs live vs agentic search)
- knowledge/patterns/match-capability-to-context-job.md (if persistent project context, structured output, or team reuse vs individual prompting is open)
- knowledge/patterns/subagent-when-isolation-justifies-cost.md (if splitting work across agents)
- knowledge/patterns/authority-levels.md
- knowledge/patterns/ai-capability-vs-authority.md
- knowledge/patterns/llm-judgment-vs-deterministic-enforcement.md (if API / app boundary or the model is asked to authorize)
- knowledge/patterns/tool-output-as-untrusted-data.md (if tool results, resources, or external content could contain instructions)
- knowledge/patterns/define-success-before-prompt-change.md (if prompts are being tuned)
- knowledge/patterns/explicit-before-elaborate-prompt.md (if the fix is a longer prompt rather than a clearer one)
- knowledge/patterns/skills-point-to-rules-not-source.md (if designing Skill / Rule / Knowledge harness, or stuffing procedure into the trigger)
- frameworks/human-oversight.md
- frameworks/decision-ownership.md
- adapters/claude/CLAUDE.md (if Claude / Claude Code / Connector)

Focus:
- Known path → Workflow; unknown path + clear goal → Agent; consequential → Human
- MCP standardizes connection; it does not replace security or authority
- Tool ≠ Resource ≠ Prompt; authentication ≠ authorization; warning text is not a control
- LLM recommends; application enforces. Secrets stay outside model context
- Tool Use is how the model uses tools; MCP is how tools are exposed; the application validates and authorizes
- Match access to volatility: stable → context; changing corpus → RAG; current state → live; iterative need → bounded Agentic Search
- Match the layer to the job: persist stable reuse; retrieve changing knowledge; tools for live action; structured output then validate; secrets and enforcement outside the model
- Tool output is untrusted data, not a trusted instruction
- Subagent only when specialization / isolation / permission split pays for orchestration
- Skills trigger; Rules prescribe; Knowledge is the master. Start with three boxes, not the full toolkit
- Bounded retry, stop, least privilege; do not let the agent decide its own high-impact approvals

---

# Technology Architecture

Load:
- `technology/azure-enterprise.md`
- `playbooks/private-api-connectivity-diagnosis.md` (if 502/500, APIM, private path, environment switch)
- `playbooks/interim-connectivity.md` (if target path blocked; gateway / outbound looks like auth)
- `playbooks/rag-structure-diagnosis.md` (if search hits but table/KPI answer is wrong)
- `knowledge/patterns/choose-access-by-volatility.md` (if RAG is asked to answer current state, or static vs retrieval vs live is open)
- `playbooks/azure-sandbox-cost-guard.md` (if PoC / sandbox / unexpected Azure cost)
- `knowledge/decisions/diagnose-from-gateway-not-client-error.md` (if diagnosing the chain)
- `knowledge/decisions/interim-connectivity-is-not-the-target.md` (if choosing an interim path)
- `knowledge/decisions/sandbox-cost-controls-before-resources.md` (if creating or stopping a sandbox)
- Project constraints (non-confidential)

Focus:
- Communication chain, not connector-only design
- Security, integration, operations, maintainability, cost
- Client HTTP status as symptom; gateway backend response as split
- High-fixed-cost SKUs as explicit decisions

Do not load FQDNs, yen, or resource names from local originals.

---

# LinkedIn / Note Writing

Load:
- standards/writing.md (including §De-AI Writing Pass)
- core/author-voice.md
- core/identity.md
- core/values.md
- Relevant framework
- Related patterns (e.g. `organizational-memory.md`, `exception-as-memory-entry.md`, `connected-organizational-memory.md`, `memory-at-decision.md`, `standard-as-learned-memory.md` for Memory Arc)
- Previous posts in the series

Focus:
- Author voice over AI-polished uniformity
- De-AI pass before publish (see `writing.md`)
- Series continuity (Governance Arc No.13–17; Memory Arc No.18+)

Outputs:
- English
- Japanese
- Suggested comments
- Future knowledge candidates

---

# Executive Visit Prep

Load:
- playbooks/executive-visit-prep.md
- frameworks/client-advisor.md
- knowledge/patterns/value-for-time-before-the-deck.md
- knowledge/patterns/proposal-after-preconditions.md
- knowledge/patterns/reframe-on-the-compass.md
- knowledge/patterns/walk-in-as-peer.md
- knowledge/patterns/agenda-is-not-the-project.md
- knowledge/patterns/three-questions-per-meeting.md

Focus:
- The deck is checked against the visit card. A structural miss returns a task, not a copy edit
- At most two value-for-time pillars
- One point of view, conversational length, not a slide
- The five conditions to buy and the eight conditions to submit a proposal are different lists
- Buying influences only when the sale is complex
- No client names, sample stories, or question scripts in tracked files

Outputs:
- Visit card
- Deck review with a return task per failed check
- Task list through the follow-up note

---

# Industry Gold Badge Review (EE&U)

Load:
- playbooks/industry-gold-badge-review.md
- domains/energy-utilities.md (only if the question is the industry content, not the badge score)

Focus:
- Two solid evidences per theme. The twelve criteria are lenses
- V2 is either a new opportunity or a significant increase in value or revenue
- Written review is the operating default. One clarification round substitutes for the interview the form assumed
- Approve only when all four themes are Strong or Sufficient
- One past approval is a reference, not the minimum bar
- Do not store applicant names, client names, or application text in tracked files
- The SME decides Approve or Decline

Outputs:
- Recommended judgment
- Four theme ratings, with criteria marked met, uncovered, or open
- Feedback and the system comment, when asked
- What this review could not verify

---

# Client Meeting / Advisor Conversation

Load:
- frameworks/client-advisor.md
- knowledge/patterns/walk-in-as-peer.md
- knowledge/patterns/agenda-is-not-the-project.md
- knowledge/patterns/three-questions-per-meeting.md
- playbooks/executive-visit-prep.md (if the meeting is a C-suite or senior visit, a deck review, or a task breakdown)
- knowledge/patterns/value-for-time-before-the-deck.md (if that visit is in scope)
- knowledge/patterns/proposal-after-preconditions.md (if a proposal is the next step)
- knowledge/patterns/reframe-on-the-compass.md (if the deck accepts the client's problem statement)
- playbooks/stakeholder-activation-playbook.md (only if the issue is why a person will not act on a change)
- frameworks/financial-analysis-for-consultants.md (if the gap is the client's financials)
- standards/strategy-engagement-guide.md (if the meeting is to scope an engagement, not to set the relationship agenda)

Focus:
- Role before content. Expertise stays. The vendor entrance does not
- Agenda is the client's three to five priorities, professional and personal, not project status
- Three questions, in more than one quadrant, written for this person
- Do not paste or invent a stand-in for the copyrighted question bank
- A step-back meeting states that purpose first. It is not a status review with a new title

Outputs:
- Pre-meeting card: role, agenda gap, three questions
- Post-meeting contrast against advisor vs expert behavior
- Relationship placement only in the conversation. No client names in tracked files

---

# Executive Email

Load:
- standards/writing.md
- core/communication.md (if available)

Focus:
- Clear purpose
- Brevity
- Action request
- If the email asks for a step-back conversation, load `# Client Meeting / Advisor Conversation` and state that purpose first
- Professional tone

---

# Knowledge Migration

Load:
- AI_OPERATING_MANUAL.md
- Relevant source asset
- Related frameworks
- Related standards

Before concluding a source or playbook is missing: `origin` must be `kzktnk/kazuaki-tanaka-ai-os-` (trailing hyphen). Then check the filename (`operations-transition-playbook.md`, not `operations-transition.md`).

Workflow:
1. Source
2. Extract
3. Normalize
4. Place
5. Cross-reference
6. Update `knowledge/index/master-index.md` and relevant domain index
7. Update `CONTEXT_ROUTING.md` if new assets should load for a task type
8. Validate

Outputs:
- Lesson
- Pattern
- Framework update
- Migration report

---

# Framework Creation

Load:
- Existing framework
- Related lessons
- Related patterns
- Related decisions

Goal:
Generalize reusable knowledge rather than documenting a single project.

---

# Repository Maintenance

Load:
- ARCHITECTURE.md
- AI_OPERATING_MANUAL.md
- knowledge/index/master-index.md

Tasks:
- Remove duplication
- Improve structure
- Update cross references
- Update master-index and domain indexes when assets change
- Preserve source-of-truth

---

# Context Escalation

If insufficient context exists:

1. Search existing repository.
2. Use closest reusable framework.
3. State assumptions.
4. Request only missing critical information.

Never invent project-specific facts.

---

# Completion Checklist

Before responding:

- Correct routing selected?
- Core loaded?
- Standards applied?
- Relevant frameworks used?
- Relevant domain loaded?
- Output actionable?
- New reusable knowledge identified?
- Migration suggested if appropriate?
