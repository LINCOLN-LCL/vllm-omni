# Gepard-1.0 CUDA graph PR artifacts

Companion artifacts for the `[Model] gepard: capture FULL decode CUDA graphs for the AR talker` PR (head `a925643d`, base `85cfe66c`).

- `parity/base/` — offline greedy eager run with the **base commit** talker code (`85cfe66c`)
- `parity/head/` — offline greedy eager run with the **head** talker code (run at `561d348`; the only later change before submission, `a925643d`, is comment-only and does not affect behavior)
- Both runs: 1x RTX 5090, bf16, TRITON_ATTN, greedy (`VLLM_GEPARD_GREEDY=1`), 22050 Hz, same 3 prompts (`texts.json`), eager deploy config
- Result: byte-identical waveforms (md5 over the raw waveform dumps) and identical frame counts 58/44/120 (`stats.json`)
