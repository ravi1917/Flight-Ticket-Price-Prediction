Flight Fare Prediction:

A machine learning project that predicts airline ticket prices from flight details such as the airline, route, journey date, departure and arrival times, duration and number of stops.

About the project:

The aim was to estimate the price of a flight from its characteristics. I worked through the full process: exploring the data, cleaning it, engineering useful features, comparing several models and tuning the best one. All preprocessing is handled inside a Scikit-learn pipeline so that transformations are fitted only on the training data and there is no leakage during cross-validation.
The dataset contains 10,683 historical flight records. The target is the ticket price (in INR).

What I did:

Exploratory analysis – looked at how price varied by airline, source and destination, and checked the price distribution for skew and outliers.
Cleaning – removed duplicates and missing values, and dropped the high-cardinality Route and low-signal Additional_Info columns.
Feature engineering – extracted day and month from the journey date, hours and minutes from the departure and arrival times, converted the duration into total minutes, and mapped the number of stops to integers.
Preprocessing – used a ColumnTransformer to impute and scale numeric features and to impute and one-hot encode categorical features.
Modelling – compared Random Forest, Gradient Boosting and Linear Regression with 5-fold cross-validation. Random Forest performed best.
Tuning – optimised the Random Forest with RandomizedSearchCV.

Results:

The tuned Random Forest achieved an R-squared of 0.83 on the validation set, with a mean absolute error of about 1,126 (roughly 12% of the average fare) and a root mean squared error of about 1,881. Results were checked with actual-versus-predicted, residual and feature-importance plots.

Tech stack:

Python, pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.
