# Eventum — second-run summary

Problem. Validate receipt extractions before automatic document processing.

Setup. GPT-4.1 mini read receipt images to produce four fields. Jev 1.14.0 and a GPT-4.1 mini validator received the same extracted fields and annotated OCR evidence. Forced-choice token log probabilities with development-only Platt calibration were selected and fitted using only 64 development receipts. Evaluation used 192 test receipts. Retries were excluded.

Headline. At 25% acceptance (48 cases) and 19/192 reserved review slots (9.90%), FAR was 24.84% for Jev and 21.57% for the LLM baseline. FAR means incorrect accepted candidates divided by all incorrect candidates. The paired difference interval was [-4.27, 10.67] percentage points. The paired interval includes zero, so this run supports similar performance at this acceptance rate.

Limitation. Validation evidence uses annotated OCR transcripts, which can be cleaner than a production OCR pipeline.

## Complete measurements

| Metric | Jev 1.14.0 | GPT-4.1 mini |
|---|---:|---:|
| FAR | 24.84% | 21.57% |
| Accepted error rate | 79.17% | 68.75% |
| Acceptance rate | 25.00% | 25.00% |
| Review rate | 9.90% | 9.90% |
| Binary accuracy | 69.79% | 79.69% |
| Binary macro-F1 | 0.5243 | 0.4435 |
| Brier score | 0.2236 | 0.1582 |
| ECE, 10 bins | 0.2298 | 0.0541 |
| p95 successful request, ms | 7282.5201 | 8075.7022 |
| Estimated USD / 1000 validation calls | unknown | 0.2033 |
| Distinct scores | 70.0000 | 88.0000 |

The natural extraction set contains 153 incorrect candidates and 39 correct candidates. Correctness requires all four fields to match gold after uppercase and whitespace normalization. Punctuation and numeric/date formatting differences count as errors. Gold is loaded only by offline evaluators, never included in provider inputs.

The selected baseline prompt is `logprobs_platt`. Development diagnostics and any calibration coefficients are recorded in baseline-frozen.json. OpenAI returned exactly 0 or 100 in 0/192 test cases. The probability extraction method is logprobs_platt. Two 0-100 prompt variants and raw/calibrated forced-choice token probabilities were compared on dev only.

For the log-probability baseline, Y and N are verified single tokens. Equal +100 logit bias restricts output to those two labels, and the binary probability is expit(logprob_Y-logprob_N). The equal bias cancels in that ratio. Logits are clipped to [-10,10]. If the API omits a rare label from its top-20 list, a top-k bound is accepted only when it uniquely determines the clipped feature. Platt calibration uses a positive slope and intercept fitted on dev only. This numerical handling was amended during test inference after truncation was encountered. The calibration was refitted on dev, existing test token probabilities were reprocessed uniformly, and no test outcomes were used for the amendment. Prior configuration and amendment history are retained.

The main curve accepts the top K candidates by descending correctness probability and assigns the next floor(10% × N) candidates at that ranking boundary to human review. Remaining candidates are deferred. This boundary policy was fixed before test validation and replaces the absolute-0.5 uncertainty rule used in v1. Its feasible range ends near 90% acceptance. The companion ranking curve covers 0–100% acceptance with no reserved review slots. Both plot every attainable acceptance count, with deterministic sample-ID tie ordering. No threshold or headline acceptance rate was selected from test labels.

The bootstrap is conditional on fixed observed routing tables and does not reselect review/acceptance quotas within resamples. Latency includes client network and response parsing. Inference windows may be paced and collected at different times, which limits service-speed conclusions. OpenAI billing is estimated at frozen rates of $0.40/M input, $0.10/M cached input and $1.60/M output. Jev cost is unknown if its direct API omits cost_usd. Extraction cost is recorded separately.

V2 uses the same held-out receipt IDs as v1, with newly generated natural extraction candidates and labels. It uses a 64-receipt subset of the original dev split selected by ID hash before inference. No Qwen endpoint was configured, so the VLM extractor is GPT-4.1 mini with high-detail images resized to at most 2048 pixels on the long edge. The extractor and OpenAI validator share a model family. The study covers one public receipt dataset and strict field matching.

Source attribution and CC-BY-4.0 terms are in experiment-data/ATTRIBUTION.md in the project package. The observed source revision was bffe40c26759f3376ec2b3ae9031dbba54cd587c. Image hashes, input hashes, raw scores and checkpoints are retained.
