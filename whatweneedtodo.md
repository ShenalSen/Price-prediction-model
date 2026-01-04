Since you have chosen **Finance & Business**, a very effective focus within that domain is **Algorithmic Trading**. Below is a step-by-step roadmap to take you from your initial research to a working prototype.

---

### Phase 1: Part A – Application Area Review

In this phase, you conduct your literature review (500–1000 words).

* 
**The Goal:** Research how AI has transformed trading, moving from simple moving averages to complex predictive models.


* 
**Key Focus:** Look into how AI handles market volatility and high-frequency data.


* 
**Documentation:** List relevant techniques found in your research (e.g., LSTMs, Random Forests, or Reinforcement Learning) and cite your sources.



### Phase 2: Part B – Compare and Evaluate AI Techniques

Now, narrow your focus. You must state a clear goal, such as **"Predicting the closing price of Apple (AAPL) stock"**. Compare three specific techniques:

| Technique | Example Application | Strengths / Weaknesses 

 |
| --- | --- | --- |
| **Linear Regression** | Predicting price based on historical trends. | **+** Fast to setup; **-** Too simple for non-linear market data.

 |
| **Neural Networks (MLP)** | Finding complex patterns in volume and price. | **+** Handles non-linear data; **-** Risk of overfitting.

 |
| **Long Short-Term Memory (LSTM)** | Analyzing time-series data with "memory" of past events. | **+** Excellent for sequences; **-** Requires significant data and tuning.

 |

**Decision:** For Part C, **LSTM (a type of Deep Learning)** is often the best choice for finance because it is designed specifically for time-series data.

### Phase 3: Part C – Prototype Implementation

This is where you build the "Heart" of your project in your Jupyter Notebook.

1. 
**High-Level Diagram (5 Marks):** Create a flowchart showing the flow: **Raw Stock Data  Pre-processing  LSTM Model  Price Prediction Visualisation**.


2. **Data Acquisition (8 Marks):**
* 
**Source:** Use a library like `yfinance` to download historical data.


* 
**Volume:** Ensure you have **at least 1,000 data points** (e.g., 4-5 years of daily stock prices).


* 
**Pre-processing:** You must scale the data (e.g., Min-Max Scaling) because Neural Networks are sensitive to the scale of input values.




3. **The Prototype (35 Marks):**
* 
**Code Quality:** Use clear variable names and comments.


* 
**Implementation:** Build your LSTM model using a library like TensorFlow or PyTorch.


* 
**Visualisation:** Create charts comparing the **Actual Price** vs. your **Predicted Price** to show the marker how well your AI performed.





---

see the code provided.

This is a great starting point for **Part C (Implementation)**! You have a functional machine learning pipeline using a **Random Forest Regressor** to predict house prices.

To help you get the highest possible marks according to the coursework spec, here is my evaluation of how this notebook fits the requirements and what you should add:

### 1. The Good Stuff (Already Included)

* 
**Data Handling:** You are successfully loading a dataset and splitting it into training and validation sets.


* 
**Technique Implementation:** You have implemented a **Random Forest**, which is a solid ML technique suitable for the module.


* 
**Basic Testing:** You’ve calculated the **Mean Absolute Error (MAE)**, which is the first step toward **Part D (Testing and Evaluation)**.



---

### 2. Missing Requirements (What to Add)

To hit the **48 marks** available in **Part C**, you need to expand this notebook with the following sections:

#### **A. High-Level Diagram (5 Marks)**

The spec requires a diagram showing how elements work together. You should add a cell with an image of a flowchart.

#### **B. Data Preparation & Description (8 Marks)**

You need to describe the data more formally in Markdown cells:

* 
**Input Format:** Describe that you are using a **tabular CSV** format.


* 
**Data Points:** Ensure your `train.csv` has **over 1,000 data points** (the Ames Housing dataset usually does, which is good!).


* 
**Pre-processing:** Explain why you chose those 7 features and if you did any scaling or handling of missing values.



#### **C. Visualization (5 Marks)**

The marker needs to see the results, not just a single number (MAE). You should add:

* A scatter plot of **Actual Prices vs. Predicted Prices**.
* A "Feature Importance" bar chart showing which house features (like `LotArea` or `YearBuilt`) impacted the price the most.

---

### 3. Warning: Potential "Self-Plagiarism"

The coursework spec specifically warns that your implementation **must be different from your Final Year Project (FYP)**. If your FYP is also about house price prediction or uses this exact dataset, I strongly recommend switching the domain to one of the others in Part A (like "Algorithmic Trading" or "Medical Diagnostics").

### Summary of what you should do next:

1. 
**Add Markdown Cells:** Use them to write your **Part A** (Literature Review) and **Part B** (Comparison) at the top of this notebook.


2. 
**Add Part E:** Don't forget the section on **EDI and Sustainability** at the end (10 marks).


3. **Visuals:** Add `matplotlib` or `seaborn` plots to visualize your model's accuracy.

