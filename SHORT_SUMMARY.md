# Eventum — second-run summary

Problem. Validate receipt extractions before automatic document processing.

Setup. GPT-4.1 mini read receipt images to produce four fields. Jev 1.14.0 and a GPT-4.1 mini validator received the same extracted fields and annotated OCR evidence. Forced-choice token log probabilities with development-only Platt calibration were selected and fitted using only 64 development receipts. Evaluation used 192 test receipts. Retries were excluded.

Headline. At 25% acceptance (48 cases) and 19/192 reserved review slots (9.90%), FAR was 24.84% for Jev and 21.57% for the LLM baseline. FAR means incorrect accepted candidates divided by all incorrect candidates. The paired difference interval was [-4.27, 10.67] percentage points. The paired interval includes zero, so this run supports similar performance at this acceptance rate.

Limitation. Validation evidence uses annotated OCR transcripts, which can be cleaner than a production OCR pipeline.
