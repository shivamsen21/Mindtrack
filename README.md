# Mindtrack — Student Mental Health Signal

A machine learning web application that predicts a student's mental health score from daily digital habits, academic workload, lifestyle factors, and stress level.

## Overview

- **Backend (`main.py`)**: FastAPI service that loads the pre-trained `Mental_Health_Model.pkl` model and exposes a `POST /predict` endpoint with Pydantic request/response validation.
- **Frontend (`index.html`, `style.css`, `script.js`)**: Static web interface ("Mental Health Signal — Student Wellness Analytics") with client-side validation and an interactive SVG gauge displaying the predicted score.
- **Modeling & Data (`ML_Project.ipynb`, `Student Social Media And Mental Health Impact.csv`)**: Jupyter notebook and dataset used to train and export `Mental_Health_Model.pkl`.

## Project Structure

```text
Mindtrack/
├── index.html                                    # Web UI
├── style.css                                     # UI styling
├── script.js                                     # Form validation, API call, and gauge rendering
├── main.py                                       # FastAPI application and /predict endpoint
├── Mental_Health_Model.pkl                       # Trained scikit-learn model
├── ML_Project.ipynb                              # Model training and experimentation notebook
├── Student Social Media And Mental Health Impact.csv  # Dataset (5,000 records)
└── requirements.txt                              # Python dependencies
```

## Getting Started

### Prerequisites

- Python 3.x

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the API Server

```bash
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000` (interactive docs at `http://127.0.0.1:8000/docs`).

### 3. Open the Frontend

Open `index.html` in a browser (or serve the directory with a static file server).

> **Note:** `script.js` currently points `API_BASE` to `https://mindtrack-1-fv8a.onrender.com`. To test against your local FastAPI server, update `API_BASE` in `script.js` to `http://127.0.0.1:8000`.

## API Reference

### `GET /`

Health/welcome check.

### `POST /predict`

Accepts a JSON payload matching `StudentData` and returns `predicted_mental_health_score` (rounded to 2 decimal places).

#### Request Body

| Field | Type | Constraints / Allowed Values |
| --- | --- | --- |
| `age` | `int` | `10` to `100` |
| `gender` | `string` | `Male`, `Female` |
| `country` | `string` | Any country name (top countries grouped; others mapped to `Other`) |
| `academic_level` | `string` | `High School`, `Undergraduate`, `Graduate` |
| `most_used_platform` | `string` | `Facebook`, `LinkedIn`, `Instagram`, `Snapchat`, `Twitter`, `YouTube`, `TikTok`, `LINE`, `KakaoTalk`, `VKontakte`, `WhatsApp`, `WeChat` |
| `purpose_of_use` | `string` | `Networking`, `Education`, `Entertainment`, `News` |
| `avg_daily_usage_hours` | `float` | `0` to `24` |
| `daily_unlocks` | `int` | `>= 0` |
| `study_hours` | `float` | `0` to `24` |
| `physical_activity_hours` | `float` | `0` to `24` |
| `sleep_hours_per_night` | `float` | `0` to `24` |
| `stress_level` | `string` | `Low`, `Medium`, `High`, `Very High` |

#### Example Request

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 4.5,
  "daily_unlocks": 120,
  "study_hours": 4.0,
  "physical_activity_hours": 1.5,
  "sleep_hours_per_night": 7.0,
  "stress_level": "Medium"
}
```

#### Example Response

```json
{
  "predicted_mental_health_score": 6.85
}
```

## Disclaimer

This project is for educational and analytical purposes only and is not a clinical or diagnostic tool.
