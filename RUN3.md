# Run 3 protocol


The final evaluation uses 192 fresh SROIE receipts. Previously used receipt IDs and exact normalized OCR matches were excluded. A 64-bit image difference hash, with a Hamming distance threshold of four, screened against run 2 images and other selected test images.


Both validators receive identical annotated OCR and extracted company, date, and total. Each field gets a separate question. Company excludes registration codes. Dates and final amounts follow the printed format. Address is excluded. The minimum field probability is calibrated per provider using a monotonic Platt fit on the 64 development receipts. Calibration and cohort were frozen before test scoring.


The primary comparison is FAR at 25% matched acceptance with 19 reserved review slots. The planned report includes full curves, a paired bootstrap interval, per-field AUC, sequential client latency, and validation API cost. Annotated OCR is an experiment limitation.


Final test status: complete.



## Results

Both validators completed all 192 cases. The OpenAI snapshot was `gpt-4.1-mini-2025-04-14`. At 25% acceptance (48/192) and 19 reserved review slots (9.90%), 110 receipts had at least one incorrect field.

| Metric | Jev 1.14.0 | GPT-4.1 mini |
|---|---:|---:|
| Incorrect cases accepted | 7 | 17 |
| FAR (incorrect accepted / all incorrect) | 6.36% | 15.45% |
| Incorrect share among accepted | 14.58% | 35.42% |
| Company AUROC | 0.991 | 0.697 |
| Date AUROC | 0.987 | 1.000 |
| Total AUROC | 0.770 | 0.652 |
| Mean client latency | 4.18 s | 5.15 s |
| p95 client latency | 5.83 s | 6.82 s |
| Estimated API cost per 1,000 validations | $0.03497 | $0.24250 |

The paired FAR difference (Jev minus GPT-4.1 mini) was −9.09 percentage points, with a 95% percentile interval of [−17.27, −0.93] points from 5,000 paired bootstrap resamples conditional on the observed routing decisions. Quotas were not reselected in each resample. Cost covers validation requests only. Latencies include networking and response parsing and were measured in separate sequential provider windows with resumptions.

Run 3 changed the receipt cohort and evaluated fields compared with run 2. The change in FAR between runs cannot be attributed to prompt wording alone.
