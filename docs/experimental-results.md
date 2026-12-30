# Academic experimental results

[English README](../README.md) · [Türkçe README](../README_TR.md) · [Architecture](architecture.md)

## Evidence and experimental setup

Source: supplied manuscript **Solar Panel Performance Monitoring and Analysis System / Güneş Paneli Performans İzleme ve Analiz Sistemi**, by Ebubekir Samet Gözübenli, Sevim Aleyna Tok, Göksel Karaçalı, Mustafa Mert Ertit, Doç. Dr. Yavuz Canbay, Doç. Dr. Furkan Dinçer (Tables 1–3; Material and Method; Experimental Studies). The full manuscript is not reproduced here and its publication metadata is not verified.

- A 50 W solar panel was monitored using ESP32, INA219 and DS18B20 in the university laboratory.
- The manuscript reports 2,154 records, eight columns and one-minute sampling intervals, with 80% training and 20% testing.
- Four regressors were compared: Decision Tree, Extra Trees, Gradient Boosting and Support Vector Regression (SVR).
- The abstract lists voltage, current, panel temperature and calculated power as inputs. The results section specifically describes calculated power for performance ratio and temperature for efficiency loss. The exact feature subsets, target generation formulas, split strategy/indices and hyperparameter configuration of the original experiment are not fully specified.
- Values below are transcribed from the manuscript, not new model runs; decimal commas were converted to decimal points.

## Performance ratio — Table 2

| Algorithm | R² ↑ | MAE ↓ | MSE ↓ | RMSE ↓ |
| --- | ---: | ---: | ---: | ---: |
| Gradient Boosting | **0.9879** | 0.0004 | 0 | **0.0041** |
| Decision Tree | 0.9875 | **0.0003** | 0 | 0.0042 |
| Extra Trees | 0.9827 | 0.0004 | 0 | 0.0049 |
| Support Vector Regression | 0.7067 | 0.0164 | 0.0004 | 0.0204 |

Gradient Boosting has the highest reported R² and lowest RMSE. Decision Tree has the lowest reported MAE. The three reported MSE values of 0 coexist with nonzero RMSE: their squared RMSE values (approximately 0.00001681, 0.00001764 and 0.00002401) are consistent with rounding to four decimal places. The manuscript does not supply full-precision values; the table is preserved as reported rather than treating zero MSE as literal perfection.

## Efficiency loss — Table 3

| Algorithm | R² ↑ | MAE ↓ | MSE ↓ | RMSE ↓ |
| --- | ---: | ---: | ---: | ---: |
| Decision Tree | **1** | 0.0069 | 0.0009 | 0.0301 |
| Extra Trees | **1** | **0.0038** | **0.0006** | **0.0249** |
| Gradient Boosting | 0.9999 | 0.0157 | 0.0015 | 0.0392 |
| Support Vector Regression | 0.9997 | 0.0609 | 0.0058 | 0.0762 |

Both tree models have a reported R² of 1; all three reported error metrics favor Extra Trees. The abstract names both Decision Tree and Extra Trees as the strongest models, while the paragraph after Table 3 calls Decision Tree the best. Based on the table, Extra Trees is the preferable model **if selection prioritizes MAE/MSE/RMSE**, and a unique winner cannot be established from the rounded R² alone. Since RMSE and MAE are positive, R² = 1 must not be interpreted as exact error-free estimation.

## Metric interpretation

| Metric | Interpretation |
| --- | --- |
| R² | Relative fit to observed target variation; higher is better, not a classification accuracy percentage |
| MAE | Mean absolute prediction error, in the target's units |
| MSE | Mean squared prediction error, in squared target units |
| RMSE | Square root of MSE, in target units; penalizes larger errors more strongly than MAE |

Do not convert errors to percentages without establishing target representation and units, which Table 1 does not specify for performance ratio and efficiency loss.

## Data and methodological limitations

1. **Target definition and leakage.** The manuscript links performance ratio to calculated power and efficiency loss to temperature. If targets are deterministic functions of same-row inputs, near-perfect metrics may primarily reflect learning a formula rather than independent predictive ability. Verify target formulas, compare with direct formula baselines, and exclude target-derived features or inputs unavailable at prediction time.
2. **Time dependence.** The manuscript reports an 80/20 split but does not fully describe the sampling of held-out rows. The current Flask and offline scripts use random `train_test_split` with seed 42, which can place nearby minute-level measurements into train and test. For future prediction, define a horizon, use chronological holdouts or expanding-window validation and fit preprocessing within each training fold. This is a recommendation, not a change implemented by this PR.
3. **Units and sample consistency.** Table 1 labels voltage in V, current in mA and power in mW. Its first example shows 0.8813 V and 43.94 mA, whose product is approximately 38.72 mW, while 22.54 mW is listed as generated power. This does not establish which field or calculation is wrong; raw readings, calibration, scaling and power computation need verification. The 50 W rating is the panel nameplate, not a measured reference for the ratio without a documented formula. The target units/ratio encoding also require clarification.
4. **Reproducibility.** Original measurements, acquisition firmware, exact date coverage, academic feature manifests, target formulas, split indices, full-precision metrics and hyperparameter configurations are not distributed in the repository. The reported tables cannot be independently reproduced using the current files alone.
5. **Generalization.** Measurements come from one laboratory panel. No independent site/season/panel test or prospective monitoring trial is documented in the supplied manuscript. The observed associations do not establish causal thermal effects, fault-detection accuracy or robust future forecasting performance.

## Academic experiment vs. repository functionality

| Aspect | Manuscript experiment | Current software |
| --- | --- | --- |
| Dataset | 2,154 measured records, 8 columns | User uploads an Excel workbook |
| Models | Four named regressors | Eight scikit-learn regressors plus optional XGBoost and LightGBM |
| Validation | 80/20 split reported; allocation details unspecified | Random holdout, default 80/20 in Flask; fixed 80/20 in batch script |
| Results | Tables 2 and 3 above | Metrics computed on each selected uploaded dataset |
| Monitoring | Physical readings every minute | Dashboard replays stored rows every 2 seconds |

These are distinct scopes. The application is not evidence that the reported academic values have been reproduced with the ten-model interface.

## Suggested reproducibility checklist

- Preserve the source workbook and document units, target formulas, time coverage and data ownership before any public release.
- Record exact feature lists, split indices, dependencies, model settings and full-precision results for each target.
- Benchmark deterministic formulas and simple baselines; evaluate chronological splits where the task is future prediction.
- Report training-only preprocessing and holdout results across time periods; keep original manuscript scores separate from new experiments.

## Türkçe kısa değerlendirme

Tablo 2'de Gradient Boosting, R² ve RMSE'de; Decision Tree ise MAE'de daha başarılıdır. Tablo 3'te Decision Tree ile Extra Trees'in raporlanan R² değerleri aynıdır; MAE, MSE ve RMSE ölçütlerinin tamamında Extra Trees öndedir. Bildirideki sıfır MSE ve bir R² değerleri yuvarlanmış değerler olarak değerlendirilmelidir. Hedef formülleri, güç birimleri, zaman bağımlılığı ve olası veri sızıntısı kontrol edilmeden sonuçlar geleceğe yönelik kusursuz tahmin olarak sunulmamalıdır.
