# Error-Weighted Ensemble SINDy for Induction Machine Current Dynamics

Official code and data repository for the manuscript:

> **Robust Data-Driven Identification of Induction Machine Current Dynamics Based on Error-Weighted Ensemble SINDy**  
> Zifeng Gong, Baoqiang Du, Guofeng Yuan\*, Philip Desenfans, Davy Pissoort, Hans Hallez, and Dries Vanoost  
> (\*Corresponding author: `ygf@ncut.edu.cn`)

## Release Status

**Coming soon — Full release upon manuscript acceptance.**

This manuscript is currently under peer review. The complete reproducibility package will be made publicly available in this repository immediately upon acceptance of the paper.

## Planned Release Contents

Upon publication, this repository will provide:

1. **Full Identification & Evaluation Pipeline (Python)**
   - Signal preprocessing (zero-phase Butterworth filtering, M/T speed estimation, and trapezoidal stator-flux reconstruction).
   - Optimiser hyperparameter grid search and Pareto evaluation (STRidge, SR3, LASSO, FROLS, and SSR).
   - Error-weighted E-SINDy training with fixed random seeds for bootstrap data resampling, stochastic library omission, and validation-trajectory stability screening.
   - Complete 16-configuration factorial ablation study (50 repetitions per condition) and eight-model benchmark (A1, M1–M7, and Proposed E-SINDy) across 45 perturbed conditions and three 90.09-s free-running long-horizon tests.
2. **Hyperparameter Configurations & Frozen Models**
   - Configuration files specifying all search grids, selected hyperparameters, and the frozen identified models used to generate every table and figure.
3. **Preprocessed Experimental Datasets**
   - All eight experimental recordings acquired on the 11-kW induction machine test bench (1500/1200/900/600 r/min start-ups, 35 N·m load step, and three 90.09-s variable-speed, constant-speed, and load-varying records).

## Contact

For inquiries regarding this work, please contact the corresponding author at `ygf@ncut.edu.cn` or the first author at `zifeng.gong@ncut.edu.cn`.
