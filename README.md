# 🚚 Delivery Time ETA Prediction

A Machine Learning-powered web application that predicts estimated delivery time based on delivery agent details, order information, weather, traffic conditions, vehicle type, delivery area, and distance.

## 🌐 Live Demo

**[Open Delivery Time ETA Predictor](https://delivery-time-eta-prediction.vercel.app/)**

## 📌 Project Overview

The Delivery Time ETA Prediction system uses a **Random Forest Regressor** to estimate delivery time in minutes.

The application provides an interactive dashboard where users can enter delivery details and receive an estimated delivery time along with delivery distance.

## ✨ Features

- Delivery time prediction in minutes.
- Interactive prediction form.
- Dashboard with prediction analytics.
- Prediction history tracking.
- Clear prediction history functionality.
- Input validation and delivery distance checks.
- REST API integration.
- Deployed frontend and backend.

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- JavaScript

### Backend
- Python
- FastAPI
- REST API

### Machine Learning
- Scikit-learn
- Random Forest Regressor
- Data preprocessing
- Feature engineering

### Deployment
- Vercel – Frontend
- Render – Backend

## 🤖 Machine Learning Model Performance

| Metric | Result |
|---|---:|
| R² Score | 81.53% |
| Mean Absolute Error (MAE) | 17.08 min |
| Root Mean Squared Error (RMSE) | 22.18 min |

## 📸 Application Screenshots
## 📸 Application Screenshots

### Dashboard Overview
![Dashboard Overview](screenshots/dashboard.png)

### ETA Prediction Result
![Prediction Result](screenshots/prediction-result.png)

### Prediction History
![Prediction History](screenshots/prediction-history.png)

## ⚙️ Project Structure

```text
Delivery-Time-ETA-Prediction/
│
├── backend/
│   └── main.py
│
├── frontend/
│   ├── src/
│   └── package.json
│
├── models/
│   ├── random_forest_model.pkl
│   └── preprocessor.pkl
│
├── data/
│   └── processed/
│       └── engineered_delivery.csv
│
└── requirements.txt
```

## 🚀 Main API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | GET | API welcome |
| `/health` | GET | Backend health check |
| `/options` | GET | Form dropdown options |
| `/predict` | POST | Predict delivery time |

## 🔍 Example Prediction

The application returns:

- Estimated Delivery Time
- Estimated Hours
- Delivery Distance
- Prediction Status

## 🎯 Project Objective

The main objective is to use machine learning to estimate delivery time and demonstrate how predictive analytics can support delivery operations and improve ETA estimation.

## 👨‍💻 Author

Divyanshu Sengar

Machine Learning | Python | FastAPI | React.js

---

⭐ If you find this project useful, consider giving it a star!
