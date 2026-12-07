# climate-risk-prediction
Predicting climate-sensitive deaths from age, sex, location, and weather, comparing 4 models on a time-based split.
## Summary:
This project classifies death records as climate-sensitive or not, using age, sex, location and weather. We compared four models on 3,146 records from 2007 to 2022, with the oldest 80% for training and the newest 20% for testing. Age proved to be the dominant factor, and the weather columns added very little. Performance fell from about 0.79 AUC in cross-validation to about 0.63 on the newest records, so we present it as an age-driven classifier, not a climate-risk predictor.
