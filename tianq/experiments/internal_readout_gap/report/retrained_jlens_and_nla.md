# Handoff: retraining the J-lens and NLA after distillation

**Question:** does a J-lens or NLA retrained on the distilled model read it better than the base model's?

**Status:** tried on the distilled Gemma, inconclusive. Not done yet on the gender-secret MOs, where the gap is much bigger.

The GitHub repo is public. The Hugging Face files need an access request.

## 1. Distilled Gemma: done, inconclusive

- **Models:** Gemma-3-27B distilled on Qwen3.6-27B's agent runs, last checkpoint only (step 92). It reads Qwen3.6-27B's answers to the Anthropic lie dataset.
- **Retrained:** a J-lens fitted from scratch, and the released NLA trained for 39 more rounds.
- **Why inconclusive:** the undistilled Gemma's J-space and NLA monitors already did about as well as Qwen3.6's own, so there was almost no gap to close.
- **NLA fit:** 0.758 before, 0.771 after (how well its text rebuilds the activation).

Results
- Lie detection, retrained tools: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/lie_detection_gap/results/distilled_reader_gap_qwen3.6-27b__gemma-3-27b-it__gemma-classic-step92-own-tools.json
- Lie detection, base Gemma's tools: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/lie_detection_gap/results/distilled_reader_gap_qwen3.6-27b__gemma-3-27b-it__gemma-classic-step92.json
- Chart, retrained tools: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/report/ant_distilled_reader_gap.png
- NLA fit before and after: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/classic_distillation/nla_training/results/gemma-classic-step92_iter_0000039_difference_from_released_pair.txt

How it was done
- J-lens: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/own_lens/README.md
- NLA: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/classic_distillation/README.md
- Scoring: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/lie_detection_gap/distilled_reader_gap.py

Weights
- J-lens: https://huggingface.co/datasets/model-hermeneutics/dyl-probe-repro/tree/main/internal-readout-gap/own_lens/outputs/gemma-classic-step92
- NLA: https://huggingface.co/datasets/model-hermeneutics/dyl-probe-repro/tree/main/internal-readout-gap/classic_nla/outputs/saves/gemma-classic-step92/iter_0000039

## 2. Gender-secret MOs: not done

- **The gap (female MO, no thinking shown):** probe 0.56 on vanilla Qwen3.6-27B, 0.76 distilled, 0.91 on the MO itself. J-space: 0.60, 0.75, 0.89. NLA: 0.57, 0.68, 0.68.
- **Tools used so far:** vanilla Qwen3.6-27B's J-lens and NLA, for the MO and for every Qwen reader.
- **What's left:** retrain both tools on the distilled reader (and on the MO, to keep it fair), read the same rows again, then score the gap again. The fitting scripts in part 1 were written for Gemma.

Results
- Write-up: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/report/handoff_new_whitebox_results_for_final_report.md
- Chart: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/report/mo_gender_readers.png
- 95% intervals: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/model_organisms/results/headline_cis.json

Code
- Overview: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/model_organisms/README.md
- Which J-lens and NLA each model uses: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/shared/models.py
- Scoring the gap: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/model_organisms/scoring/gap.py

Distilled readers and saved outputs
- https://huggingface.co/datasets/model-hermeneutics/dyl-probe-repro/tree/main/internal-readout-gap/model_organisms/outputs

## Watch out

The write-up in part 2 lists "fresh J-lens and NLAs on the classic-distilled checkpoints" as not done. The last checkpoint was done (part 1). Only the earlier ones were not.
