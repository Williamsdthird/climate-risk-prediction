# climate-risk-prediction
Predicting climate-sensitive deaths from age, sex, location, and weather, comparing 4 models on a time-based split.
## Summary:
This project classifies death records as climate-sensitive or not, using age, sex, location and weather. We compared four models on 3,146 records from 2007 to 2022, with the oldest 80% for training and the newest 20% for testing. Age proved to be the dominant factor, and the weather columns added very little. Performance fell from about 0.79 AUC in cross-validation to about 0.63 on the newest records, so we present it as an age-driven classifier, not a climate-risk predictor.
## Team:

| Contributors | GitHub | What they contributed |
|---|---|---|
| Edidiong Williams | [@Williamsdthird](https://github.com/Williamsdthird) | Project lead; STEPS_01_02_03_05_06, README |
| Adeola Bukoye | [@Bukoyeadex](http://github.com/Bukoyeadex) | Feature engineering (Step 04) |
| Ajayi Temitope | [@temitopeajayi539-dotcom](https://github.com/temitopeajayi539-dotcom) | Training the 4 models (Step 07) |
| Odia Splendid | [@Splendid-pro](https://github.com/Splendid-pro) |  Comparing/evaluating the 4 models (Step 08) |
| Ojo Ifeoluwa | [@Shopwithife](https://github.com/Shopwithife) | Best model + threshold optimization (step 09 |
| Cliffordstanley085 | [@3ricker]((https://github.com/3ricker)) | Final model + one test report (Step 10) |
