This is the complete notebook structure and pipeline for the Basic experiment (#1)

# 1. Imports

# 2. Load Dataset

# 3. Understand Dataset Structure

# 4. Explore Engines and Cycles

# 5. Calculate RUL

# 6. Verify RUL Calculation

# 7. Explore Sensor Behaviour

# 8. Identify Constant / Near-Constant Sensors

# 9. Feature Selection

# 10. Create X and y

# 11. Train/Test Split

# 12. Linear Regression

# 13. Linear Regression Evaluation

# 14. Random Forest Regression

# 15. Random Forest Evaluation

# 16. Compare Models

# 17. Actual vs Predicted Plots

# 18. Feature Importance

# 19. Conclusions

IMPORTANT NOTES
1. After loading data I realised that; 
Each row represents one engine at one operating cycle with 3 opeartional settings and 21 sensor measurements

2. To calculate the RUL for each engine, I get final recorded cycle and subtract the current cycle from it.

3. In feature selection, sensors with zero or near zero variation (std =0) provide little to no predictive information, so I removed them.

4. When training, the models learn a relationship(linear, parabola,curve) between sensor measurements and RUL using the training data.

5. During the testing phase, the model receives sensor measurements from unseen rows and estimates RUL.

6. During Evaluation, MAE tells me the average absolute number of cycles my predictions are from the actual RUL

7. Again during Evaluation, RMSE penalises penalises prediction errors more strongly than MAE.

8. During model comparison, I can conclude that the model with the lower MAE/RMSE performed better on the held-out data.

Note that these results should be interpreted as:
"Performance under a random row-level split."
Not:
"Performance when predicting RUL for previously unseen engines."
Those are different experiments.



I RAN INTO SOME ISSUES DURING THIS PROJECT SO I ENDED UP EXECUTING IT IN A 5-LEVEL EXPERIMENT STRUCTURE TO KEEP IMPROVING IT.

NASA C-MAPSS RUL ESTIMATION — EXPERIMENT LOG
Objective
Build and progressively improve a Remaining Useful Life (RUL) estimator using NASA's C-MAPSS turbofan run-to-failure dataset. The experiments were designed not only to improve prediction accuracy, but to understand data leakage, model selection, validation strategy, and feature engineering.


Experiment 1 — Baseline Regression
What we did: Trained Linear Regression and Random Forest Regressor using selected informative sensor features.
Why: Establish a simple performance baseline and compare a linear model against a nonlinear ensemble model.
Result: Random Forest performed better, showing that the sensor-to-RUL relationship contains nonlinear patterns that Linear Regression cannot fully capture.


Experiment 2 — Random Forest Hyperparameter Tuning
What we did: Used RandomizedSearchCV to search for better Random Forest hyperparameters.
Why: Determine whether the baseline Random Forest was being limited by its default configuration.
Result: Performance changed only slightly, showing that model tuning alone was less important than how the data was represented and validated.


Experiment 3 — Engine-Level Splitting
What we did: Replaced random row-level splitting with GroupKFold, keeping all observations from each engine in only one fold.
Why: Prevent the model from seeing observations from the same engine during both training and testing. This provides a more realistic test of generalization to previously unseen engines.

Result:
Linear Regression — MAE: 30.11, RMSE: 38.13
Random Forest — MAE: 26.01, RMSE: 35.57
Random Forest remained the better model.


Experiment 4 — Temporal Feature Engineering
What we did: Added engine cycle, change-from-initial-value (delta) and 5-cycle rolling mean (rmean) features.
Why: A machine's current sensor value alone may not reveal its degradation state. Temporal features give the model information about how the machine is changing over time.

Initial result: MAE dropped dramatically to 2.78 cycles.
Investigation: We discovered that cycle_norm = cycle / max_cycle was using max_cycle, which is only known after the engine eventually fails. This was future-information leakage.
Action: Removed cycle_norm and reran the experiment using only information available at prediction time.


Experiment 5 — Causal Temporal Features
What we did: Repeated the engine-level GroupKFold experiment using only legitimate current/past information: sensor readings, cycle, degradation-from-initial-state, and past/current 5-cycle rolling means.
Why: Measure the true contribution of temporal feature engineering without future information contaminating the experiment.

Result:
Baseline — MAE: 30.68 ± 1.14, RMSE: 43.30 ± 1.55
Augmented — MAE: ≈23.38, RMSE: 35.41 ± 2.87
MAE improvement: 23.79%
RMSE improvement: 18.23%


Key Finding
The experiments showed that better feature representation and proper validation mattered more than hyperparameter tuning alone. Temporal degradation features provided a substantial, legitimate improvement, while the leakage investigation demonstrated why a highly accurate model is meaningless if it uses information unavailable at prediction time.
