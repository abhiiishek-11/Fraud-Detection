# 💳 Financial Fraud Detection System
> 🎓 Final Year Engineering Project  
> Real-time financial fraud detection using Machine Learning, Apache Kafka, Blockchain, and Flask.

A real-time financial fraud detection system that combines Machine Learning, Apache Kafka, Blockchain, and Flask to identify suspicious financial transactions and visualize them through an interactive dashboard.

## 📌 Project Overview

This project analyzes financial transactions and predicts whether a transaction is fraudulent using an ensemble of machine learning models. The system streams transactions through Apache Kafka, detects fraud in real time, logs suspicious transactions to a blockchain, and displays live monitoring statistics using a Flask web dashboard.

The project was developed as a final-year engineering project to demonstrate the integration of Machine Learning with distributed systems and blockchain technology.

## 🚀 Tech Stack

- **Programming Language:** Python
- **Machine Learning:** XGBoost, Isolation Forest, SHAP
- **Backend:** Flask
- **Streaming Platform:** Apache Kafka
- **Blockchain:** Ethereum, Solidity, Web3.py
- **Messaging:** Twilio SMS API
- **Data Processing:** Pandas, NumPy, Scikit-learn
- **Visualization:** Matplotlib

## ✨ Features

- 🔍 Real-time financial fraud detection
- 🤖 Ensemble Machine Learning model (XGBoost + Isolation Forest)
- 📊 Interactive Flask dashboard
- 📈 SHAP-based model explainability
- 📨 SMS fraud alerts using Twilio
- ⛓️ Blockchain logging for detected fraud
- ⚡ Apache Kafka for real-time transaction streaming
- 📉 Fraud statistics and transaction monitoring

## 📂 Project Structure

```text
fraud_detection/
│
├── data/                  # Dataset and transaction logs
├── models/                # Trained machine learning models
├── contracts/             # Solidity smart contracts
├── src/
│   ├── app.py             # Flask dashboard
│   ├── preprocessing.py   # Data preprocessing
│   ├── train_model.py     # Model training
│   ├── kafka_producer.py  # Transaction producer
│   ├── kafka_consumer.py  # Fraud detection consumer
│   ├── blockchain_logger.py
│   ├── model_utils.py
│   ├── templates/
│   └── utils.py
│
├── requirements.txt
├── README.md
└── SETUP.md
```
## 📦 Dataset

This project uses the IEEE-CIS Fraud Detection dataset from Kaggle.

The dataset is not included in this repository because of its size. Download the dataset separately and place the files inside the `data/` directory before running the project.

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/abhiiishek-11/Fraud-Detection.git
```

### 2. Navigate to the project

```bash
cd Fraud-Detection
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

- Copy `.env.example` to `.env`
- Update the required API keys and blockchain configuration.

### 7. Run the application

1. Start Apache Kafka.
2. Configure the required environment variables.
3. Run the Flask application:

```bash
cd src
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

## 📋 Prerequisites

Before running the project, ensure the following services are installed and configured:

- Python 3.11+
- Apache Kafka
- Java 17+
- (Optional) Ganache for blockchain testing
- (Optional) Twilio account for SMS notifications

## 🔮 Future Improvements

- Improve model accuracy with advanced deep learning techniques.
- Deploy the application using Docker and cloud platforms.
- Integrate additional fraud detection algorithms.
- Add user authentication and role-based access.
- Enhance dashboard analytics and visualizations.
- Support real-time notifications through multiple channels.

## 📄 License

This project was developed for educational and academic purposes as a final-year engineering project.

## 👨‍💻 Author

**S Abhishek**

GitHub: https://github.com/abhiiishek-11