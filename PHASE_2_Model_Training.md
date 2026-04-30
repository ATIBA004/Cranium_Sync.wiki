### Description

The model training phase involves learning a mapping from input features to the defined target variable. The input features are derived from historical market data and may include price-based indicators, volatility measures, volume signals, and engineered statistical features. These features serve as the explanatory variables that the model uses to infer patterns in market behavior.

A key step in this phase is data splitting, which must respect the time-series nature of financial data. Unlike standard machine learning tasks, random shuffling is not appropriate. Instead, the data should be split chronologically into training and testing sets, ensuring that the model is always evaluated on future data relative to its training period.

Model selection can range from simple linear regression to more complex methods such as tree-based models or neural networks. While complex models may capture nonlinear relationships, simpler models are often preferred initially due to their interpretability and lower risk of overfitting. The focus should be on building a stable and generalizable model rather than maximizing in-sample performance.

Regularization techniques may be applied to prevent overfitting, especially when dealing with a large number of features. Feature scaling and normalization can also improve model performance and convergence. Additionally, hyperparameter tuning can be performed to optimize model behavior, though this should be done carefully to avoid overfitting to historical data.

An important consideration is the evaluation metric used during training. While metrics such as mean squared error are common, they do not necessarily reflect trading performance. Therefore, the training process should be aligned with downstream objectives, even if indirectly.

The output of this phase is a trained model capable of generating predictions for unseen data, which will be used in the next stage to drive trading decisions.