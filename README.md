Horse Medical Outcome Prediction

This project implements a Decision Tree classification model to predict the medical outcomes of horses based on physiological and treatment-related features.

Dataset

Features include: surgery, age, hospital_number, rectal_temp, respiratory_rate, temp_of_extremities, pulse, nasogastric_reflux_ph, packed_cell_volume, total_protein, abdomo_protein, surgical_lesion, lesion_1, cp_data

Target: outcome (medical status of the horse)

Workflow

Data Preprocessing

Dropped irrelevant columns (id)

Encoded categorical target using LabelEncoder

Checked for missing values and class distribution

Modeling & Hyperparameter Tuning

Built a Decision Tree classifier

Performed GridSearchCV for hyperparameter tuning (criterion, max_depth, min_samples_split) with 5-fold cross-validation

Evaluation

Evaluated model performance using accuracy, classification report, and confusion matrix

Cross-validation ensured robust performance estimation

Results

Identified the best hyperparameters and validated the model across folds

Achieved balanced predictions across classes

Confusion matrix and classification report highlight model performance

Technologies

Python, Pandas, Scikit-learn, Matplotlib, Seaborn
