# Prompt Optimizer — Zero-API-Cost Template

**Category:** Zero-API-Cost (local agent + local model)
**Cost:** $0 per run — agent and evaluation model both run locally via Ollama or MLX
**Compatible with:** [Karpathy's autoresearch](https://github.com/karpathy/autoresearch) (MIT licensed)

---

## RESEARCH_GOAL

Maximize the conversion rate of a single piece of copy — a headline, CTA button, email subject line, landing page hero text, or ad creative — by autonomously generating, scoring, and iterating on variants.

**Target copy** (replace with your own):
```
Current: "Start your free trial today"
Optimizing for: click-through rate on a SaaS landing page CTA
Audience: B2B founders, 30–50, technical
```

**Primary metric:** Predicted click-through likelihood (0–10 score assigned by evaluation model)
**Secondary metric:** Clarity score (0–10) — penalizes jargon, ambiguity, passive voice

---

## MODEL_CONFIG

```yaml
agent_model: ollama/llama3.1        # generates variant mutations
evaluation_model: ollama/llama3.1   # scores each variant
# Both use the same local model — no API key required
# To use a separate evaluation model: set evaluation_model: ollama/mistral
```

---

## EXPERIMENT_PROTOCOL

Each iteration, the agent applies one of the following mutation strategies to the current best-scoring variant:

1. **Tone shift** — rewrite at a different register (urgent → confident, casual → direct, feature-led → benefit-led)
2. **Length compress** — cut to 50% of current word count while preserving the core offer
3. **Length expand** — add one concrete specificity (number, timeframe, named outcome)
4. **CTA rewrite** — swap verb and/or object ("Start free trial" → "Get instant access" → "See it in action")
5. **Audience anchor** — add a qualifier that speaks directly to the target audience
6. **Negative reframe** — flip from positive to loss-aversion framing ("unlock X" → "stop losing X")
7. **Social proof inject** — prepend a micro-proof element ("Join 2,400 founders who...")

The agent cycles through all 7 strategies before repeating. It always builds on the current highest-scoring variant, not the original.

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

## STOPPING_RULES

Stop when **either** condition is met:

1. **Iteration cap:** 50 iterations completed
2. **Convergence:** The top-3 variants by composite score have all been generated in the last 15 iterations (no improvement in 15 consecutive runs)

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
CTR score: [X/10]
Clarity score: [X/10]
Composite: [X.X/10]
Champion: [current best variant + score]
```

At session end, output:
1. Top 5 variants ranked by composite score
2. Mutation strategy that produced the most top-5 results
3. Recommended variant for live A/B testing

---

## HOW TO RUN

**Prerequisites:**
- [Karpathy's autoresearch](https://github.com/karpathy/autoresearch) installed
- [Ollama](https://ollama.ai) installed with `llama3.1` pulled: `ollama pull llama3.1`

**Run:**
```bash
# 1. Edit RESEARCH_GOAL above with your copy and audience
# 2. Save this file as program.md in your working directory
cp prompt-optimizer-zero-api-cost.md program.md

# 3. Run autoresearch
autoresearch program.md

# 4. Results are logged to experiment_log.jsonl
```

**Total cost:** $0 (local inference only)

---

*Part of The Autoresearch Playbook — 12 ready-to-run program.md templates.*
*Templates inspired by and fully compatible with Andrej Karpathy's open-source autoresearch project (MIT licensed, github.com/karpathy/autoresearch).*
*This product is independently created and is not endorsed by or affiliated with Andrej Karpathy.*
