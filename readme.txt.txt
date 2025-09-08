Electric Vehicle Range Prediction Project
This project analyzes a dataset of electric vehicle (EV) specifications to understand the key factors that determine a car's range. It includes data cleaning, exploratory data analysis (EDA), and the development of a machine learning model to predict EV range with high accuracy.
📋 Table of Contents
* Project Goal
* Dataset
* Methodology
* Key Insights
* Model Performance
* How to Use
* Dependencies
🎯 Project Goal
The primary goal is to identify the most significant technical specifications influencing an EV's range and to build a predictive model that can accurately estimate this range. This can serve as a tool for consumers making purchasing decisions and for manufacturers in benchmarking their products.
📊 Dataset
The dataset used is electric_vehicles_spec_2025.csv, which contains detailed specifications for 478 different EV models. Key features include:
* brand, model
* battery_capacity_kWh, efficiency_wh_per_km
* top_speed_kmh, acceleration_0_100_s
* drivetrain, car_body_type, seats
* towing_capacity_kg, cargo_volume_l
🛠 Methodology
The project is broken down into three main parts:
1. Data Cleaning:
   * Handled missing values by dropping columns with excessive missing data (number_of_cells) and imputing others with the median.
   * Corrected the data type for cargo_volume_l from text to a numerical format.
2. Exploratory Data Analysis (EDA):
   * Visualized the distribution of top car brands, body types, and drivetrains.
   * Used a correlation heatmap to identify strong relationships between numerical features, confirming the link between battery capacity and range.
3. Predictive Modeling:
   * Employed a Random Forest Regressor model to learn the patterns in the data.
   * The data was split into an 80% training set and a 20% testing set to evaluate the model on unseen data.
   * Analyzed feature importance to determine the key drivers of EV range.
💡 Key Insights
* Market Landscape: The EV market is heavily populated by SUVs, with Audi, BMW, and Mercedes-Benz leading in the number of available models. All-Wheel Drive (AWD) is the most common drivetrain.
* Primary Drivers of Range: The analysis and the model both overwhelmingly confirm that the two most critical factors for determining an EV's range are:
   1. Battery Capacity (kWh): The size of the battery.
   2. Energy Efficiency (Wh/km): How efficiently the car uses its stored energy.
📈 Model Performance
The predictive model demonstrated excellent performance on the test dataset:
* Mean Absolute Error (MAE): 13.07 km
   * On average, the model's predictions are off by only 13 kilometers.
* R-squared (R²): 0.96
   * The model can explain 96% of the variance in EV range, indicating a very strong fit.
🚀 How to Use
1. Clone the repository:
git clone [https://github.com/YOUR_USERNAME/EV_Range_Analysis.git](https://github.com/YOUR_USERNAME/EV_Range_Analysis.git)
cd EV_Range_Analysis

2. Create a virtual environment (recommended):
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`

3. Install the dependencies:
pip install -r requirements.txt

4. Run the analysis script:
The script will clean the data, train the model, print the evaluation scores, and save the feature importance plot as predictive_model_feature_importance.png.
python scripts/ev_range_predictor.py

📦 Dependencies
All necessary Python libraries are listed in the requirements.txt file. The main libraries are:
   * pandas
   * numpy
   * scikit-learn
   * matplotlib
   * seaborn