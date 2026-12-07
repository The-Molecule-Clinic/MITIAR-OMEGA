# MITIAR-OMEGA

**CPU-only adaptive control when the system dynamics change.**

MITIAR-OMEGA is an experimental model-predictive controller. It learns a compact dynamics model from observations while planning actions with the cross-entropy method (CEM). The question: **can the same controller recover after a change in dynamics without retraining offline?**

This repository is a public engineering case study, not a software release.

## MuJoCo cart-pole experiment

Two controller configurations started from the same model checkpoint, used the same planner settings and random seed (987), and ran five episodes of `cartpole/swingup`. One updated its model online and used a drift response; the other kept its model weights frozen. At episode 3, both saw the same change: pole mass doubled from 0.10 to 0.20 kg, hinge friction increased by 0.05 N·m, and a 1.5 N lateral force was applied to the pole at each step.

| Episode | Condition | Adaptive reward ↑ | Frozen reward ↑ | Adaptive prediction RMSE ↓ | Frozen prediction RMSE ↓ |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 | Nominal | 643.18 | 640.11 | 0.00155 | 0.00302 |
| 2 | Nominal | 587.90 | 653.07 | 0.00221 | 0.00214 |
| 3 | Changed dynamics | 380.61 | 342.32 | 0.01049 | 0.04009 |
| 4 | Changed dynamics | 690.95 | 354.98 | 0.00555 | 0.03952 |
| 5 | Changed dynamics | 743.01 | 346.13 | 0.00289 | 0.04417 |
| **Mean, episodes 3–5** | **Changed dynamics** | **604.86** | **347.81** | — | — |

In this recorded project run, the adaptive configuration earned **73.9% more cumulative reward per episode on average after the change** than the frozen configuration. It did not outperform the frozen configuration on both nominal episodes. RMSE measures one-step prediction error along each controller's own trajectory, not on a shared held-out dataset.

**Recorded setup:** Apple Silicon CPU; Python 3.12, dm-control 1.0.53, MuJoCo 4.1.0 and NumPy 2.5.5. Higher cumulative task reward and lower prediction RMSE are better under this protocol.

## What is and is not established

- This is one simulation run, one seed and one combined disturbance. It is not hardware validation or a claim of superiority over other adaptive controllers.
- The comparison changes online updating and drift response together; it does not isolate the contribution of drift detection. The next useful experiment is a multi-seed comparison that also includes online updates with drift response disabled.
- The controller implementation and model checkpoints are not distributed here. The protocol and results are available for review; this repository alone cannot reproduce the run.

## Collaboration

For a written discussion about a scoped simulation pilot or the evaluation protocol, [open an issue](https://github.com/The-Molecule-Clinic/MITIAR-OMEGA/issues/new) with a non-confidential description of the system, the expected disturbances and your success metric.
