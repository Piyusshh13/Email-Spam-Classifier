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

```text
Raw Email
   ↓
Text Preprocessing
   ↓
TF-IDF Vectorization
   ↓
LinearSVC Classifier
   ↓
CalibratedClassifierCV
   ↓
Spam / Safe + Confidence
