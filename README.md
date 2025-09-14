# 🤖 Wind Speed & Direction Prediction – MLP Models

This repository contains **Multi-Layer Perceptron (MLP) models** for predicting **wind speed** and **wind direction** based on real-time and historical data from the **Vaisala WXT520 weather sensor**.  
The models were developed as part of the **Final Project (Capstone Design) – Telkom University (2025)** in collaboration with **BRIN (National Research and Innovation Agency, Indonesia)** to support **radioactive substance dispersion simulations** (PC-COSYMA).

---

## ✨ Project Overview
Accurate wind forecasting is crucial for environmental monitoring and **early warning systems** in case of hazardous material release.  
The MLP models in this project predict **short-term wind speed and direction** at multiple time horizons:

- **+15 minutes**  
- **+1 hour**  
- **+3 hours**  
- **+6 hours**

Each model outputs **3 values simultaneously**:
- [ avg_windspeed (m/s), sin(wind_direction), cos(wind_direction) ]
This encoding allows robust prediction of wind direction, avoiding angle discontinuity issues (0° ≈ 360°).

---

## 🏗️ Model Architectures

### 1. 15-Minute Horizon
- Input: **11 features** (hour, month, wind speed, direction, pressure, temperature, humidity, rainfall, + lag1 features).  
- Hidden layers: **2 layers**, each with **256 neurons**.  
- Activation: **ReLU**  
- Dropout: **0.1686**  
- BatchNorm: ❌ Not used  

### 2. 1-Hour Horizon
- Input: **15 features** (with lag2 & lag3).  
- Hidden layers: **3 layers**, each with **512 neurons**.  
- Activation: **ReLU**  
- Dropout: **0.3567**  
- BatchNorm: ✅ Yes  

### 3. 3-Hour Horizon
- Input: **18 features** (hour & month encoded with sine-cosine, lag features).  
- Hidden layers: **3 layers**, each with **128 neurons**.  
- Activation: **ReLU**  
- Dropout: **0.3**  
- BatchNorm: ✅ Yes  

### 4. 6-Hour Horizon
- Input: **18 features**  
- Hidden layers: **3 layers**, each with **512 neurons**  
- Activation: **LeakyReLU**  
- Dropout: **0.2**  
- BatchNorm: ❌ Not used  

---

## 📊 Model Performance

Evaluation was conducted using:  
- **Training data (2021–2022)**  
- **Validation data (2023–2024)**  
- Some models also include **best parameter test split results**

### 🔹 Model 15-Minute Horizon
**Initial Parameters**
| Metric | Train – Wind Speed | Train – Wind Dir | Val – Wind Speed | Val – Wind Dir |
|--------|-------------------|------------------|------------------|----------------|
| MAE    | 0.358 m/s         | 31.659°          | 0.312 m/s        | 24.034°        |
| MSE    | 0.228             | 0.6758 rad²      | 0.175            | 0.3933 rad²    |
| RMSE   | 0.478             | 47.101°          | 0.418            | 35.933°        |
| R²     | 0.719             | 0.753            | 0.747            | 0.841          |

**Best Parameters**
| Metric | Train – Wind Speed | Train – Wind Dir | Val – Wind Speed | Val – Wind Dir |
|--------|-------------------|------------------|------------------|----------------|
| MAE    | 0.403 m/s         | 31.161°          | 0.322 m/s        | 22.116°        |
| MSE    | 0.309             | 0.6588 rad²      | 0.190            | 0.3236 rad²    |
| RMSE   | 0.556             | 0.812°           | 0.436            | 0.569°         |
| R²     | 0.619             | 0.758            | 0.725            | 0.864          |

---

### 🔹 Model 1-Hour Horizon
**Initial Parameters**
| Metric | Train – Wind Speed | Train – Wind Dir | Val – Wind Speed | Val – Wind Dir |
|--------|-------------------|------------------|------------------|----------------|
| MAE    | 0.464 m/s         | 43.621°          | 0.411 m/s        | 41.086°        |
| MSE    | 0.384             | 1.1426 rad²      | 0.291            | 1.0577 rad²    |
| RMSE   | 0.620             | 1.069°           | 0.539            | 1.028°         |
| R²     | 0.521             | 0.606            | 0.579            | 0.635          |

**Best Parameters**
| Metric | Train – Wind Speed | Train – Wind Dir | Val – Wind Speed | Val – Wind Dir |
|--------|-------------------|------------------|------------------|----------------|
| MAE    | 0.318 m/s         | 32.817°          | 0.311 m/s        | 31.611°        |
| MSE    | 0.190             | 0.7429 rad²      | 0.174            | 0.7069 rad²    |
| RMSE   | 0.436             | 0.862°           | 0.417            | 0.841°         |
| R²     | 0.709             | 0.734            | 0.723            | 0.745          |

---

### 🔹 Model 3-Hour Horizon
**Initial Parameters**
| Metric | Train – Wind Speed | Train – Wind Dir | Val – Wind Speed | Val – Wind Dir |
|--------|-------------------|------------------|------------------|----------------|
| MAE    | 0.373 m/s         | 44.623°          | 0.381 m/s        | 44.604°        |
| MSE    | 0.251             | 1.2196 rad²      | 0.251            | 1.2248 rad²    |
| RMSE   | 0.501             | 1.104°           | 0.501            | 1.107°         |
| R²     | 0.580             | 0.589            | 0.578            | 0.590          |

**Best Parameters**
| Metric | Train – Wind Speed | Train – Wind Dir | Val – Wind Speed | Val – Wind Dir |
|--------|-------------------|------------------|------------------|----------------|
| MAE    | 0.327 m/s         | 38.305°          | 0.359 m/s        | 43.572°        |
| MSE    | 0.198             | 0.9593 rad²      | 0.235            | 1.1806 rad²    |
| RMSE   | 0.445             | 0.979°           | 0.485            | 1.087°         |
| R²     | 0.669             | 0.668            | 0.605            | 0.600          |

---

### 🔹 Model 6-Hour Horizon
**Initial Parameters**
| Metric | Train – Wind Speed | Train – Wind Dir | Val – Wind Speed | Val – Wind Dir |
|--------|-------------------|------------------|------------------|----------------|
| MAE    | 0.341 m/s         | 39.012°          | 0.408 m/s        | 48.911°        |
| MSE    | 0.210             | 0.9898 rad²      | 0.305            | 1.4039 rad²    |
| RMSE   | 0.458             | 0.995°           | 0.552            | 1.185°         |
| R²     | 0.652             | 0.659            | 0.488            | 0.532          |

**Best Parameters**
| Metric | Train – Wind Speed | Train – Wind Dir | Val – Wind Speed | Val – Wind Dir |
|--------|-------------------|------------------|------------------|----------------|
| MAE    | 0.372 m/s         | 43.436°          | 0.375 m/s        | 45.597°        |
| MSE    | 0.2492            | 1.1721 rad²      | 0.2530           | 1.2644 rad²    |
| RMSE   | 0.4992            | 1.0826°          | 0.5030           | 1.1245°        |
| R²     | 0.5870            | 0.603            | 0.570            | 0.576          |

---

🧑‍💻 **Developer**
- Hilmi Haidar – Machine Learning Engineer (Model design, training, evaluation, integration)
