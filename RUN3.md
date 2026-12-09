# Run 3 protocol

The final evaluation uses 192 fresh SROIE receipts. Previously used receipt IDs and exact normalized OCR matches were excluded. A 64-bit image difference hash, with a Hamming distance threshold of four, screened against run 2 images and other selected test images.

Both validators receive identical annotated OCR and extracted company, date, and total. Each field gets a separate question. Company excludes registration codes. Dates and final amounts follow the printed format. Address is excluded. The minimum field probability is calibrated per provider using a monotonic Platt fit on the 64 development receipts. Calibration and cohort were frozen before test scoring.

The primary comparison is FAR at 25% matched acceptance with 19 reserved review slots. The planned report includes full curves, a paired bootstrap interval, per-field AUC, sequential client latency, and validation API cost. Annotated OCR is an experiment limitation.

Final test status: in progress.
