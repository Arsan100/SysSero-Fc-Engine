# SysSero-Fc-Engine: HIV-1 Breast Milk Fc Systems Serology
Reproducible ML & `SHAP` pipeline on public breast milk cohort (`ImmPort: SDY3504`, N = 100).
- **Models**: 5-fold `L1-LASSO` (C=0.5, AUROC = 0.704 ± 0.100) & shallow `XGBoost` (max_depth=2, AUROC = 0.647 ± 0.086) with in-fold `StandardScaler`.
- **Validation**: Univariate Spearman |rho| screening & 100-run label-shuffle `permutation_test_score` (Null = 0.491, p = 0.0198).
- **Immunoinformatics**: Spearman (|rho| > 0.6) co-correlation network, TreeSHAP beeswarm & reported gp120 VaxiJen v2.1 scores (not independently verified).
![SHAP Summary Plot](fig_m2_syssero.png)
