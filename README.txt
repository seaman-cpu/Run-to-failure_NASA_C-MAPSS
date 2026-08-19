This is the complete notebook structure and pipeline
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