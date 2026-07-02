# Multiple Disease Prediction Streamlit App

A machine learning web application built with **Streamlit** that predicts the likelihood of multiple diseases using trained machine learning models.

This repository includes:

- Streamlit application
- Trained machine learning models
- Training Jupyter notebooks
- Datasets used for model training

---

## Project Structure

```text
multiple-disease-prediction-streamlit-app/
│
├── app.py                  # Streamlit application
├── requirements.txt        # Project dependencies
├── datasets/               # Training datasets
├── notebooks/              # Jupyter notebooks for training
├── saved_models/           # Trained ML models
└── README.md
```

---

## Requirements

- Python 3.9+ (recommended)
- pip

---

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd multiple-disease-prediction-streamlit-app
```

### 2. Create a virtual environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** Some Jupyter notebooks may require additional libraries that are not included in `requirements.txt`.

---

## Running the Application

Start the Streamlit app with:

```bash
streamlit run app.py
```

After the application starts, open the URL shown in the terminal, usually:

```
http://localhost:8501
```

---

## Training the Models

The repository includes Jupyter notebooks and datasets used to train the machine learning models.

- Training notebooks are located in the `notebooks/` directory.
- Datasets are located in the `datasets/` directory.

You may need to install additional packages to run the notebooks.

---

## Features

- Diabetes prediction
- Heart disease prediction
- Parkinson's disease prediction
- Interactive Streamlit interface
- Pre-trained machine learning models

---

## Technologies Used

- Python
- Streamlit
- Scikit-learn
- NumPy
- Pandas
- Pickle

---

## License

This project is intended for educational and research purposes.
