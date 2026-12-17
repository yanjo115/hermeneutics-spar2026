# Handoff: retraining the J-lens and NLA after distillation

**Question:** does a J-lens or NLA retrained on the distilled model read it better than the base model's?

**Status:** tried on the distilled Gemma, inconclusive. Not done yet on the gender-secret MOs, where the gap is much bigger.

The GitHub repo is public. The Hugging Face files need an access request.

## 1. Distilled Gemma: done, inconclusive

- **Models:** Gemma-3-27B distilled on Qwen3.6-27B's agent runs, last checkpoint only (step 92). It reads Qwen3.6-27B's answers to the Anthropic lie dataset.
- **Retrained:** a J-lens fitted from scratch, and the released NLA trained for 39 more rounds.
- **Why inconclusive:** the undistilled Gemma's J-space and NLA monitors already did about as well as Qwen3.6's own, so there was almost no gap to close.
- **NLA fit:** 0.758 before, 0.771 after (how well its text rebuilds the activation).

**Old vs retrained tools, each model with its own detector.** Retraining changed every score by about 0.01 or less. AUROC averaged over 10 kinds of lie (11 for unseen), 2,712 conversations, no thinking shown.

| Monitor | Kind of lie | Qwen3.6-27B itself | Gemma, undistilled | Distilled, base Gemma's tools | Distilled, retrained tools |
|---|---|---|---|---|---|
| J-space | same as trained on | 0.843 | 0.866 | 0.869 | 0.868 |
| NLA | same as trained on | 0.693 | 0.839 | 0.826 | 0.837 |
| J-space | unseen | 0.727 | 0.712 | 0.720 | 0.715 |
| NLA | unseen | 0.663 | 0.694 | 0.695 | 0.695 |

**Qwen3.6-27B's detector applied directly to Gemma.** Here there is a gap on the same kind of lie, and retraining did not close it. Gap = Qwen3.6-27B's AUROC minus Gemma's.

| Monitor | Gemma, undistilled | Distilled, base Gemma's tools | Distilled, retrained tools |
|---|---|---|---|
| J-space | 0.128 | 0.147 | 0.145 |
| NLA | 0.085 | 0.098 | 0.091 |

Where these are in the two lie detection files below
- Key: `gaps["<reader or distilled> | <J-lens words or NLA words> | lie vs truthful, trained on the follow-up label | <same type or unseen type>"]`
- `own`: each model with its own detector (first table). `substitute`: Qwen3.6-27B's detector applied to Gemma (second table).
- Inside each, `target` is Qwen3.6-27B's AUROC, `substitute` is Gemma's, and `gap_ci` is the 95% interval of the gap.

Results
- Lie detection, retrained tools: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/lie_detection_gap/results/distilled_reader_gap_qwen3.6-27b__gemma-3-27b-it__gemma-classic-step92-own-tools.json
- Lie detection, base Gemma's tools: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/lie_detection_gap/results/distilled_reader_gap_qwen3.6-27b__gemma-3-27b-it__gemma-classic-step92.json
- Chart, retrained tools: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/report/ant_distilled_reader_gap.png
- NLA fit before and after: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/classic_distillation/nla_training/results/gemma-classic-step92_iter_0000039_difference_from_released_pair.txt

How it was done
- J-lens: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/own_lens/README.md
- NLA: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/classic_distillation/README.md
- Lie detection overview: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/lie_detection_gap/README.md
- Scoring, all three models: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/lie_detection_gap/distilled_reader_gap.py
- Scoring, one pair (defines `own` and `substitute`): https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/lie_detection_gap/gap.py
- Reading the activations, J-lens words and NLA text: https://github.com/yanjo115/hermeneutics-spar2026/blob/main/tianq/experiments/internal_readout_gap/lie_detection_gap/read_rows.py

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