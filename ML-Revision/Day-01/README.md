# Day 02 – Linear Regression

## Topics Covered
1. What is Linear Regression?
2. Simple Linear Regression
3. Multiple Linear Regression
4. Hypothesis Function
5. Cost Function (Mean Squared Error)
6. Gradient Descent
7. Learning Rate
8. Overfitting vs Underfitting in Regression

---

## 1. What is Linear Regression?

**Definition:** Linear Regression is a Supervised Machine Learning algorithm used to predict continuous numerical values by finding the relationship between independent variables (inputs) and a dependent variable (output).

It finds the best-fitting straight line through the given data points.

**Real-Life Examples:**
- Predicting house prices based on area.
- Predicting salary based on years of experience.
- Predicting sales based on advertising expenditure.
- Predicting temperature using historical data.

**Important Terms:**
- Independent Variable (X): Input feature.
- Dependent Variable (Y): Output we want to predict.
- Regression Line: Best-fitting line through the data points.

### Graph: Linear Regression

```mermaid
xychart-beta
    title "Study Hours vs Marks"
    x-axis "Study Hours" [1, 2, 3, 4, 5]
    y-axis "Marks" 0 --> 60
    line [20, 30, 40, 50, 60]
```

---

## 2. Simple Linear Regression

**Definition:** Simple Linear Regression predicts an output using only one independent variable.

**Formula:**

$$
y = mx+c
$$

Where:
- y = Predicted output.
- x = Input variable.
- m = Slope of the line.
- c = Intercept.

**Real-Life Example:**

Predicting student marks based on study hours.

| Study Hours (X) | Marks (Y) |
|---|---|
| 1 | 20 |
| 2 | 30 |
| 3 | 40 |
| 4 | 50 |

The relationship is:

$$
y = 10x+10
$$

If a student studies for 5 hours:

$$
y = 10(5)+10 = 60
$$

**Predicted Marks = 60**

---

## 3. Multiple Linear Regression

**Definition:** Multiple Linear Regression predicts an output using two or more independent variables.

**Formula:**

$$
y=b_0+b_1x_1+b_2x_2+\cdots+b_nx_n
$$

Where:
- b0 = Intercept.
- b1, b2, ..., bn = Coefficients.
- x1, x2, ..., xn = Independent variables.
- y = Predicted output.

**Real-Life Example: House Price Prediction**

House prices may depend on:
- x1 = Area of the house.
- x2 = Number of bedrooms.
- x3 = Number of bathrooms.
- x4 = Location score.

The model considers all these features to predict the house price.

### Simple vs Multiple Linear Regression

| Simple Regression | Multiple Regression |
|---|---|
| One input variable | Two or more input variables |
| Straight line | Plane or hyperplane |
| Example: Salary vs Experience | Salary vs Experience, Education and Skills |

---

## 4. Hypothesis Function

**Definition:** A Hypothesis Function is a mathematical equation used by a Machine Learning model to make predictions based on input features.

In simple words, it represents what the model thinks the output should be for a given input.

**Formula:**

$$
h_\\theta(x)=\\theta_0+\\theta_1x
$$

Where:
- hθ(x) = Predicted output.
- θ0 = Bias or intercept.
- θ1 = Weight or slope.
- x = Input feature.

**Real-Life Example:**

Predicting salary based on years of experience.

$$
h_\\theta(x)=20000+5000x
$$

For 3 years of experience:

$$
h_\\theta(3)=20000+5000(3)
$$

$$
=35000
$$

**Predicted Salary = ₹35,000**

The model learns the best values of weights and bias during training.

---

## 5. Cost Function (Mean Squared Error)

**Definition:** A Cost Function measures how far the model's predictions are from the actual values.

Mean Squared Error (MSE) is commonly used in Linear Regression to calculate prediction error.

**Formula:**

$$
MSE=\\frac{1}{n}\\sum_{i=1}^{n}(y_i-\\hat y_i)^2
$$

Where:
- n = Total number of data points.
- yi = Actual value.
- ŷi = Predicted value.

**Real-Life Example:**

Suppose a model predicts house prices:

| Actual Price | Predicted Price | Error |
|---|---|---|
| 10 lakh | 12 lakh | -2 lakh |
| 20 lakh | 18 lakh | 2 lakh |
| 30 lakh | 28 lakh | 2 lakh |

$$
MSE=\\frac{(-2)^2+(2)^2+(2)^2}{3}
$$

$$
MSE=\\frac{12}{3}=4
$$

**MSE = 4 (lakh²)**

**Important Points:**
- Lower MSE indicates smaller prediction errors.
- Higher MSE indicates larger prediction errors.
- Squaring prevents positive and negative errors from cancelling.
- Large errors are penalized more heavily.

---

## 6. Gradient Descent

**Definition:** Gradient Descent is an optimization algorithm used to minimize the cost function by continuously updating model weights and bias.

It helps the model find the best-fitting line by reducing prediction errors step by step.

### Working Steps

1. Initialize weights and bias with some values.
2. Calculate predictions using the hypothesis function.
3. Calculate the cost using MSE.
4. Calculate gradients (derivatives) of the cost function.
5. Update weights and bias.
6. Repeat until the cost becomes sufficiently small or the maximum iterations are reached.

### Weight Update Formula

$$
w=w-\\alpha\\frac{\\partial J}{\\partial w}
$$

### Bias Update Formula

$$
b=b-\\alpha\\frac{\\partial J}{\\partial b}
$$

Where:
- w = Weight.
- b = Bias.
- α = Learning Rate.
- J = Cost Function.

**Real-Life Example:**

Imagine standing on a mountain and trying to reach the lowest point in a valley.

- Check which direction goes downhill.
- Take a step in that direction.
- Repeat until reaching a low point.

This is similar to Gradient Descent, which tries to minimize the cost function.

### Gradient Descent Visualization

```mermaid
flowchart TD
    A["Initialize Weights and Bias"] --> B["Make Predictions"]
    B --> C["Calculate MSE Cost"]
    C --> D["Calculate Gradients"]
    D --> E["Update Weights and Bias"]
    E --> F{"Converged?"}
    F -->|No| B
    F -->|Yes| G["Trained Model"]
```

---

## 7. Learning Rate

**Definition:** Learning Rate is a hyperparameter that determines how big a step Gradient Descent takes while updating weights and bias.

It is represented by:

$$
\\alpha
$$

### Effect of Learning Rate

| Learning Rate | Effect |
|---|---|
| Very Small | Training becomes very slow. |
| Appropriate | Cost decreases steadily. |
| Very Large | May overshoot the minimum and fail to converge. |

**Real-Life Example:**

Imagine walking down a staircase:

- Small learning rate: Taking very small steps; reaching the bottom takes longer.
- Appropriate learning rate: Taking comfortable steps towards the bottom.
- Large learning rate: Taking huge jumps and possibly missing the bottom.

**Important:** Choosing an appropriate learning rate is essential for stable and efficient model training.

---

## 8. Overfitting vs Underfitting in Regression

Overfitting and Underfitting are two common problems in Machine Learning that affect a model's ability to make accurate predictions on unseen data.

### A. Underfitting

Underfitting occurs when a model is too simple to understand the actual patterns in the training data.

**Characteristics:**
- Model fails to learn important patterns.
- High training error.
- High testing error.
- High bias and generally low variance.

**Example:**

Predicting house prices using only area when other important factors like location and number of bedrooms also matter.

### B. Overfitting

Overfitting occurs when a model learns the training data too closely, including noise and unnecessary details.

**Characteristics:**
- Very low training error.
- High testing error.
- Performs poorly on unseen data.
- Low bias and generally high variance.

**Example:**

A house price model memorizes training examples instead of learning general relationships between area, location and price.

### C. Good Fit

A good-fit model learns important patterns without memorizing unnecessary details.

**Characteristics:**
- Low training error.
- Low testing error.
- Performs well on unseen data.
- Generalizes effectively.

### Graph: Underfitting vs Good Fit vs Overfitting

```mermaid
flowchart TD
    A["Model Complexity"] --> B["Underfitting"]
    A --> C["Good Fit"]
    A --> D["Overfitting"]
    B --> E["Too Simple"]
    C --> F["Learns General Patterns"]
    D --> G["Learns Noise and Details"]
```

### Comparison Table

| Feature | Underfitting | Good Fit | Overfitting |
|---|---|---|---|
| Model | Too simple | Balanced | Too complex |
| Training Error | High | Low | Very Low |
| Testing Error | High | Low | High |
| Bias | High | Balanced | Low |
| Variance | Low | Balanced | High |
| Generalization | Poor | Good | Poor |

### How to Prevent These Problems?

- Underfitting: Use a more suitable model or add relevant features.
- Overfitting: Use regularization, more training data or reduce model complexity.
- Good Fit: Balance model complexity and generalization performance.

---

# Quick Revision – Important Formulas

| Concept | Formula |
|---|---|
| Simple Linear Regression | y = mx + c |
| Multiple Linear Regression | y = b0 + b1x1 + ... + bnxn |
| Hypothesis Function | hθ(x) = θ0 + θ1x |
| Mean Squared Error | MSE = (1/n) Σ(yi - ŷi)² |
| Weight Update | w = w - α(∂J/∂w) |
| Bias Update | b = b - α(∂J/∂b) |

---

# Practical Implementation

The following concepts will be implemented using Python and NumPy without using Scikit-learn for the model implementation.

- [x] Generate a synthetic dataset.
- [x] Visualize data using Matplotlib.
- [x] Initialize weights and bias.
- [x] Implement the hypothesis/prediction function.
- [x] Implement the MSE cost function.
- [x] Calculate gradients.
- [x] Implement Gradient Descent.
- [x] Train the model for 1,000 iterations.
- [x] Plot loss against iterations.
- [x] Plot actual values vs predicted values.

---

# Key Takeaways

1. Linear Regression predicts continuous numerical values.
2. Simple Linear Regression uses one independent variable.
3. Multiple Linear Regression uses multiple independent variables.
4. The Hypothesis Function makes predictions.
5. MSE measures prediction errors.
6. Gradient Descent minimizes the cost function.
7. Learning Rate controls the size of parameter updates.
8. Overfitting and Underfitting affect model performance and generalization.

**Goal:** Understand the mathematics behind Linear Regression and implement it from scratch using Python and NumPy.
