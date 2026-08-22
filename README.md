# ⚠️ Email Spam Classifier — Real-Time Gmail Detection

An end-to-end Machine Learning and NLP system that detects spam emails directly inside Gmail in real time. A Manifest V3 Chrome Extension monitors opened Gmail messages, extracts the email content from the live DOM, and asynchronously sends it to a deployed FastAPI REST API. The backend loads a pre-trained NLP pipeline containing TF-IDF feature extraction and a calibrated LinearSVC classifier, performs low-latency inference, and returns the spam/safe prediction with a confidence score. The extension then injects the result back into Gmail as a visual warning badge.

The project demonstrates how a trained Machine Learning model can be integrated into a real-world software system through browser integration, REST APIs, asynchronous communication, Docker containerization, and cloud deployment.

---

## 🚀 Live System

**User opens an email in Gmail → Chrome Extension extracts content → FastAPI API receives the email → NLP pipeline transforms text → ML model predicts Spam/Safe → Confidence is returned → Gmail UI displays the result**

### Example

🟥 **Spam | 96.79% Confidence**

🟩 **Safe | 72.17% Confidence**

The prediction happens automatically when an email is opened, so the user does not need to copy and paste the email into another application.

---

## 🧠 How the Machine Learning Model Works

The core of the project is an NLP classification pipeline.

## ⚡ Real-Time Prediction Architecture

┌─────────────────────────────┐
│          Gmail              │
│                             │
│      User opens email       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│     Chrome Extension        │
│       Manifest V3           │
│                             │
│  MutationObserver detects   │
│  Gmail DOM changes          │
│                             │
│  Extracts email content     │
└──────────────┬──────────────┘
               │
               │ HTTP POST
               ▼
┌─────────────────────────────┐
│       FastAPI Backend       │
│                             │
│       POST /predict         │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      ML Pipeline            │
│                             │
│   TF-IDF Vectorizer         │
│          ↓                  │
│   Calibrated LinearSVC      │
└──────────────┬──────────────┘
               │
               │ Prediction
               ▼
┌─────────────────────────────┐
│      JSON Response          │
│                             │
│  Spam / Safe                │
│  Confidence                 │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│       Gmail UI              │
│                             │
│  🟥 Spam | 96.79%           │
│  🟩 Safe | 72.17%           │
└─────────────────────────────┘

## 🔄 Real-Time Inference Flow

1. The user opens an email in Gmail.
2. The Chrome Extension observes Gmail's dynamically changing DOM.
3. MutationObserver detects the newly loaded email content.
4. The extension extracts the email text.
5. JavaScript asynchronously sends the text to the FastAPI /predict endpoint.
6. FastAPI receives the request.
7. The pre-loaded ML pipeline transforms the text using TF-IDF.
8. The calibrated LinearSVC model performs inference.
9. The API returns the prediction and confidence.
10. The Chrome Extension receives the response.
11. A Spam/Safe badge is injected into the Gmail interface.
The model is loaded when the backend starts rather than loading the .pkl file for every request, avoiding unnecessary model-loading overhead during inference.

## 🛠️ Tech Stack
Machine Learning / NLP
- Python
- Scikit-learn
- Natural Language Processing
- TF-IDF Vectorization
- LinearSVC
- CalibratedClassifierCV
- Joblib
- Supervised Text Classification
Backend
- FastAPI
- Pydantic
- REST API
- CORS
- Uvicorn
Deployment
- Docker
- Containerized FastAPI service
- Cloud deployment
Browser Integration
- JavaScript
- Chrome Extension
- Manifest V3
- Gmail DOM integration
- MutationObserver
- Asynchronous HTTP requests
Development
- Jupyter Notebook
- Git
- GitHub

# 🧪 Model Development
The complete model development workflow was performed in:
Email.spam.ipynb
The notebook covers:
- Dataset exploration
- Text preprocessing
- Feature extraction
- TF-IDF vectorization
- Model training
- Model evaluation
- Model comparison
- Probability calibration
- Pipeline serialization
The final trained pipeline is saved as:
spam_pipeline.pkl
and loaded by the FastAPI backend for inference.

## 📸 Project Demo

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/024fe101-b711-4134-b437-d313c7f08619" />
🟩 Safe | 77.22% Confidence 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/77b66671-5bc3-4896-a06a-2e74be4632a1" />
🟥 Spam | 94.23% Confidence


## 👨‍💻 Skills Demonstrated
Python • Machine Learning • NLP • Scikit-learn • TF-IDF • LinearSVC • Model Calibration • FastAPI • REST APIs • Docker • JavaScript • Chrome Extensions • Manifest V3 • DOM Manipulation • MutationObserver • Cloud Deployment • Git • GitHub


# The project therefore combines:
- NLP
- Machine Learning
- Backend Development
- REST APIs
- Docker
- Cloud Deployment
- JavaScript
- Browser Extension Development
- Real-Time Inference

# ⚠️ Current Limitations

- The current implementation is designed for Gmail in desktop Chrome.
- The extension depends on Gmail's DOM structure.
- The model is trained for spam classification and should not be treated as a replacement for Gmail's own security systems.
- Confidence scores represent model estimates and should not be interpreted as absolute certainty.

## 📌 Project Summary
This project demonstrates how an NLP model can move from a Jupyter Notebook into a real user-facing application. Instead of simply predicting spam from a Python script, the trained model is serialized, served through a FastAPI REST API, containerized with Docker, deployed remotely, and integrated with Gmail through a Chrome Extension to provide automatic real-time predictions inside the user's email workflow.
