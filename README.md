# WM_Physics_LNN

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `prediction.world_dynamics` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 3/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | simulated physics / synthetic video generated in code (seed 777) |
| Verdict | **pass** - converged, better than the reference |
| Metric | test acceleration MSE (rad/s^2)^2 = **49.3353** (reference: chance / trivial baseline = 221.2721) |
| Training loss, first 10 % → last 10 % | 2369.56827 → 42.96943 |
| Compute | 0.005 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 3/4 pass |

![training loss](results/curve.png)

## Notes

Lagrangian Neural Networks (Cranmer et al. 2020): MLP L(q, qd) (softplus), accelerations from the Euler-Lagrange equation (Hessian w.r.t. qd solved by autograd); loss = acceleration MSE; 12000 train / 3000 test states; reference = ridge regression on trigonometric features; 5000 max steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b9.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b9.py --model lnn
python - <<'EOF'
import json; print(json.load(open("runs/wmb_lnn/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
