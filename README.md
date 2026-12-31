# Chronos and TFT forecasting notebooks

Monthly register series, January 2020 to June 2025. Forecasts are for January to June 2025, made from the 60 months to December 2024.

- `chronos/`: five notebooks. The size in each file name (tiny, mini, small, base, large) applies only to the 12-month future forecast, which the paper does not use. The test-period evaluation loads `amazon/chronos-t5-large` in every notebook, so the five files are five repeat runs of Chronos-Large and of STL + Chronos-Large. They are not a comparison of model sizes.
- `tft/`: eight notebooks, one per target series. They differ only in the `TARGET` line. Early stopping and learning-rate reduction used the loss on the test months, so the errors are optimistic. The comment "Load best model" is inaccurate: no metric was set for saving checkpoints, so the weights are those of the last training epoch.
- `saved_forecasts.csv`: the 88 forecasts behind the paper's fixed-origin table (RMSE included). Runs 1 to 5 are the tiny, mini, small, base and large notebooks, in that order.

No random seed was set, so a new run will not give exactly the same numbers. Use `saved_forecasts.csv` to check the paper.

Changes from the original notebooks: outputs and run numbers were removed, a TFT description pasted into the Chronos notebooks was removed, and one output image was renamed. The register data are not included.

Versions recorded in the TFT runs: Python 3.12.12, lightning 2.6.5, pytorch-forecasting 1.7.0, Tesla T4 GPU. The chronos-forecasting version was not recorded.
