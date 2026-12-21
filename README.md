# SemiSL_Cls_CoMatch

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (learning algorithm; trained model = perception classifier)` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36, fixed 10 % of the train crops labelled |
| Verdict | **pass** - converged, above the supervised-only reference |
| Metric | test top-1 (36 classes) = **0.9113** (reference: chance / trivial baseline = 0.8637) |
| Training loss, first 10 % → last 10 % | 3.57063 → 2.38931 |
| Compute | 0.118 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

CoMatch (Li et al. 2021): FixMatch (tau 0.95) + 64-d embedding head, memory-smoothed pseudo-labels (alpha 0.9, queue 2560), pseudo-label graph (threshold 0.8) supervising the embedding graph (contrastive weight 1, temperature 0.2); 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/semisl.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/semisl.py --model comatch
python - <<'EOF'
import json; print(json.load(open("runs/semi_comatch/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
