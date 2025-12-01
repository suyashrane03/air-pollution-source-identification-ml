# air-pollution-source-identification-ml
AI Agent + ML system to identify pollution sources using sensor data
# Source Identification of Air Pollution Using Machine Learning

## Problem Statement  
Air pollution in cities comes from multiple overlapping sources such as traffic, industries, biomass burning, and construction activities. Traditional monitoring setups only measure pollutant concentrations but do not reveal *which source* is responsible at a given moment. This lack of source attribution limits targeted interventions. The problem is to build an AI-based system that can analyze air-quality sensor data and accurately identify the most probable pollution source, helping authorities and researchers take faster, more effective action.

---

## Why Agents?  
Agents automate the entire ML lifecycle without manual intervention. They continuously clean new sensor data, engineer features, run trained ML models, detect model drift, and produce updated source predictions. This is ideal for environmental monitoring, where data streams are continuous and real-time responsiveness is important. Agents also reduce human error, scale automatically, and handle repeated workflows more efficiently than traditional scripts.

---

## What I Created (Overall Architecture)  
- **Data Layer:** Air quality dataset with PM2.5, PM10, CO, NO₂, SO₂, O₃ + meteorological features.  
- **Preprocessing Agent:** Cleans missing values, normalizes features, creates AQI-derived variables.  
- **ML Model:** Random Forest / XGBoost classifier trained to identify the pollution source.  
- **Inference Agent:** Takes new sensor readings and outputs predicted source.  
- **Evaluation Agent:** Tracks accuracy, confusion matrix, and drift over time.  
- **Output Layer:** Visual graphs + final model predictions.  
This system runs modularly and can be triggered end-to-end through agents.

---

## Demo  
**Input Example:** Sensor values streamed (PM2.5 high, CO high, SO₂ low).  
**Output:** Model predicts – *Traffic Emission.*  

This demo includes:  
- Preprocessing workflow  
- Model training steps  
- Confusion matrix  
- Source prediction examples  
- Visualizations of pollutant trends  
- Automated inference using agents  

---

## The Build (Tools & Technologies Used)  
- Python  
- Pandas, NumPy  
- scikit-learn  
- XGBoost / Random Forest  
- Matplotlib / Seaborn  
- Kaggle Notebook  
- Agents (OpenAI/AutoGen or custom agent scripts)  

### Steps completed:
1. Data preprocessing & feature engineering  
2. Train-test split & model building  
3. Hyperparameter tuning  
4. Evaluation (accuracy, F1-score)  
5. Agent automation for preprocessing + inference  
6. Final submission notebook  

---

## If I Had More Time  
- Add deep learning (LSTM/Temporal models)  
- Deploy a live dashboard (Streamlit)  
- Integrate real IoT sensors (ESP32/ThingWorx)  
- Create a geospatial pollution-source map  
- Implement model monitoring with drift alerts  
- Expand to multi-city datasets for generalization
