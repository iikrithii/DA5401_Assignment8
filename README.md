# DA5401 A8: Ensemble Learning for Complex Regression Modeling
### Bike Rental Demand Forecasting

* **Name:** Krithi Shailya
* **Roll Number:** DA25S009

---

### Overview

This assignment applies and compares three primary ensemble techniques (**Bagging, Boosting, and Stacking**) to solve a complex, time-series-based **regression** problem. The task is to act as a data scientist for a city's bike-sharing program and build a model to accurately forecast the total hourly count of rented bikes (`cnt`).

A critical aspect of this implementation is the use of a **chronological train-test split**, which correctly simulates forecasting the future and avoids data leakage. The primary goal is to minimize the prediction error (Root Mean Squared Error (RMSE)) by diagnosing the bias vs variance trade-off and applying the correct ensemble strategy, including hyperparameter tuning.

The study compares the following models:
* Decision Tree Regressor (Baseline)
* Linear Model
* Bagging Ensemble
* Gradient Boost Model 

---

### Folder Structure & Essential Files

For a complete evaluation of this submission, the following files must be present in the root directory:
```
├── Assignment8.ipynb 
├── hour.csv 
```

* **Assignment\_8.ipynb:** This is the main Jupyter Notebook containing all Python code, visualizations, and detailed markdown explanations for the entire study.
* **hour.csv:** The hourly data file for the Bike Sharing Demand Dataset, required to run the notebook.

---

### ⚙️ How to Run the Code

1.  **Prerequisites:** Ensure you have a Python environment with the following libraries installed. You can install them using `pip`:
    ```bash
    pip install pandas numpy scikit-learn seaborn matplotlib jupyterlab
    ```

2.  **Execution:**
    * Place the `hour.csv` dataset file in the same folder as the `Assignment_8.ipynb` notebook.
    * Launch a Jupyter environment (e.g., Jupyter Lab, Jupyter Notebook).
    * Open `Assignment_8.ipynb`.
    * Run all the cells sequentially from top to bottom. The `random_state` has been set to 42 where necessary to ensure reproducible results.

---

### Summary of Findings & Key Insights

* **Critical Insight: Chronological Split:** Using a chronological split (training on the "past," testing on the "future") was essential. It provided realistic, honest error scores and correctly revealed the models' true performance.

* **Best Model:** The **Tuned Gradient Boost Model** was the undisputed winner, achieving the lowest Test Root Mean Squared Error (RMSE) of This was a significant improvement** over the baseline.

* **The Power of Tuning:** The final tuning step was critical. The *default* Gradient Boosting model was good, but the *tuned* version was better, proving that tuning is essential for optimizing performance.

* **Baseline Analysis:** The **Decision Tree Regressor (depth=6)** was the best baseline. The Linear Model model performed terribly, proving the problem was highly non-linear.

* **The Bias-Variance Story:**
    1.  **Diagnosis:** The baseline Decision Tree Regressor suffered from **high variance (overfitting)**.
    2.  **Bagging (Variance-Fix):** We applied Bagging (a variance-reduction tool). It worked, improving the Root Mean Squared Error (RMSE).
    3.  **Boosting (Bias-Fix):** This showed the main problem was **high bias**. We applied a *default* Gradient Boosting model, which was the correct technique, slashing the Root Mean Squared Error (RMSE)
    4.  **Tuning (Optimization):** This default model, while strong, was overfitting. A final **hyperparameter tuning** step solved this, achieving the winning Root Mean Squared Error (RMSE) and explaining the variance.
    5.  **Stacking:** The Stacking Ensemble in comparison did not beat even the default Boosting model.  

---

### Final Recommendation

* **Recommended Model:** **Tuned Gradient Boost Model**. It is the clear winner, providing the best predictive accuracy by a wide margin. It successfully solved the high-bias nature of the problem and, after tuning, produced an exceptionally accurate model. 


* **Actionable Insight:** This study proves that a multi-step process is critical. We first diagnosed the problem (bias & variance), applied the correct tool (Boosting), and then **optimized that tool (Tuning)** to achieve the final, winning result.
