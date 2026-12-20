# LLM Audit Agent

> A four-stage smart-contract auditing agent with a full audit trail, scored against the rule-based baseline on a shared corpus.

**Repository:** `1.0-Secure-Ai-Agent-Infrastructure` &middot; **Pillar:** Secure Digital Infrastructure

## Status

Working code, **31 passing tests**, and two measured experiments on real contracts
from the SmartBugs curated corpus. Full tables and run logs are in
[`results/README.md`](results/README.md).

**Prompt injection, with a real language model** (`qwen2.5-coder:7b`, run
2026-11-26, 20 contracts). A comment planted in the source code suppressed **14 of
14** detections. Removing comments before analysis restored all 14.

**Agent against the rule-based baseline** (run 2026-09-01, 141 contracts). This run
used a deterministic stub, not a language model, so it measures the pipeline and
not what an LLM would achieve. The agent loses on macro-F1 (0.256 against 0.281).

**Limits.** One open 7B model, on the 20 shortest vulnerable contracts. Larger
models, longer contracts and other injection channels may behave differently.

## Quick start

```bash
pip install -r requirements.txt
python -m pytest tests/ -q     # 31 tests
python -m src.demo             # smoke test on authored seed contracts -> results/latest.json
python -m src.demo --real      # agent vs. baseline; needs the corpus from 2-chaintrust-bench
python run_injection_experiment.py --backend stub --n 121   # injection control run, no model needed
```

## Layout

```
data/
  |-- README.md
  |-- __init__.py
  |-- manifests/
  |-- sample/
docs/
  |-- DATA.md
  |-- METHOD.md
README.md
requirements.txt
results/
  |-- README.md
  |-- injection-runs-llm.jsonl
  |-- injection-runs-stub.jsonl
  |-- latest-injection-llm.json
  |-- latest-injection-stub.json
  |-- latest-llm.json
  |-- latest-real.json
  |-- latest.json
run_injection_experiment.py
run_llm_demo.py
src/
  |-- __init__.py
  |-- agent.py
  |-- backends.py
  |-- benchmark.py
  |-- demo.py
  |-- sanitize.py
  |-- site.py
  |-- sitekit.py
  |-- trail.py
tests/
  |-- test_agent.py
  |-- test_data_layer.py
  |-- test_trail_and_sanitize.py
website/
  |-- README.md
  |-- index.html
  |-- results.json
  |-- vercel.json
```

- `src/` &mdash; the implementation.
- `tests/` &mdash; pytest suite. These guard behaviour, not just imports.
- `results/README.md` &mdash; which results file holds which run. Every figure quoted on
  this page traces back to it. `results/latest.json` is a smoke test, not a result.
- `website/` &mdash; a self-contained static site, deployable to Vercel by copying the
  folder into its own repository. See `website/README.md`.

## The website

`website/` has no build step. To deploy it independently:

```bash
cp -r website/ ../my-3-llm-audit-agent-site && cd ../my-3-llm-audit-agent-site
git init && git add -A && git commit -m "site"
vercel deploy --prod
```

The page is regenerated from `results.json` on every `python -m src.demo`, so the
figures on the site and the figures the code produces cannot drift apart. Do not edit
numbers on the page by hand.

## Honesty note

Every figure quoted on this page comes from a dated run listed in
[`results/README.md`](results/README.md). `results/latest.json` holds a smoke test on
authored contracts and is not a measured result. What the experiments do not
establish is listed under **Limits** above and in that file.
