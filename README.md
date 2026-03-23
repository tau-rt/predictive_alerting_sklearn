# Incident Prediction in Time Series Synthetic Alerting System

## Overview

This project implements a simple alerting pipeline for predicting system incidents based on time series metrics. The goal is to detect whether an incident will occur in the near future using recent historical data.

## Problem Formulation

The task is formulated as a supervised learning problem where a fixed window of past observations is used to predict whether an incident will occur within a future time horizon.

The input consists of recent values of system metrics. The output is a binary label indicating whether at least one incident occurs in the next H time steps.

This setup reflects a realistic alerting scenario where decisions must be made based on recent system behavior.

## Data

A synthetic dataset is generated with three metrics. Queue length represents system load. Service time represents processing latency. Defect count represents failures or errors.

Incidents are modeled as time intervals rather than isolated points. Each incident includes a pre incident phase with gradual degradation and an incident phase with clearly elevated metrics. This creates a predictive signal in the data.

## Why the Initial Approach Failed

The initial data generation relied on random point anomalies such as isolated spikes. This approach failed because it did not introduce temporal structure. The anomalies were independent and did not form consistent patterns over time.

There was no predictive signal since past observations did not provide information about future incidents. The labels were noisy and fragmented, which made it difficult for the model to learn stable patterns.

The setup was also unrealistic because real incidents typically develop over time rather than appearing as single point spikes.

## Dataset Construction

A sliding window approach is used. A window of size W equals 30 represents past observations. A horizon H equals 10 defines the prediction interval.

For each time step, features are extracted from the past window. The label is set to 1 if any incident occurs within the next H time steps, otherwise 0.

## Model

A Logistic Regression model is used as a baseline. Input features are standardized using StandardScaler. Class balancing is enabled to account for class imbalance.

The goal of this model is to provide a simple and interpretable baseline rather than a fully optimized solution.

## Evaluation Setup

The dataset is split by time into training, validation, and test sets. The split is 70 percent for training, 15 percent for validation, and 15 percent for testing.

A decision threshold is selected on the validation set and then fixed for final evaluation. The model outputs probabilities which are converted into binary predictions using this threshold.

Evaluation metrics include precision, recall, F1 score, and PR AUC. PR AUC is preferred due to class imbalance.

## Results

Example results show precision around 0.742, recall around 0.885, F1 score around 0.807, and PR AUC around 0.881.

These results indicate that the model is able to detect most incidents while maintaining a reasonable level of false positives. The PR AUC value suggests a strong separation between classes.

## Limitations

The dataset is synthetic and simplified. Incident patterns are structured and easier to predict than in real systems. The feature set is basic and does not capture complex temporal dependencies. The model is linear and may not capture nonlinear relationships. There is no handling of concept drift or online retraining.

## Framework Choice

The solution uses the scikit learn library for model training and evaluation. This choice was made because the task focuses on correct problem formulation, feature construction, and evaluation rather than model complexity. Scikit learn provides a simple and reliable interface for classical machine learning models and is well suited for structured tabular data.

The model is implemented using a Pipeline, which combines preprocessing and training into a single object. First, StandardScaler normalizes the input features so that all variables are on a comparable scale. This is important for models such as Logistic Regression, which are sensitive to feature magnitudes.

After scaling, the Logistic Regression classifier is trained to estimate the probability of an incident occurring in the future horizon. The model learns a linear relationship between the input features and the log odds of the target variable. Class weighting is used to handle class imbalance by assigning higher importance to incident samples.

During inference, the pipeline applies the same scaling transformation and then computes predicted probabilities. These probabilities are converted into binary alerts using a fixed decision threshold. This structure ensures consistency between training and prediction and keeps the implementation compact and interpretable.

## Real World Adaptation

In a real system, the synthetic metrics would be replaced with actual monitoring signals such as queue sizes, request latency, and error rates collected from production services. The same sliding window approach can be applied, but features should be computed in real time from streaming data.

The main change would be how incidents are defined. Instead of synthetic labels, incidents would come from operational data such as alerts, outages, or SLA violations. This requires careful alignment between metric data and incident timestamps, as well as handling delays and missing labels.

The decision threshold should not be chosen purely based on F1 score. In practice, it must reflect the cost of false positives versus missed incidents. For example, in high risk systems, recall may be prioritized even at the expense of more false alerts.

The current feature set is simple and may not capture all relevant patterns. In a real system, additional features such as rolling percentiles, trend strength, or cross metric interactions would likely be needed. It may also be necessary to use models that better capture nonlinear relationships.

Finally, the system would need to handle non stationary data. Metric distributions and system behavior can change over time, so the model would require periodic retraining or online updates. Monitoring model performance and detecting drift would be necessary to keep the alerting system reliable.
