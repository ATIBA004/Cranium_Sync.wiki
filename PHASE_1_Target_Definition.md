### Description

The target definition phase establishes what the model is trying to predict, which is the foundation of the entire system. In financial machine learning, this typically involves predicting future returns rather than raw prices, as returns are stationary and more suitable for modeling. A common formulation is the next-period return, defined as the percentage change in price from the current time step to a future time step (e.g., next day or next 5 minutes). This aligns the learning problem directly with trading objectives.

A critical aspect of target definition is temporal alignment. Features must only use information available at time t, while the target must represent an outcome at time t+1 or later. This avoids lookahead bias, one of the most dangerous pitfalls in quantitative modeling. Practically, this involves shifting the target variable backward relative to the feature set, ensuring that the model learns to predict the future using only past data.

Another important consideration is the prediction horizon. Short horizons (e.g., intraday or daily returns) tend to be noisier but offer more trading opportunities, while longer horizons (e.g., weekly or monthly returns) may be more stable but less frequent. The chosen horizon should match the intended trading style, whether high-frequency, swing trading, or longer-term positioning.

Target transformations may also be applied to improve learning. For example, returns can be normalized, clipped, or converted into log-returns to stabilize variance. In some cases, thresholds are introduced to define meaningful movements (e.g., ignoring very small returns), which helps reduce noise in the learning signal.

It is also possible to define multiple targets, such as separate targets for upward and downward movements, or to incorporate volatility-adjusted returns. However, the simplest and most effective starting point is a single continuous return target, which allows the model to learn both direction and magnitude simultaneously.

Ultimately, the goal of this phase is to create a clean, well-aligned, and economically meaningful target variable that directly supports profitable decision-making in later stages of the pipeline.