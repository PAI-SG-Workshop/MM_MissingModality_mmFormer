# MM_MissingModality_mmFormer

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | supervised |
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
| Data | KITTI object RGB + projected LiDAR depth, presence of Car / Pedestrian / Cyclist |
| Verdict | **pass** - converged, above the reference |
| Metric | mean test mAP (RGB-D, RGB only, depth only) = **0.8454** (reference: chance / trivial baseline = 0.6814) |
| Training loss, first 10 % → last 10 % | 0.3146 → 0.03235 |
| Compute | 0.018 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

mmFormer (Zhang et al. 2022): modality-specific conv encoders + intra-modal transformers, inter-modal transformer over the tokens of the present modalities (attention mask), random missing subsets in training. Workshop: classification head instead of the segmentation decoder; 3000 train / 1000 test frames, presence [0.8880000114440918, 0.23399999737739563, 0.1550000011920929]; per condition [0.893, 0.878, 0.765], reference [0.89, 0.702, 0.452]; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/mm.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/mm.py --model mmformer
python - <<'EOF'
import json; print(json.load(open("runs/mm_mmformer/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
