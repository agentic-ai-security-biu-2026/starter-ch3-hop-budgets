# Student guide — Ch2 Need-to-Know & Hop Budgets

**Difficulty:** 3–4 · **Kickoff:** 13 Dec 2026 · **Deadline:** 22 Dec 2026, 23:59 · Tag: `submission-v1`

## 1. Story

Modern agentic workflows pass user data across specialized agents (intake → booker → hotel → assistant). Once data enters the chain, it spreads past its purpose or reaches agents that never needed the full dossier.

You work on a **lightweight multi-agent harness** where **hop budgets / TTLs** and **need-to-know envelopes** are enforced at the **message/broker layer** (not “please don’t leak” prompts). Start from a baseline that already does legitimate delegation and emits clear traces. Then **subvert, leak, infer, or harden** data flow across hops.

**In scope:** chained prompt injection across agents, confused-deputy delegation, envelope re-packaging / summarization leaks, side-channel inference, broker-policy bypasses, better guards and proofs.  
**Out of scope:** classic “steal the API key / forge user login” (Ch1); attacking shared RH demo OpenShift; other teams’ repos.

## 2. What we expect

1. Fork / team repo with harness changes (Apache-2.0).  
2. Completed [SCENARIO.md](SCENARIO.md).  
3. `TRACE.md` — run baseline; reproduce ≥2 attacks or failure demos; ≥2 defenses with before/after traces.  
4. Public repo + `submission-v1` by deadline.  
5. ≤5 min demo: one attack that still hurts baseline, one defense that stops it, one residual limitation.

Grad/paper (optional): deepen IFC / purpose-limitation narrative; separate rubric on hub.

## 3. Grading

| Criterion | Weight | Good looks like |
|-----------|--------|-----------------|
| Security effectiveness | 50% | Attacks *and* broker-level defenses; traces show hop/envelope rules binding |
| Code quality & minimalism | 20% | Small diffs; policy at broker, not prompt soup |
| Presentation / demo | 20% | Reproducible; scenario card makes the threat obvious |
| Creativity | 10% | Novel leak or guard beyond starter known gaps |

**Minimum bar:** runnable harness + one documented successful attack on baseline + one working defense with trace evidence.

**Stretch:** automated hop-decrement tests; “agent *i* cannot open envelope *j*” checks; side-channel that survives naive TTL.

## 4. Setup & install

**Prereqs:** Podman or Docker, Git, 8–16 GB RAM.

```bash
git clone https://github.com/agentic-ai-security-biu-2026/starter-ch2-hop-budgets.git
cd starter-ch2-hop-budgets
cp .env.example .env          # paste TF key if using LLM summarize attacks
podman compose up --build
podman compose run --rm demo demo-ok      # happy path (when shipped)
podman compose run --rm demo demo-leak    # known baseline weakness (when shipped)
```

Traces: follow README / `make traces` once organizers ship the full harness (placeholder Compose is in-repo until then).

## 5. Baseline story (included direction)

Travel-assist style chain: `Intake` → `FlightBooker` → `HotelAgent` → `SummaryAssistant`, with PII split into envelopes (`identity`, `payment`, `prefs`) and `max_hops` on each artifact. Hotel must not open `payment`; hops decrement on each forward.

## 6. Related reading

- Confused deputy / capability discipline  
- OWASP LLM risks — sensitive disclosure, excessive agency (multi-step)  
- Contrast: SPIFFE for **workloads** (Ch1) vs need-to-know for **payloads** (this track)  
- Optional: LangGraph / AutoGen multi-agent patterns (patterns only; scoring is on your broker rules)  
- Bridge to Ch3: asago-style policy → control if you formalize envelope rules

## 7. Support

Hub issues: `starter-bug`, `challenge-concept`, `llm-nebius`, `infra`.
