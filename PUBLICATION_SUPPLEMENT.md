# Publication supplement — second benchmark run

Prepared 2026-11-30 from the archived successful-call checkpoints; no new model calls.

| Measurement | Jev | OpenAI validator |
|---|---:|---:|
| Exact model | `jev-1.14.0` | `gpt-4.1-mini-2025-04-14` |
| Test cases | 192 | 192 |
| Mean client latency, s | 5.831 | 6.298 |
| Median client latency, s | 5.669 | 6.248 |
| p95 client latency, s | 7.283 | 8.076 |
| Estimated USD per validation case | not recorded | 0.000203290 |
| Estimated USD per 1,000 validation cases | not recorded | 0.203290 |
| Total input tokens | 160558 | 96811 |
| Total output tokens | 3840 | 192 |

## Scope and interpretation

Latency is one successful client HTTP request per test candidate, including network and JSON parsing. p95 is nearest rank. Calls were paced in windows with up to eight concurrent requests, in different provider windows; these observations do not establish an intrinsic service-speed advantage. They exclude queue/scheduling waits, development tuning, extraction, retries, human review and local calibration overhead. This is not end-to-end pipeline latency.

OpenAI cost is a usage-derived estimate using rates frozen in the run: $0.40/M uncached input, $0.10/M cached input, $1.60/M output. It is not an invoice reconciliation or a statement of today's prices. It excludes development and extraction spend. Jev omitted usage.cost_usd in all 192 checkpoints; supplied credits do not establish a zero commercial price. Ask Eventum for the applicable direct TypeSafe tariff for this run. Token totals are retained so the cost can be calculated once that tariff is confirmed. No Jev price or cost advantage is claimed.

## Run dates and identities

- First run: November 3–5, 2026, based on November 3 diagnostics and November 5 completion/resume notes. Exact per-request wall-clock times were not saved. Models: jev-1.13.0 and gpt-4.1-mini-2025-04-14.
- Second run: November 18, 2026, as recorded in plan.json, test-frozen-plan.json, runtime.json and completion.json. Exact per-request wall-clock times/timezone were not saved; this is the recorded experiment date.
- Second-run image extractor and baseline validator: gpt-4.1-mini-2025-04-14. Jev validator: jev-1.14.0.
- Results were emailed November 15 (first run) and November 20 (second run); these are delivery dates, not execution dates.

## Headline and limitation

At 25% acceptance and 19/192 reserved review slots (9.90%), FAR was 24.84% for Jev and 21.57% for the baseline. FAR is incorrect accepted / all incorrect candidates. The paired 95% difference interval (Jev minus baseline) is −4.27 to +10.67 percentage points. This run supports similar performance, not an established advantage. Remaining cases were deferred; no retry outcomes were evaluated. Validation used annotated OCR transcripts, potentially cleaner than production OCR. The report retains strict field-matching and numerical-amendment limitations.

## Public-source preparation

Code is packaged with an MIT license. Dataset-derived annotations and snapshots retain separate CC-BY-4.0 attribution. Receipt images are excluded from the public package; the download/preparation script and source revision are included. Gold and labels stay in separate files and are read only by offline evaluation. The full private reproducibility archive retains the processed images. Public repository: https://github.com/AlenKabdislam/eventum-jev-benchmark . The source tree and reproducibility snapshots are distributed as eventum-source.zip.
