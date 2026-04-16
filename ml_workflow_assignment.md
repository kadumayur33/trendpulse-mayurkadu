# ML Workflow Assignment

## Problem Statement
You are a junior data analyst at a retail company. The goal is to build a model that predicts whether a customer will make a repeat purchase within 30 days based on past order data.

---

## Task 1: Identify Label and Data Leakage Feature

###Label (Target Variable)
repeat_purchase_flag

**Justification:**  
This column is the label because it represents the outcome we want to predict — whether a customer makes a repeat purchase within 30 days (1 = Yes, 0 = No).

---

### Data Leakage Feature
**discount_used_on_repeat_order**

**Justification:**  
This feature introduces data leakage because it contains information about the repeat purchase itself, which is only available after the event has occurred. Including it would give the model unfair future knowledge.

---

## Task 2: Missing ML Workflow Steps

### Step 1: Data Understanding and Preprocessing

**Explanation:**  
Before training a model, it is important to explore the dataset, handle missing values, remove inconsistencies, and ensure data quality. Poor data quality can lead to inaccurate predictions.

---

### Step 2: Establishing a Baseline Model

**Explanation:**  
A baseline model (such as predicting the majority class) provides a simple performance benchmark. It helps determine whether more complex models actually improve performance.

---

##  Key Takeaways

- Always clearly identify the **target variable**
- Avoid **data leakage** to ensure realistic model performance
- Perform proper **data cleaning and preprocessing**
- Start with a **simple baseline model before complex models**
- Follow a structured **ML workflow for reliable results**

---

## Conclusion

A well-structured ML workflow ensures that models are accurate, reliable, and generalizable. Skipping key steps like data validation or baseline modeling can lead to misleading results and poor real-world performance.
