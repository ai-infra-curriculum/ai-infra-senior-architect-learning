# Senior AI Infrastructure Architect — Job Requirements (2026-12)

Research window: **2026-09-13 → 2026-12-12** (90 days). Sample: **42 postings** across **38 employers** (FAANG, hyperscaler, Fortune 500 FS, healthcare, enterprise consulting, federal, AI-native, industrial / physical-AI). Raw records: [`.aicg/job-requirements.json`](.aicg/job-requirements.json). Prior packet: [2026-11 (35 postings, zero additions)](.aicg/job-requirements.json).

## Executive summary

This is a **delta scan** on top of the 2026-11-12 packet. Thirty-two postings carry over from that sample (two 2026-08 postings — Huron and NVIDIA AI Infrastructure Global Architect — now fall outside the 90-day window). Ten new postings from 2026-11-13 → 2026-12-12 were added (NTT DATA SAP Business AI Platform, Experis VP AI Platform Engineer, The Transformation Group Head of AI Platform, Slalom AI Security Architect, PTC Enterprise AI Control Plane Engineer, Caterpillar Principal Architect AI Factory Physical AI, Metso Head of AI Platform & Governance, Postman Head of AI Platform Engineering, Oracle Robotics & Physical AI Architect, Boeing Senior AI Governance Architect, 6sense Principal AI Architect Agentic Platform, GE HealthCare Senior Director AI Transformation).

Four themes trended up:

- **AI governance / MRM / ARB** (0.71 → 0.76) — new "Senior AI Governance Architect" and "Head of AI Platform & Governance" titles (Boeing, Metso, Slalom, 6sense).
- **GenAI / Agentic reference architecture** (0.46 → 0.60) — MCP gateway, agent runtime, and "enterprise AI control plane" language now standard (PTC, Slalom, 6sense, Wells Fargo, Verizon).
- **Responsible AI / regulatory** (0.49 → 0.55) — EU AI Act 2026-12-02 enforcement milestone (new prohibitions live, GPAI content-marking, Article 50 transparency).
- **AI-specific security controls** (0.31 → 0.45) — prompt injection, tool poisoning, multi-tenant isolation now standard in senior postings (Slalom, 6sense, BMO, Aimpoint).
- **Future of AI / physical AI** (0.23 → 0.33) — Caterpillar and Oracle enterprise physical-AI architect roles.

None of these shifts warrants net-new senior-architect content. The two trending themes owned at this level (governance 0.76, responsible AI 0.55) are already comprehensively covered by MOD-403 + Project-406 and MOD-405 + Project-403. The two trending themes owned at lower levels (agentic reference architecture 0.60, AI security controls 0.45) remain an L45 Architect responsibility per the role hierarchy; the senior-architect strategic layer (portfolio positioning, standards-setting, governance) is already present in MOD-401 / MOD-403 / MOD-405. Physical AI (0.33) is primarily L35 (fabric) and L45 (reference architecture) work; the senior-architect framing is already in MOD-410.

**Recommendation: zero net-new modules, zero net-new projects, zero net-new exercises for this cycle.** See [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) — empty arrays. Two non-structural refreshes are flagged below for the next content-freshness pass.

## Requirement → curriculum mapping

Requirements are ordered by posting frequency in the 2026-12 sample. "Owner level" per the role hierarchy; higher-level roles link to the lowest level that owns primary coverage. Trend column compares to the 2026-11 baseline.

| # | Requirement | 11→12 Freq | Owner | Primary coverage | Status |
|---|---|---|---|---|---|
| 1 | Enterprise AI strategy, multi-year roadmaps, $50M+ investment cases | 0.80 → 0.79 | **senior-architect (L55)** | [MOD-401 Enterprise AI Strategy and Vision](lessons/mod-401-enterprise-ai-strategy/README.md) + [Project-401 AI Transformation Strategy](projects/project-401-ai-transformation-strategy/) | ✅ covered |
| 2 | AI governance, model risk management, ARB leadership, standards | 0.71 → **0.76 ↑** | **senior-architect (L55)** | [MOD-403 Enterprise Governance](lessons/mod-403-enterprise-governance/README.md) + [Project-406 Enterprise Governance Model](projects/project-406-enterprise-governance-model/) | ✅ covered |
| 3 | C-suite/board executive communication; influence CTOs, CIOs, CISOs, Directors | 0.65 → 0.62 | **senior-architect (L55)** | [MOD-402 Executive Leadership](lessons/mod-402-executive-leadership/README.md) | ✅ covered |
| 4 | Enterprise GenAI/Agentic reference architecture: AI gateways, MCP, model routing, agent runtime, control plane | 0.46 → **0.60 ↑** | architect (L45) | **Primary:** `ai-infra-architect-learning` (Level-45). **Senior-architect strategic framing:** [MOD-401](lessons/mod-401-enterprise-ai-strategy/) (portfolio positioning), [MOD-403](lessons/mod-403-enterprise-governance/) (standards/ARB), [MOD-405](lessons/mod-405-responsible-ai/) (guardrails), [MOD-407](lessons/mod-407-strategic-partnerships/) (gateway vendor matrix) | ✅ owned at lower level, strategic layer covered |
| 5 | Responsible AI, EU AI Act, NIST AI RMF, ISO 42001 regulatory programs | 0.49 → **0.55 ↑** | **senior-architect (L55)** | [MOD-405 Responsible AI](lessons/mod-405-responsible-ai/README.md) + [Project-403 Responsible AI Framework](projects/project-403-responsible-ai-framework/) | ✅ covered — refresh flagged for 2026-12-02 EU AI Act enforcement milestone |
| 6 | Global/multi-cloud architecture, data sovereignty, sovereign AI deployment | 0.43 → 0.45 | **senior-architect (L55)** | [MOD-406 Global Infrastructure](lessons/mod-406-global-infrastructure/README.md) + [Project-402 Global AI Platform Architecture](projects/project-402-global-ai-platform-architecture/) | ✅ covered |
| 7 | AI-specific security controls (guardrails, workload identity, policy-as-code, sandboxing, prompt injection, tool poisoning, multi-tenant isolation) | 0.31 → **0.45 ↑** | architect (L45) | **Primary:** `ai-infra-architect-learning`. **Senior-architect framing:** standards through [MOD-403](lessons/mod-403-enterprise-governance/) and [MOD-405](lessons/mod-405-responsible-ai/) | ✅ owned at lower level |
| 8 | LLMOps, LLM observability, prompt management, eval frameworks | 0.40 → 0.43 | ml-platform (L30) | **Primary:** `ai-infra-ml-platform-learning`. **Senior-architect framing:** standards-setting via MOD-403 | ✅ owned at lower level |
| 9 | Strategic partnerships and multi-vendor AI platform management (ChatGPT Enterprise, Claude Enterprise, hyperscaler AI surfaces, MCP gateway vendor matrix) | 0.37 → 0.36 | **senior-architect (L55)** | [MOD-407 Strategic Partnerships](lessons/mod-407-strategic-partnerships/README.md) | ✅ covered |
| 10 | AI FinOps, token economics, GPU TCO modeling | 0.34 → 0.33 | architect (L45) | **Primary:** `ai-infra-architect-learning`. **Senior-architect strategic layer** (build-vs-buy TCO at the portfolio level): already in [MOD-401](lessons/mod-401-enterprise-ai-strategy/) | ✅ owned at lower level |
| 11 | CAIO/Chief AI Architect operating models and decision rights | 0.29 → **0.33 ↑** | **senior-architect (L55)** | [MOD-402 Executive Leadership](lessons/mod-402-executive-leadership/README.md) + [MOD-403 Enterprise Governance](lessons/mod-403-enterprise-governance/README.md) | ✅ covered (now above 0.30 bar but no net-new content needed) |
| 12 | Future-of-AI strategy (post-GenAI, physical AI, world models, AGI readiness) | 0.23 → **0.33 ↑** | **senior-architect (L55)** | [MOD-410 Future of AI Infrastructure](lessons/mod-410-future-of-ai-infra/README.md) | ✅ covered — refresh flagged for physical-AI enterprise references |
| 13 | Innovation program leadership; emerging tech (quantum, agentic, physical AI) | 0.26 → 0.29 | **senior-architect (L55)** | [MOD-404 Innovation & R&D](lessons/mod-404-innovation-rd/README.md) + [Project-404 Innovation Program Design](projects/project-404-innovation-program-design/) | ✅ covered |
| 14 | GPU cluster design, NCCL/InfiniBand fabrics, distributed-training collectives | 0.20 → 0.21 | performance/principal-engineer (L35/L50) | **Primary:** `ai-infra-performance-learning` + `ai-infra-principal-engineer-learning`. Senior-architect view: vendor/portfolio strategy in [MOD-407](lessons/mod-407-strategic-partnerships/) | ✅ owned at lower level |
| 15 | Thought leadership, standards contribution, industry influence | 0.17 → 0.17 | **senior-architect (L55)** | [MOD-409 Thought Leadership](lessons/mod-409-thought-leadership/README.md) + [Project-405 Industry Thought Leadership](projects/project-405-industry-thought-leadership/) | ✅ covered |
| 16 | M&A technical due diligence and post-merger AI integration | 0.14 → 0.12 | **senior-architect (L55)** | [MOD-408 M&A Due Diligence](lessons/mod-408-ma-due-diligence/README.md) | ✅ covered |

## Posting evidence (abbreviated)

Full normalized records live in [`.aicg/job-requirements.json`](.aicg/job-requirements.json). Representative recent postings validating the dominant themes:

- **Enterprise AI strategy & roadmaps:** Zuora *VP of AI Platform*; Schonfeld *Head of AI Platform*; New York Life *CVP — Head of Enterprise AI Platform*; Priceline *Principal Enterprise Architect, AI Platform*; Medline *Head of Data & AI Platforms*; Bullish Group *Head of AI Platform & Enablement*; Postman *Head of AI Platform Engineering* (2026-10-12); The Transformation Group *Head of AI Platform* (2026-11-25); Veho *VP, AI & Platforms*.
- **Governance / ARB / model risk (↑):** BMO *Principal Architect AI Platform* (2026-11-10); Vuori *Principal AI Architect & Governance*; Sedgwick *Principal Architect — AI*; HealthEquity *AI Governance and Controls Architect*; Salesforce *Principal/Distinguished Applied AI Architect — FS Regulated*; Charles Schwab *Senior Manager, Model Risk Oversight — AI*; Citi *Senior AI Engineer — Wholesale Credit Risk (SVP)*; **Boeing** *Senior AI Governance Architect* (new 2026-12); **Metso** *Head of AI Platform & Governance* (2026-10-31).
- **Executive/board communication:** OpenAI *Manager, Applied AI Architects*; Aimpoint Digital *Lead AI Security Architect 2026*; Verizon *Principal Engineer — AI Platform Architect*; GE HealthCare *Senior Director, AI Transformation Leader* (app deadline 2026-12-11).
- **Responsible AI / regulatory (↑):** Vuori; Rush University Medical Center; Beth Israel Lahey Health; HealthEquity; Sedgwick; Slalom (NIST AI RMF + ISO/IEC 42001 explicit); Boeing (DoD AI + NIST AI RMF).
- **GenAI/Agentic reference arch (↑, owned at L45):** Wells Fargo *Principal Architect — GenAI and Agentic AI*; Verizon *5-layer stack*; BMO; Capgemini *Principal AI Enterprise Architect*; Huron *Senior AI Infrastructure Architect*; HMG Technology *AI Architect (LLMs | MCP | Text-to-SQL)*; **PTC** *Senior Enterprise AI Control Plane Engineer* (MCP gateways, LLM gateways, Foundry AI Gateway, Agent 365 Registry, Agentforce / MuleSoft Agent Fabric, Boomi, Kong, Apigee); **6sense** *Principal AI Architect, Agentic Platform*; **Slalom** *AI Security Architect* (MCP, tool/function calling).
- **Global / sovereign AI / data residency:** NTT DATA *Senior Principal AI Infrastructure Architect* (Dublin); NTT DATA *AI Architect Sr. Advisor*; **NTT DATA** *Senior Principal Data Architect, SAP Business AI Platform* (Johannesburg, 2026-12-04); Oracle *AI Infrastructure Architect*; Microsoft *Senior Cloud & AI Infrastructure CSA (CTJ — Poly)*.
- **AI security controls (↑, owned at L45):** Slalom (prompt injection, data exfiltration, model and agent abuse); 6sense (prompt injection, tool poisoning, multi-tenant isolation); Aimpoint Digital (end-to-end AI security programs); BMO (guardrails, workload identity, policy-as-code).
- **Strategic partnerships / multi-vendor:** Aimpoint Digital *Director of AI Platforms and Infrastructure* (ChatGPT Enterprise + Claude Enterprise ownership); Accenture *AI Infrastructure Architect*; Postman (OpenAI/Anthropic/AWS); PTC (Foundry, Agentforce, Agent 365, Boomi, Kong, Apigee).
- **CAIO / decision rights:** Scotiabank *Chief AI Architect*; Metso *"Act as Chief AI Architect"* (explicit); GE HealthCare *Senior Director, AI Transformation*; the Fortune-500 CAIO trend continues (the Rework tracker's September-2026 cut registered 54 F500 firms with an enterprise-wide CAIO).
- **Future of AI / physical AI (↑):** **Caterpillar** *Principal Architect, AI Factory (Physical AI)* (2026-11-17); **Oracle** *Robotics & Physical AI Architect* (2026-09-24).

## Why no additions this cycle

Per continuity-bias rules the bar for new content is: ≥3 distinct ≤90-day postings AND ≥0.30 frequency AND cannot be incrementally extended. Every requirement at or above 0.30 in the 2026-12 sample either (a) is already owned by an existing senior-architect module, or (b) is owned by a lower-level role per the hierarchy — in which case this repo links to that owner rather than duplicating.

Candidate gaps considered and rejected this cycle:

- **MCP / tool-mesh governance as a standalone theme** (0.29) — fits inside the existing agentic reference architecture theme (owned at L45) plus AI-security-controls (owned at L45). Senior-architect framing — MCP trust-boundary policy and gateway vendor-matrix decisions — is already handled by MOD-403 (standards/ARB) and MOD-407 (partnerships).
- **Physical AI / world-model enterprise architecture** (0.17 standalone) — below the threshold. Caterpillar and Oracle postings are predominantly L35 (hardware fabric, petabyte sensor data, NVLink/InfiniBand) and L45 (reference architecture). Senior-architect strategic framing is already in MOD-410.
- **Agent lifecycle governance / bounded-autonomy policy** (0.22) — below threshold and a sharpening of existing governance (MOD-403) and responsible-AI (MOD-405) themes rather than a new concern. Metso, 6sense, and Slalom language on HITL, escalation tiers, and autonomy classification is accommodated by existing governance module without a new topic.
- **EU AI Act 2026-12-02 enforcement specifics as a standalone theme** (0.12) — absorbed by existing MOD-405 + Project-403. The 2026-12-02 enforcement milestone (two new prohibitions live, GPAI content-marking obligations active, Article 50 transparency enforceable; high-risk Annex III deferred to 2027-12-02) is a content-freshness update at the resource/case-study layer, not a curriculum-structure change.

## Non-structural refreshes flagged for next content-freshness pass

These are **not** curriculum changes and do not run through the delta. They are a note to whoever next refreshes the lesson resource lists:

1. **MOD-405 / Project-403** — add the 2026-12-02 EU AI Act enforcement milestone to the regulatory-timeline resource list (new Article 5 prohibitions, GPAI content-marking under Article 50, high-risk Annex III deferred to 2027-12-02).
2. **MOD-407** — refresh the MCP / AI-gateway vendor matrix with the names now appearing in enterprise postings: Microsoft Foundry AI Gateway, Agent 365 Registry, Agentforce / MuleSoft Agent Fabric, Boomi API Control Plane, Kong, Apigee, Amazon Bedrock. (Vendor selection remains an L45 responsibility; MOD-407's role is portfolio positioning.)
3. **MOD-410** — add Caterpillar / Oracle physical-AI principal-architect roles as case studies for enterprise physical-AI strategy.

## External resources for out-of-scope depth

Learners who need the Level-45 or lower implementation depth should consult the sibling curricula:

- `ai-infra-architect-learning` — GenAI reference architecture, MCP / AI gateway patterns, LLM platform engineering, AI-specific security controls
- `ai-infra-ml-platform-learning` — LLMOps, observability, model-gateway implementation
- `ai-infra-performance-learning` — GPU cluster design, distributed-training collectives, NCCL/InfiniBand, physical-AI simulation infrastructure
- `ai-infra-principal-engineer-learning` — deep platform-engineering authority
- `ai-infra-sre-learning` — AI reliability, incident response for AI systems

## Research methodology notes

- Thirty-two postings carried forward from the 2026-11 packet after filtering for the new 2026-09-13 window (Huron 2026-08-04 and NVIDIA AI Infrastructure Global Architect 2026-08 dropped as out-of-window).
- Ten new postings added from a focused 2026-11-13 → 2026-12-12 delta scan via WebSearch across LinkedIn, Greenhouse, Lever, company career pages, zapply.jobs, freehire.me, and specialist aggregators.
- For gated aggregators returning HTTP 403/404, responsibilities were captured from the public search snippet; these are tagged by the absence of a verbatim quote in the raw JSON.
- No posting was double-counted across employers; two postings from the same employer are listed only when the roles are materially distinct (e.g., Aimpoint Digital's Director of AI Platforms vs. Lead AI Security Architect; NTT DATA's Dublin Senior Principal role vs. the Johannesburg SAP Business AI Platform role).
- Frequencies are sample-weighted and should be treated as directional, not statistically precise.

## Change log

- **2026-11-12** — initial research packet. 35 postings, zero proposed additions.
- **2026-12-12** — delta scan. 42 postings (32 carried forward, 10 new). Zero proposed additions. Governance, GenAI / agentic reference architecture, responsible AI, AI security controls, and future-of-AI / physical AI all trended up, but none crosses the four-part continuity-bias bar at the senior-architect level — the trending themes owned here are already comprehensively covered, and the trending themes owned at lower levels remain lower-level responsibilities. Three non-structural content-freshness refreshes flagged.
