# Prompt Optimizer — Hybrid Template

**Category:** Hybrid (local agent mutation + Claude Haiku API evaluation)
**Cost:** ~$0.01–$0.05 per 50-iteration run at Haiku 4.5 rates ($0.25/$1.25 per MTok)
**Compatible with:** [Karpathy's autoresearch](https://github.com/karpathy/autoresearch) (MIT licensed)

**When to use this over the Zero-API-Cost template:**
Use this template when you need higher evaluation confidence — Haiku's scoring is significantly more consistent than local models on subjective copy quality. The cost difference is negligible (~$0.02/run) and the evaluation quality gap is meaningful.

---

## RESEARCH_GOAL

Maximize the conversion rate of a single piece of copy — a headline, CTA button, email subject line, landing page hero text, or ad creative — using a local model for variant generation and Claude Haiku for high-quality evaluation.

**Target copy** (replace with your own):
```
Current: "Start your free trial today"
Optimizing for: click-through rate on a SaaS landing page CTA
Audience: B2B founders, 30–50, technical
```

**Primary metric:** Predicted click-through likelihood (0–10 score assigned by Claude Haiku)
**Secondary metric:** Clarity score (0–10) — penalizes jargon, ambiguity, passive voice

---

## MODEL_CONFIG

```yaml
agent_model: ollama/llama3.1           # generates variant mutations (local, $0)
evaluation_model: claude-haiku-4-5     # scores each variant (API, ~$0.0003/evaluation)
cache_prompt: true                     # anthropic-beta prompt caching header
                                       # cache reads = 10% of input price
                                       # structures system prompt to maximize cache hits
                                       # estimated cache savings: 60–80% on long runs
```

---

## COST_GUARD

```yaml
max_cost_usd: 2.00    # hard stop — loop terminates if cumulative API spend reaches $2.00
                      # at Haiku rates (~$0.0003/eval), this allows ~6,600 evaluations
                      # a 50-iteration run costs ~$0.015 — well under the guard
                      # raise to 5.00 for very long runs (200+ iterations)
```

**Cost transparency:** The loop logs cumulative API spend after each evaluation. You will never wake up to a surprise bill.

---

## EXPERIMENT_PROTOCOL

Each iteration, the **local agent** (Ollama) applies one of the following mutation strategies to the current best-scoring variant:

1. **Tone shift** — rewrite at a different register (urgent → confident, casual → direct, feature-led → benefit-led)
2. **Length compress** — cut to 50% of current word count while preserving the core offer
3. **Length expand** — add one concrete specificity (number, timeframe, named outcome)
4. **CTA rewrite** — swap verb and/or object ("Start free trial" → "Get instant access" → "See it in action")
5. **Audience anchor** — add a qualifier that speaks directly to the target audience
6. **Negative reframe** — flip from positive to loss-aversion framing ("unlock X" → "stop losing X")
7. **Social proof inject** — prepend a micro-proof element ("Join 2,400 founders who...")

The agent cycles through all 7 strategies before repeating. It always builds on the current highest-scoring variant, not the original.

**Evaluation step:** After each mutation, the **Claude Haiku API** scores the variant on the criteria below. Haiku sees only the variant text and the scoring rubric — it does not see the full conversation history (maximizes cache hits on the system prompt).

---

## EVALUATION_CRITERIA

Score each variant on two dimensions (1–10 each):

**Click-through likelihood (weight: 0.7)**
- 9–10: Clear benefit, specific, urgent, no friction
- 7–8: Clear benefit, somewhat specific
- 5–6: Vague benefit or friction present
- 3–4: Feature-led, no clear benefit to reader
- 1–2: Confusing, jargon-heavy, or passive

**Clarity (weight: 0.3)**
- 9–10: A 12-year-old could understand it instantly
- 7–8: Clear to the target audience, minimal jargon
- 5–6: Requires context to understand
- 3–4: Jargon or ambiguity present
- 1–2: Opaque or requires specialist knowledge

**Composite score = (CTR_score × 0.7) + (clarity_score × 0.3)**

Track composite score per variant. The highest composite score is the current champion.

---

## PROMPT CACHING SETUP

This template is structured to maximize Claude's prompt caching. The system prompt (evaluation rubric + criteria) is identical across all iterations, so it is cached after the first call. Subsequent evaluations pay only 10% of standard input price for the cached portion.

**Cache-optimized structure:**
- System prompt: static evaluation rubric (cached from iteration 2 onward)
- User message: variant text only (small, not cached — this is correct)

Do not modify the system prompt between iterations — doing so breaks the cache and eliminates savings.

---

## STOPPING_RULES

Stop when **any** condition is met:

1. **Cost guard triggered:** cumulative API spend reaches `max_cost_usd`
2. **Iteration cap:** 50 iterations completed (raise to 200 for overnight runs)
3. **Convergence:** The top-3 variants by composite score have all been generated in the last 15 iterations (no improvement in 15 consecutive runs)

Do NOT stop based on a fixed number of visitors or impressions — statistical significance on live traffic requires minimum 200 conversions per variant (not 200 visitors). This template optimizes for predicted quality; live A/B testing is the validation step after you have a strong candidate.

---

## RULES

The agent must follow these constraints on every variant:

- Maximum 12 words (hard cap)
- No superlatives without evidence ("best," "fastest," "only") — flag and reject
- No urgency manufactured by deadline ("today only," "limited time") unless a real deadline exists
- Preserve brand voice: [describe your brand voice here, e.g., "direct, confident, no fluff"]
- All variants must be truthful — do not invent features, numbers, or guarantees
- Do not reuse a variant that has already been scored in this run

---

## OUTPUT FORMAT

After each iteration, log:

```
Iteration: [N]
Strategy applied: [strategy name]
Variant: "[text]"
CTR score: [X/10] (Haiku)
Clarity score: [X/10] (Haiku)
Composite: [X.X/10]
API cost this call: $[X.XXXX]
Cumulative API cost: $[X.XX] / $[max_cost_usd] limit
Champion: [current best variant + score]
```

At session end, output:
1. Top 5 variants ranked by composite score
2. Mutation strategy that produced the most top-5 results
3. Total API spend for this run
4. Estimated savings from prompt caching (calls × cached tokens × $0.90 discount)
5. Recommended variant for live A/B testing

---

## HOW TO RUN

**Prerequisites:**
- [Karpathy's autoresearch](https://github.com/karpathy/autoresearch) installed
- [Ollama](https://ollama.ai) installed with `llama3.1` pulled: `ollama pull llama3.1`
- Anthropic API key (for Haiku evaluation): `export ANTHROPIC_API_KEY=sk-ant-...`

**Run:**
```bash
# 1. Edit RESEARCH_GOAL above with your copy and audience
# 2. Set your ANTHROPIC_API_KEY environment variable
export ANTHROPIC_API_KEY=your-key-here

# 3. Save this file as program.md in your working directory
cp prompt-optimizer-hybrid.md program.md

# 4. Run autoresearch
autoresearch program.md

# 5. Results are logged to experiment_log.jsonl
# 6. Monitor cost in real-time — the loop logs cumulative spend after each call
```

**Estimated cost for a 50-iteration run:** ~$0.01–$0.05 (Haiku evaluations only; agent runs locally at $0)

---

*Part of The Autoresearch Playbook — 12 ready-to-run program.md templates.*
*Templates inspired by and fully compatible with Andrej Karpathy's open-source autoresearch project (MIT licensed, github.com/karpathy/autoresearch).*
*This product is independently created and is not endorsed by or affiliated with Andrej Karpathy.*
