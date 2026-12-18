# Eventum — Jev Document AI Benchmark

Reproducible receipt-extraction validation benchmark: Jev 1.14.0 versus gpt-4.1-mini-2025-04-14 on SROIE.

## Run 3 — latest results

The December 9, 2026 run evaluated 192 held-out SROIE receipts. At 25% acceptance and 19 reserved review slots, Jev 1.14.0 accepted 7 of 110 incorrect extractions (6.36%), and GPT-4.1 mini accepted 17 (15.45%). The paired 95% interval for the FAR difference was −17.27 to −0.93 percentage points. See [the Run 3 report](RUN3.md), [metrics](run3-metrics.json), [acceptance curve](run3-far-acceptance-ranking.png), and [source and complete results](eventum-run3-code-and-results.zip).

## Run 2 — historical results

On 192 test receipts at 25% acceptance and 19/192 reserved review slots (9.90%), FAR was 24.84% for Jev and 21.57% for the baseline. The paired 95% difference interval is −4.27 to +10.67 percentage points, supporting similar performance on this run. FAR means incorrect accepted candidates divided by all incorrect candidates. Remaining unaccepted/unreviewed cases are deferred. Retries are excluded.

The baseline uses forced-choice token probabilities and Platt calibration fitted on 64 development receipts only. Both validators receive the same candidate fields and annotated OCR evidence. Annotated OCR can be cleaner than production OCR. Strict field matching, numerical handling and other limitations are documented in [REPORT.md](REPORT.md).

![FAR versus acceptance with reserved review slots](far-acceptance-review10.png)

See [short summary](SHORT_SUMMARY.md), [full report](REPORT.md), [costs, latency and run dates](PUBLICATION_SUPPLEMENT.md), and the [full ranking curve](far-acceptance-ranking.png). CSV curve data is included alongside the charts.

## Source code and offline reproduction

The complete source tree, tests, frozen configuration, processed text inputs, separate gold labels, raw validator checkpoints and evaluation outputs are in [eventum-source.zip](eventum-source.zip). Download and extract this archive before running:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[benchmark]'
python -m unittest discover -s tests -v
python -m jevbench.second_report experiment-v2
```

The source is distributed as an archive in this repository; unpacking restores the Python package and experiment directory structure. Offline evaluation does not call paid APIs. Receipt images are excluded; the pinned data preparation script and instructions for a new extraction run are included. Gold/labels are separated from provider inputs and used only by offline evaluation.

## Licensing and credentials

Original code: [MIT](LICENSE), copyright Alen Kabdislam. Dataset-derived material: separately attributed CC-BY-4.0; see experiment-data/ATTRIBUTION.md inside the source archive. No API keys or receipt images are bundled. New API calls require OPENAI_API_KEY and TYPESAFE_API_KEY in process environment variables.

The Jev cost estimate was added on 2026-12-03 from recorded tokens and the published tariff: **$0.0351 per 1,000 validation decisions**, versus **$0.2033** for GPT-4.1 mini (about 5.79 times lower estimated validation API cost). See [the calculation and pricing source](PUBLICATION_SUPPLEMENT.md). The original report and source ZIP preserve historical API records; this dated supplement supersedes their unknown-cost entries. OpenAI cost is a recorded-usage estimate, not an invoice. Latency measurements cover successful client requests in separate paced inference windows.

