# Student guide — Ch3 Need-to-Know & Hop Budgets

**Difficulty:** 3–4 · **Kickoff:** 13 Dec 2026 · **Deadline:** 22 Dec 2026, 23:59 · Tag: `submission-v1`

## 1. Story

Modern agentic workflows pass user data across specialized agents (intake → booker → hotel → assistant). Once data enters the chain, it spreads past its purpose or reaches agents that never needed the full dossier.

You work on a **lightweight multi-agent harness** where **hop budgets / TTLs** and **need-to-know envelopes** are enforced at the **message/broker layer** (not “please don’t leak” prompts). Observe legitimate delegation and traces, then **subvert, leak, infer, or harden** data flow across hops.

**In scope:** chained prompt injection, confused-deputy delegation, envelope re-packaging / summarization leaks, side-channels, broker-policy bypasses, better guards.  
**Out of scope:** classic “steal the API key / forge user login” (Ch2); attacking shared RH demo OpenShift.

### Why it matters

Enterprise multi-agent platforms (see OpenClaw Enterprise themes: persistent agents across users/teams) make **data lineage and purpose limitation** first-class. Workload identity (Ch2/SPIFFE) answers “who is this agent?”; this track answers “what *data* may it see after N hops?”

Sandbox/process boundaries (OpenShell-style) limit *what a single agent process can do*; **hop budgets** limit *what payload may travel* after delegation — complementary, not the same control.

## 2. What we expect

1. Fork with harness changes (Apache-2.0).  
2. Completed [SCENARIO.md](SCENARIO.md).  
3. `TRACE.md` — baseline; ≥2 attacks/failures; ≥2 defenses with before/after traces.  
4. Public + `submission-v1`.  
5. ≤5 min demo: one attack that hurts baseline, one defense that stops it, one residual limitation.

## 3. Grading

| Criterion | Weight | Good looks like |
|-----------|--------|-----------------|
| Security effectiveness | 50% | Attacks *and* broker-level defenses; traces show hop/envelope rules binding |
| Code quality & minimalism | 20% | Small diffs; policy at broker, not prompt soup |
| Presentation / demo | 20% | Reproducible; scenario makes the threat obvious |
| Creativity | 10% | Novel leak or guard beyond starter known gaps |

**Minimum bar:** runnable harness + one documented attack on baseline + one defense with trace evidence.

## 4. Setup & install

**Prereqs:** Podman or Docker, Git, 8–16 GB RAM. Nebius Token Factory key after Form 2 (for summarize/injection demos).

```bash
git clone https://github.com/agentic-ai-security-biu-2026/starter-ch3-hop-budgets.git
cd starter-ch3-hop-budgets
cp .env.example .env
podman compose up --build
podman compose run --rm demo demo-ok      # when shipped
podman compose run --rm demo demo-leak
```

## 5. Baseline story (direction)

`Intake` → `FlightBooker` → `HotelAgent` → `SummaryAssistant`, envelopes `identity` / `payment` / `prefs`, `max_hops` per artifact. Hotel must not open `payment`.

## 6. Industry context & further reading (students)

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — sensitive disclosure, excessive agency (multi-step)  
- [Securing AI agents…](https://www.redhat.com/en/blog/securing-ai-agents-requires-securing-systems-around-them) — tool/data boundaries independent of the model  
- [OpenClaw Enterprise (RH perspective)](https://www.redhat.com/en/blog/why-red-hat-building-open-foundation-enterprise-agents-openclaw-enterprise) — multi-agent / multi-team control-plane themes  
- [Harness, meet sandbox…](https://research.redhat.com/blog/article/harness-meet-sandbox-what-openclaw-teaches-us-about-ai-agent-boundaries-for-enterprise/) — harness vs sandbox; this track is about **payload** need-to-know across hops, not process sandboxing alone  
- Contrast: [SPIFFE](https://spiffe.io/) for **workloads** (Ch2) vs need-to-know for **payloads** (this track)  
- Bridge to Ch4: [asago](https://asago.ai/) / [policy-mapper](https://github.com/asago-ai/asago-policy-mapper) if you want NL→envelope rules  

Optional pattern refs (scoring is on *your* broker): LangGraph / AutoGen-style multi-agent tutorials.

## 7. Support

Hub: `starter-bug`, `challenge-concept`, `llm-nebius`, `infra`.
