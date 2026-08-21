# Linear-Regression
 In this file you will understand workflow of linear regression .
  Actually how it works 

                            🟢 LINEAR REGRESSION          
                         │
                         ▼
                1️⃣ COLLECT DATA
                  X → Features
                  Y → Target
                         │
                         ▼
                2️⃣ SPLIT DATA
              ┌──────────┴──────────┐
              ▼                     ▼
          Training Data         Test Data
              │
              ▼
        3️⃣ INITIALIZE θ
          θ₀ = intercept
          θ₁ = coefficient
              │
              ▼
        4️⃣ MAKE PREDICTION
          ŷ = θ₀ + θ₁X
              │
              ▼
        5️⃣ CALCULATE ERROR
          Error = ŷ - Y
              │
              ▼
        6️⃣ CALCULATE COST
          MSE / Cost Function
              │
              ▼
        7️⃣ GRADIENT DESCENT
       Find direction of cost
              │
              ▼
        8️⃣ UPDATE θ₀, θ₁
       θ := θ - α × gradient
              │
              ▼
        9️⃣ COST DECREASES?
          ┌───────┴───────┐
          │               │
         NO              YES
          │               │
          ▼               ▼
     Keep updating     Global Minimum
          │               │
          └───────┐       │
                  ▼       ▼
              🔄 LOOP   🎯 STOP
                  │
                  ▼
          BEST θ₀ AND θ₁
                  │
                  ▼
             1️⃣0️⃣ TEST
          X_test → Model
                  │
                  ▼
              Prediction
                  │
                  ▼
           Evaluate Model
                  │
                  ▼
              ✅ FINAL MODEL

Steps 
1. Load the Dataset
First, we load the data that we want to use for prediction.

2. Understand the Data
We check the columns, data types, missing values, and relationship between the input and target.

3. Clean the Data
We handle missing or incorrect values if required.

4. Split the Data
We divide the dataset into:

Training data → used to teach the model
Testing data → used to check the model

5. Train the Model
The model tries to find the best values of θ₀ (intercept) and θ₁ (coefficient).

6. Make Predictions to predict the target value.

7. Calculate Cost
We calculate how different the predictions are from the actual values.

8. Apply Gradient Descent
Gradient Descent finds the direction in which the cost should decrease.

9. Update Parameters
The model updates θ₀ and θ₁ using the learning rate.

10. Repeat 🔄
Prediction → Cost → Gradient → Update
This process continues until the cost reaches its minimum.

11. Test the Model
After training, we give the model unseen test data.

12. Evaluate the Model
We check how well the model performs using suitable regression metrics.

13. Final Prediction 🎯
The trained model can now be used to predict new values.
