✈️ Customer Booking Prediction System
📌 Overview
This project is a machine learning model to predict customer buying behavior, specifically whether a customer will complete a booking based on historical booking data.

The goal is to help businesses understand customer intent and improve conversion rates through data-driven insights.

🎯 Objective
Predict whether a booking will be completed
Identify key factors influencing customer decisions
Support data-driven marketing and operational strategies

📊 Dataset
The dataset contains 50,000 records with features such as:

Number of passengers
Sales channel
Trip type
Purchase lead time
Length of stay
Flight timing details
Booking origin
Add-on preferences (baggage, meals, seat)
Flight duration
Target: Booking Complete (0/1)

🔍 Exploratory Data Analysis
No missing values in dataset
Imbalanced target variable (majority incomplete bookings)
Feature importance analyzed using Mutual Information

🔑 Top Influencing Features
Route
Booking origin
Flight duration
Extra baggage
Length of stay

⚙️ Tech Stack
Language: Python
Libraries: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
Models: Random Forest, XGBoost

🔄 Workflow
Data Preprocessing
Encoding categorical variables
Feature scaling using MinMaxScaler
Feature Selection
Mutual Information analysis
Model Training
Random Forest
XGBoost
Evaluation
Accuracy
ROC-AUC Score

📈 Model Performance
Model	Accuracy	AUC Score
Random Forest (Top Features)	83.36%	0.56
Random Forest (All Features)	84.76%	0.54
XGBoost (Top Features)	84.72%	0.51
XGBoost (All Features)	84.98%	0.54
Final Model (RF Test)	85.09%	0.55

Final model selected: Random Forest (All Features)

🧠 Key Insights
Booking decisions are strongly influenced by route and origin
Customer preferences (baggage, meals) impact conversion
Ensemble models (Random Forest) performed best
Model achieved ~85% accuracy on test data

▶️ How to Run
git clone https://github.com/your-username/customer-booking-prediction
cd customer-booking-prediction
pip install -r requirements.txt

Run the notebook/script to train and evaluate the model.

🚀 Future Improvements
Handle class imbalance using SMOTE
Improve AUC score with hyperparameter tuning
Deploy as API using FastAPI
Build dashboard for business insights

📚 Key Learnings
Feature importance plays a critical role in predictions
Model accuracy ≠ business impact (AUC matters)
Real-world datasets often have imbalance issues
Ensemble models provide strong baseline performance

👤 Author

Thirusha TK
AI Engineer | Machine Learning

GitHub: https://github.com/thirusha
