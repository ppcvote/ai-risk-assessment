# AI Risk Management Assessment Report
## Ultra Lab Agent Fleet — NIST AI RMF 1.0 + Agentic Profile

**Assessment Date:** April 6, 2026
**System:** Ultra Lab Agent Fleet (4 autonomous AI agents)
**Assessor:** MinYi Xie, Ultra Lab
**Framework:** NIST AI RMF 1.0 + Cloud Security Alliance Agentic Profile v1.0
**Risk Profile:** HIGH (24/7 autonomous execution, 105 daily tasks)

---

## I. Executive Summary

This report assesses the AI risk management posture of Ultra Lab's Agent Fleet — 4 autonomous AI agents running 24/7 on WSL2 Ubuntu, executing 105 daily tasks across 8 platforms (Threads, Discord, Telegram, Dev.to, Moltbook, and others).

**System Overview:**

| Agent | Function | Autonomy Tier | Daily Tasks |
|-------|----------|:------------:|:-----------:|
| UltraLabTW | AI thought leadership, content generation | Tier 2 | ~30 |
| MindThreadBot | Social media automation (27 Threads accounts) | Tier 3 | ~40 |
| UltraProbeBot | Security scanning, monitoring | Tier 2 | ~20 |
| UltraAdvisor | Financial content, market reports | Tier 2 | ~15 |

**Infrastructure:**
- Runtime: WSL2 Ubuntu + RTX 3060 Ti
- Models: Gemini 2.5 Flash + Ollama ultralab:7b (local)
- Gateway: OpenClaw on port 18789, systemd service
- Timers: ~40 active systemd timers

**Key Findings:**

| Priority | Count | Examples |
|----------|:-----:|---------|
| Critical | 3 | No formal autonomy scope document, no agent accountability register, no kill switch procedure |
| High | 5 | No behavioral anomaly detection, no delegation depth limits, incomplete incident playbooks |
| Medium | 8 | Training gaps, stakeholder feedback mechanisms, environmental impact assessment |
| Low | 4 | Documentation optimization, review schedule formalization |

**Current Maturity: 2.1 / 5.0** (Partially Defined)

---

## II. System Context & Risk Characterization

### Autonomy Classification (AG-GV.1)

| Agent | Tier | Justification |
|-------|:----:|--------------|
| UltraLabTW | **Tier 2** (Constrained) | Generates content from approved templates; publishes to pre-authorized platforms; no financial actions |
| MindThreadBot | **Tier 3** (Broad) | Manages 27 accounts autonomously; responds to comments; makes content decisions; refills library via Gemini |
| UltraProbeBot | **Tier 2** (Constrained) | Runs scans on request; generates reports; no write access to external systems |
| UltraAdvisor | **Tier 2** (Constrained) | Generates market reports; publishes to authorized endpoints; no trading actions |

### Risk Impact Matrix

| Impact Area | Likelihood | Severity | Risk Level |
|------------|:----------:|:--------:|:----------:|
| Content quality degradation | Medium | Low | Medium |
| Platform account suspension (Threads ToS) | Medium | High | High |
| Data leakage (API keys, user data) | Low | Critical | High |
| Reputational damage (inappropriate content) | Low | High | Medium |
| Financial loss (API cost overrun) | Low | Medium | Low |
| Regulatory non-compliance (TW AI Basic Act) | Medium | High | High |

---

## III. GOVERN Function Assessment

### GOVERN 1: Risk Management Policies

| ID | Requirement | Current State | Level | Gap |
|----|------------|---------------|:-----:|-----|
| 1.1 | Legal/regulatory requirements documented | Taiwan AI Basic Act identified; no formal compliance matrix | 1 | Need formal compliance mapping |
| 1.2 | Trustworthy AI in policies | SOUL.md contains 12 anti-social-engineering rules; CLAUDE.md has guardrails | 2 | Not formalized as policy |
| 1.3 | Risk management activity levels | Informal — based on founder judgment | 1 | Need formal risk tolerance framework |
| 1.4 | Transparent controls | Gateway has MemoryHigh/MemoryMax limits; Gemini reasoning=false | 2 | Controls exist but not documented as risk controls |
| 1.5 | Monitoring and review | Systemd timers run health checks; manual review | 2 | No scheduled formal review |
| 1.6 | AI system inventory | 4 agents documented in CLAUDE.md | 3 | Adequate |
| 1.7 | Decommissioning procedures | Cold email paused, Bluesky paused — informal process | 1 | Need formal decommission procedure |

### GOVERN 2: Accountability

| ID | Requirement | Current State | Level |
|----|------------|---------------|:-----:|
| 2.1 | Roles documented | Solo founder — all roles are one person | 2 |
| 2.2 | Personnel training | Self-taught; no formal AI risk training | 1 |
| 2.3 | Executive ownership | Founder makes all decisions — ownership is clear but undocumented | 2 |

### GOVERN 3-6: Culture, Stakeholders, Third-Party

| ID | Current State | Level |
|----|--------------|:-----:|
| 3.1 | Solo operation — no team diversity | 0 |
| 4.1 | Safety-first culture demonstrated (Gemini billing incident → policy change) | 3 |
| 5.1 | Discord community (268 members) provides feedback | 2 |
| 6.1 | Third-party risks: Gemini API, Vercel, Firebase — no formal assessment | 1 |
| 6.2 | Contingency: WSL crash recovery documented; no API failover | 2 |

**GOVERN Average: 1.7 / 5.0**

---

## IV. MAP Function Assessment

| ID | Requirement | Current State | Level |
|----|------------|---------------|:-----:|
| 1.1 | Intended purposes documented | Each agent's purpose in CLAUDE.md | 3 |
| 1.5 | Risk tolerances determined | Informal — "don't lose money, don't embarrass the brand" | 1 |
| 2.1 | Tasks and methods documented | Agent tasks in openclaw-agent.md memory file | 3 |
| 2.2 | Knowledge limits documented | Model limitations acknowledged (Gemini reasoning=false) | 2 |
| 3.4 | Operator proficiency | Founder is sole operator; proficient but bus factor = 1 | 2 |
| 3.5 | Human oversight defined | Some tasks auto-execute, some require TG bot approval | 2 |
| 5.1 | Impact characterization | $127.80 Gemini incident documented as case study | 3 |

**MAP Average: 2.3 / 5.0**

---

## V. MEASURE Function Assessment

| ID | Requirement | Current State | Level |
|----|------------|---------------|:-----:|
| 1.1 | Metrics selected | Token usage, task completion rate, error rate tracked | 2 |
| 2.4 | Production monitoring | Health checks via systemd; TG bot alerts; Firestore dashboards | 3 |
| 2.5 | Reliability documented | Dream cycle, daily reflect, memory consolidate — self-healing 3-tier system | 3 |
| 2.6 | Safety evaluation | SOUL.md security rules; eval removed from autonomous-brain | 3 |
| 2.7 | Security evaluation | prompt-defense-audit exists; Gateway has MemoryMax limits | 3 |
| 2.10 | Privacy risk | PII redacted from workspace files; no user PII collected | 3 |
| 2.12 | Environmental impact | Local GPU (RTX 3060 Ti) minimizes cloud compute; not formally assessed | 1 |
| 3.1 | Risk tracking | Manual — founder reviews alerts daily | 2 |

**MEASURE Average: 2.5 / 5.0**

---

## VI. MANAGE Function Assessment

| ID | Requirement | Current State | Level |
|----|------------|---------------|:-----:|
| 1.1 | System achieves purposes | 105 tasks/day executing; MindThread 3.3M views | 3 |
| 1.3 | Risk responses developed | Gemini key policy, gateway stability fixes, token burn prevention | 3 |
| 2.3 | Unknown risk procedures | WSL crash recovery documented; Bluesky paused when failing | 2 |
| 2.4 | Deactivate underperforming | Cold email paused (82% bounce, 0 replies); Bluesky paused | 3 |
| 3.1 | Third-party monitoring | Ollama model downloads blocked during inference (documented) | 3 |
| 4.1 | Post-deployment monitoring | TG bot @Ultra_Agentbot for real-time alerts | 3 |
| 4.3 | Incident communication | Incidents documented in memory files; no external communication plan | 2 |

**MANAGE Average: 2.7 / 5.0**

---

## VII. Agentic-Specific Assessment (AG Profile)

| Control | Requirement | Current State | Level | Critical Gap? |
|---------|------------|---------------|:-----:|:------------:|
| AG-GV.1 | Autonomy tier classification | Classified in this report (first time) | 2 | Yes |
| AG-GV.2 | Agent accountability register | Not documented | 0 | **Yes** |
| AG-GV.3 | Authorized action scope | Implicit in timer configs; not formalized | 1 | **Yes** |
| AG-MS.1 | Runtime behavioral monitoring | Health checks exist; no anomaly detection | 2 | Yes |
| AG-MS.2 | Action velocity baselines | Not measured | 0 | Yes |
| AG-MS.3 | Delegation depth limits | No multi-agent delegation currently | N/A | No |
| AG-MG.1 | Agentic incident playbooks | WSL crash and API failure documented; no agent compromise playbook | 1 | **Yes** |
| AG-MG.2 | Kill switch procedure | `systemctl stop` available but no formal procedure | 1 | Yes |

**Agentic Average: 1.0 / 5.0**

---

## VIII. Maturity Summary

| Function | Current | Target (Q4 2026) | Gap |
|----------|:-------:|:-----------------:|:---:|
| GOVERN | 1.7 | 3.0 | 1.3 |
| MAP | 2.3 | 3.0 | 0.7 |
| MEASURE | 2.5 | 3.5 | 1.0 |
| MANAGE | 2.7 | 3.5 | 0.8 |
| AGENTIC | 1.0 | 3.0 | 2.0 |
| **OVERALL** | **2.1** | **3.2** | **1.1** |

---

## IX. Priority Remediation Plan

### Critical (Do Immediately)

| # | Gap | Action | Timeline |
|---|-----|--------|----------|
| C1 | No agent accountability register | Create register: owner, scope, escalation path for each agent | 2 weeks |
| C2 | No formal autonomy scope | Document authorized actions per agent; define what requires human approval | 2 weeks |
| C3 | No kill switch procedure | Document emergency shutdown procedure; test monthly | 1 week |

### High (Q2 2026)

| # | Gap | Action | Timeline |
|---|-----|--------|----------|
| H1 | No behavioral anomaly detection | Add action velocity monitoring; alert on >150% baseline | 4 weeks |
| H2 | No agent compromise playbook | Write and test playbook for: compromise, hijack, runaway | 3 weeks |
| H3 | No compliance matrix | Map Taiwan AI Basic Act + NIST AI RMF to agent operations | 3 weeks |
| H4 | No formal risk tolerance framework | Define acceptable risk levels for content, API cost, platform risk | 2 weeks |
| H5 | Bus factor = 1 | Document recovery procedures for someone else to take over | 4 weeks |

### Medium (Q3 2026)

| # | Gap | Action | Timeline |
|---|-----|--------|----------|
| M1 | ISO 42001 certification | Research and enroll in Lead Auditor course | 8 weeks |
| M2 | Environmental impact | Measure GPU power consumption; document carbon footprint | 2 weeks |
| M3 | Third-party risk assessment | Formal assessment of Gemini, Vercel, Firebase dependencies | 3 weeks |

---

## X. Assessment Methodology

### How This Assessment Was Conducted

1. **Documentation Review:** CLAUDE.md, SOUL.md, memory files, systemd timer configs, Gateway source code
2. **System Inspection:** Agent behavior logs, Firestore dashboards, TG bot alert history
3. **Incident Review:** Gemini $127.80 billing incident, WSL crash events, cold email pause decision
4. **Framework Mapping:** Each NIST AI RMF subcategory + CSA Agentic Profile mapped to system evidence

### Limitations

- Self-assessment (no independent auditor)
- Solo founder = assessor, developer, and operator are the same person
- First assessment — no historical baseline for comparison
- Agentic Profile is an emerging standard (not yet formally adopted by NIST)

---

## XI. Tools Used

- **prompt-defense-audit v1.2.1** — System prompt defense scanning (12 vectors, LLM-calibrated 69.6% agreement)
- **UltraProbe** — Website security and AI visibility scanning
- **NIST AI RMF 1.0** — Core assessment framework
- **CSA Agentic Profile v1.0** — Agent-specific governance extensions

---

*This assessment is published as open-source documentation to demonstrate AI risk management practices for autonomous agent systems. It is not a certification or formal audit.*

**Author:** MinYi Xie — Ultra Lab
**Contact:** minyi@ultralab.tw
**Last Updated:** April 6, 2026
