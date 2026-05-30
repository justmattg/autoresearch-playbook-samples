# autoresearch-playbook-samples

Free `program.md` starter templates for [Andrej Karpathy's autoresearch](https://github.com/karpathy/autoresearch) — the autonomous AI experiment loop that reached 84,000+ GitHub stars in under 3 months.

---

## What is autoresearch?

Karpathy's [autoresearch](https://github.com/karpathy/autoresearch) is an open-source tool that lets an AI agent autonomously run hundreds of experiments overnight using a single human-maintained `program.md` file. You define the goal, the metrics, and the rules. The agent generates variants, evaluates them, and iterates — unattended — until it finds what works. [Fortune called it "The Karpathy Loop"](https://fortune.com/2026/03/17/andrej-karpathy-loop-autonomous-ai-agents-future/) after Shopify used it to run 700 experiments in 2 days.

This repo contains **2 free starter templates** from The Autoresearch Playbook — ready to copy, edit, and run.

---

## What's in this repo

| Template | Category | Use case | API cost |
|----------|----------|----------|----------|
| [`prompt-optimizer-zero-api-cost.md`](templates/prompt-optimizer-zero-api-cost.md) | Zero-API-Cost | Optimize headlines, CTAs, email subject lines, ad copy | $0 (local Ollama) |
| [`prompt-optimizer-hybrid.md`](templates/prompt-optimizer-hybrid.md) | Hybrid | Same, with higher-confidence evaluation via Claude Haiku | ~$0.01–$0.05/run |

Both templates include:
- `RESEARCH_GOAL` — define your copy and target metric
- `EXPERIMENT_PROTOCOL` — 7 mutation strategies the agent cycles through
- `EVALUATION_CRITERIA` — scoring rubric (click-through likelihood + clarity)
- `STOPPING_RULES` — convergence detection and iteration cap
- `RULES` — brand voice constraints and truth guardrails
- Step-by-step run instructions

The Hybrid template also includes a `max_cost_usd` cost guard and prompt caching setup so you never wake up to a surprise bill.

---

## Quick start

```bash
# 1. Install autoresearch
pip install autoresearch   # or: git clone https://github.com/karpathy/autoresearch

# 2. Install Ollama (for local model inference)
# https://ollama.ai → Download → then:
ollama pull llama3.1

# 3. Copy a template and edit your RESEARCH_GOAL
cp templates/prompt-optimizer-zero-api-cost.md program.md
# Edit program.md — replace the example copy with yours

# 4. Run
autoresearch program.md

# 5. Results log to experiment_log.jsonl
# Top 5 variants printed at session end
```

That's it. No GPU required for the prompt optimizer templates. Zero API cost on the Zero-API-Cost template.

---

## Get the full 12-template pack

These 2 templates are the free starter. The full Autoresearch Playbook includes 12 ready-to-run `program.md` templates across 4 categories: Zero-API-Cost, Hybrid, GPU Required, and CI/CD Integration.

**Free Starter Kit** (email-gated — 2 templates + 5-page quickstart guide):
<!-- TODO: replace with Gumroad free starter kit URL -->
[Get the free starter kit →](https://gumroad.com/TODO-free-starter-kit-url)

**The Autoresearch Playbook** ($97 — 12 templates + 80-page guide + Model Selection Matrix + Post-June 15 Cost Guide):
<!-- TODO: replace with Gumroad $97 playbook URL -->
[Get the full Playbook →](https://gumroad.com/TODO-playbook-url)

---

## Attribution

Templates inspired by and fully compatible with Andrej Karpathy's open-source autoresearch project (MIT licensed, github.com/karpathy/autoresearch).

> This product is independently created and is not endorsed by or affiliated with Andrej Karpathy.

---

## License

MIT — see [LICENSE](LICENSE). Use these templates freely in personal and commercial projects.
