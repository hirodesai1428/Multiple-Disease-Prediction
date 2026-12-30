# Multiple Disease Prediction

A Streamlit web application for predicting **Diabetes**, **Heart Disease**, and **Chronic Kidney Disease** using trained Scikit-learn machine learning models.

## Screenshots

### Diabetes Prediction
![Diabetes Prediction](Screenshots/Screenshot%202026-12-30%20183323.png)

### Heart Disease Prediction
![Heart Disease Prediction](Screenshots/Screenshot%202026-12-30%20183342.png)

### Kidney Disease Prediction
![Kidney Disease Prediction](Screenshots/Screenshot%202026-12-30%20183409.png)

## Features

- **Diabetes Prediction** — Random Forest classifier with `StandardScaler` (8 clinical features)
- **Heart Disease Prediction** — Linear classifier (13 clinical features)
- **Kidney Disease Prediction** — Linear classifier with `StandardScaler` (24 clinical features)
- Sidebar navigation using `streamlit-option-menu` and instant prediction feedback
- Includes training notebooks (`jupitar_file/`) and datasets (`dataset/`)

## Tech Stack

- Python
- Streamlit & `streamlit-option-menu`
- Scikit-learn
- NumPy & Pandas
- Pickle

## Project Structure

```
.
├── app/
│   ├── main.py                        # Streamlit application
│   └── model/                         # Trained models and scalers (.pkl)
│       ├── diabetes_random_model.pkl
│       ├── diabetes_scaler.pkl
│       ├── heart_linear_model.pkl
│       ├── kidney_linear_model.pkl
│       └── kidney_scaler.pkl
├── dataset/
│   ├── diabetes.csv
│   ├── heart.csv
│   └── kidney_disease.csv
├── jupitar_file/
│   ├── Diabetes.ipynb
│   ├── Heart.ipynb
│   └── Kidney.ipynb
├── requirements.txt
└── README.md
```

## Setup & Usage

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Run the Streamlit app:

   ```bash
   streamlit run app/main.py
   ```

3. Open `http://localhost:8501` in your browser.

## Model Summary (Notebook Test Accuracy)

| Disease | Model File | Test Accuracy |
| --- | --- | --- |
| Diabetes | `diabetes_random_model.pkl` (+ scaler) | ~80.5% |
| Heart Disease | `heart_linear_model.pkl` | ~93.4% |
| Kidney Disease | `kidney_linear_model.pkl` (+ scaler) | ~97.5% |

## Disclaimer

This project is for educational and demonstration purposes only and is not a substitute for professional medical advice, diagnosis, or treatment.

## 👨‍💻 Author

**Hiro Desai**  
M.Sc.IT | Python | Machine Learning | Computer Vision
