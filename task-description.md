# Project Submission: Turbofan Engine Degradation

> **Note:** This is a pre-filled template. Edit each section to reflect what you actually did during the session. Change details, add anything you discovered, and remove steps you didn't complete.

## 1. Objective

Which of 21 sensors show the clearest degradation signature before engine failure, and whether remaining useful life (RUL) can be predicted accurately enough to schedule maintenance before catastrophic failure.

## 2. Detailed Task Description

- Set up: import pandas, numpy, sklearn, matplotlib; load train and test TXT files; parse space-delimited format; annotate column meanings (unit ID, cycle, op settings, 21 sensors)
- Computed RUL for each unit in training data (max cycle - current cycle); plot sensor trajectories for 5 sample engines colored by remaining life; annotate which sensors show degradation trends
- Sensor usefulness analysis: compute correlation of each sensor with RUL; rank sensors; plot top 6 and bottom 6 sensors for a single engine; annotate why some sensors are useless (constant value)
- Feature engineering: rolling mean/std for top sensors over 5-cycle and 20-cycle windows; lag features; cap RUL at 125 (piecewise linear assumption); annotate engineering rationale
- Trained a Random Forest regressor on RUL; evaluate RMSE on held-out engines; scatter plot of predicted vs. actual RUL; annotate regions of good/poor prediction
- Compared with linear regression and gradient boosting; learning curves for each; annotate which model generalizes best; feature importance from best model
- Early warning analysis: at what RUL threshold can the model reliably trigger a maintenance alert? Plot false alarm rate vs. missed detection rate as threshold varies; annotate optimal operating point
- Visualized predictions for 5 test engines: plot predicted RUL over cycles with confidence band; mark where the model would trigger maintenance; annotate lead time before actual failure
- Final markdown: sensor ranking, model recommendation, maintenance scheduling implications

## 3. Requirements / Brief Followed

- Used the NASA Turbofan Engine Degradation C-MAPSS dataset(s)
- Wrote annotations and commentary throughout the analysis
- Created visualizations with annotations explaining each finding
- Included statistical analysis or modeling where appropriate

## 4. Tools & Tech Stack

- **Primary tool**: Jupyter Notebook
- **Language**: Python
- **Libraries / features**: pandas, numpy, matplotlib, scikit-learn

## 5. Output / Deliverables

- Annotated Jupyter notebook with EDA, visualizations, models, and markdown summaries
