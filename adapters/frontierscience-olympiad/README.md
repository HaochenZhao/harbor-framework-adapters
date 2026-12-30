# FrontierScience-Olympiad — paired results

All 100 questions × 3 trials per arm. Original is the local Inspect adaptation, not the paper's reported score. Accuracy in these files is a fraction (0–1). Inspect: 0.77, 0.77, 0.77. Harbor: 0.75, 0.80, 0.74. Agreement: 274/300. The 10-question pilot is excluded. The full runs were staggered and overlapped after a first-pair health check.

`original_parity` and `harbor_parity` contain allowlisted per-task receipts. `results_collection` mirrors them for comparison and lists paired differences. Harbor trial 1 includes a verifier-confirmed zero after an output limit; it was not excluded. `oracle` includes both controls (100/100 and 0/100). Source: https://huggingface.co/datasets/openai/frontierscience . Do not train on benchmark data. No raw transcripts, endpoints, credential material or prompts are included. See the adapter's PARITY.md for reproduction instructions.

## Full parity cost

The six runs covered 600 trials and 1,467 successful solver HTTP responses. The 32 H20 GPUs were allocated for 2,322 seconds (20.64 GPU-hours), including 2,261 seconds of inference (20.10 GPU-hours). This measures allocation time, not GPU utilization. The estimated compute and grading cost is 20.64 times the hourly rate per H20 plus judge charges. Neither rate nor the billed total was available, so USD cost remains unknown. Setup, the pilot and controls are excluded.
