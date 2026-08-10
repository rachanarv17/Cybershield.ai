# 🛡️ CyberShield.ai – AI Instagram Fake Profile Detector

[![GitHub Repository](https://img.shields.io/badge/GitHub-Cybershield.ai-blue?logo=github)](https://github.com/rachanarv17/Cybershield.ai)
[![Python](https://img.shields.io/badge/Python-3.13%2B-blue?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-v0.100%2B-green?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-RandomForest-orange?logo=scikitlearn)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-purple)](LICENSE)

**CyberShield.ai** is an enterprise-grade, AI-powered cybersecurity platform built to detect fake Instagram profiles, automated bot nets, spam accounts, and impersonations using Random Forest Machine Learning classification, behavioral metric analysis, and Explainable AI (XAI).

🔗 **GitHub Repository**: [https://github.com/rachanarv17/Cybershield.ai](https://github.com/rachanarv17/Cybershield.ai)

---

## 🏛️ System Architecture

CyberShield.ai follows a decoupled, micro-service ready architecture separating the dynamic **Frontend Presentation Layer**, the **FastAPI Middleware Layer**, and the **Random Forest ML Engine**.

```mermaid
graph TD
    User["👤 End User / Web Browser"]
    
    subgraph Frontend["🎨 Frontend Presentation Layer (HTTP Port 8080)"]
        UI_Analyzer["🔍 Deep AI Analyzer (index.html)"]
        UI_Inspector["📥 Profile Inspector (fetch.html)"]
        UI_Dashboard["🛡️ Hub Dashboard (dashboard.html)"]
        UI_Auth["🔐 Auth System (login.html / register.html)"]
        ThemeEngine["🎨 Multi-Theme Engine (Tech Dark / Corporate / SaaS)"]
    end

    subgraph Backend["⚙️ FastAPI Backend Services (Port 8000)"]
        API_Gateway["🚀 FastAPI Gateway (main.py)"]
        Auth_Module["🔐 Security & Auth Manager (Hashlib SHA-256)"]
        Fetch_Engine["📥 Profile Inspector & Simulation Engine"]
        Inference_Engine["🤖 ML Feature Extraction & Inference Pipeline"]
    end

    subgraph ML_Model["🧠 ML & Data Persistence Layer"]
        RF_Model["🌲 Random Forest Classifier (fake_profile_model.pkl)"]
        Dataset["📊 Training Dataset (fake_profiles.csv)"]
        UserDB[("💾 User Store (users.json)")]
    end

    User -->|"Interacts"| Frontend
    Frontend -->|"REST API Requests"| API_Gateway
    API_Gateway -->|"Authenticate Credentials"| Auth_Module
    Auth_Module -->|"Read / Write"| UserDB
    API_Gateway -->|"Lookup Handle"| Fetch_Engine
    API_Gateway -->|"Feature Vector Input"| Inference_Engine
    Inference_Engine -->|"ML Prediction"| RF_Model
    RF_Model -.->|"Trained on"| Dataset
```

---

## 🔄 ML Analysis Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as "User / Handle Input"
    participant UI as "Frontend (index.html / fetch.html)"
    participant API as "FastAPI Backend (/analyze-profile)"
    participant ML as "Random Forest Classifier"
    participant XAI as "Explainable AI Engine"

    User->>UI: Input Instagram handle / parameters & click Analyze
    UI->>UI: Extract feature ratios (digits, words, toggles)
    UI->>API: POST /analyze-profile (Feature Vector JSON)
    API->>ML: Pass 11-dimensional Feature Input Vector
    ML-->>API: Return Probability Distribution [p_real, p_fake]
    API->>XAI: Evaluate Risk Factors & Positive Signals
    XAI-->>API: Generate XAI Reason List & Risk Tier
    API-->>UI: JSON Response (Prediction, %, Risk Tier, XAI Reasons)
    UI->>UI: Render Gauge Meter, Status Badges & Chart.js Graphs
```

---

## ✨ Key Features & Highlights

### 1. 🤖 Random Forest ML Engine
- Trained on **11 multi-dimensional profile features**:
  - `profile pic`: Presence of profile image (0 or 1)
  - `nums/length username`: Ratio of digits to total username length
  - `fullname words`: Word count in full name
  - `nums/length fullname`: Ratio of digits in full name
  - `name==username`: Exact equality match between name and handle
  - `description length`: Character count of profile bio
  - `external URL`: Presence of external link in bio
  - `private`: Private account flag
  - `#posts`: Total media post count
  - `#followers`: Total follower count
  - `#follows`: Total following count
- Outputs exact probability scores (`0.0%` to `100.0%`) for **Authentic** vs **Fake** profiles.

### 2. 🧠 Explainable AI (XAI) Insights
Instead of giving a black-box answer, CyberShield provides transparent security explanations:
- **⚠️ Identified Risk Factors**: Highlights suspicious signals such as abnormal following-to-follower ratios, missing profile images, or digit-heavy handles.
- **✅ Verified Trust Signals**: Highlights authentic behaviors like healthy post history, established follower count, and bio descriptions.
- **📊 5-Tiered Risk Levels**: `VERY LOW`, `LOW`, `MODERATE`, `HIGH`, `CRITICAL / FAKE`.

### 3. 🎨 Multi-Theme UI System
Switch seamlessly between 3 custom color palettes:
- 🕶️ **Modern Tech Dark**: Deep Charcoal (`#0F111A`), Electric Blue (`#2B6BAA`), Neon Cyan (`#00F2FE`)
- 🏢 **Corporate Light Mode**: Clean Off-White (`#F8F9FA`), Slate Navy (`#1E293B`), Alert Coral (`#F97316`)
- 🚀 **Next-Gen SaaS**: Midnight Blue (`#0B132B`), Deep Indigo (`#4361EE`), Cyber Lime (`#34D399`)

### 4. 📥 Profile Inspector
- Look up any handle (e.g. `@cristiano`, `@techcrunch`, `@rachana`, or custom handles).
- Inspect follower metrics, following count, post counts, and bio text.
- Run 1-click inline AI detection directly from the fetched profile card.

### 5. ⚡ Preset Quick Testing
Test real vs fake accounts instantly with 1-click presets:
- `🟢 Verified Creator` (1,200 followers, 45 posts -> **REAL, 2% Risk**)
- `🔒 Private Profile` (350 followers, 28 posts -> **REAL, 0% Risk**)
- `🤖 Suspicious Bot` (12 followers, 1,850 following, 0 posts -> **FAKE, 88.5% Risk**)
- `⚠️ Spam Account` (5 followers, 2,400 following, 1 post -> **FAKE, 75% Risk**)

---

## 🛠️ Tech Stack Architecture

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend Framework** | HTML5, Vanilla JS (ES6+) | Lightweight, reactive UI without heavy dependencies |
| **Styling & Layout** | Tailwind CSS | Modern responsive design & glassmorphism components |
| **Data Visualization** | Chart.js | Interactive real vs fake distribution charts |
| **Backend Framework** | FastAPI (Python 3.13) | Asynchronous RESTful API endpoint services |
| **Machine Learning** | Scikit-Learn (Random Forest) | Classification inference & probability prediction |
| **Data Wrangling** | Pandas, NumPy, Joblib | Model load & feature vector transformations |

---

## 📂 Repository File Breakdown

```text
Cybershield.ai/
├── main.py                     # FastAPI REST server & ML inference engine
├── index.html                  # Deep AI Profile Analyzer page
├── fetch.html                  # Profile Inspector & handle lookup page
├── dashboard.html              # CyberShield hub navigation page
├── login.html                  # User authentication login page
├── register.html               # Account registration page
├── fake_profile_model.pkl      # Pre-trained Random Forest ML model file
├── fake_profiles.csv           # Model training dataset (120 profiles, 11 features)
├── train_fake_detector.ipynb   # Jupyter Notebook used to train ML model
├── users.json                  # User credentials store
├── requirements.txt            # Python environment dependencies
└── README.md                   # Project documentation
```

---

## ⚙️ How to Run Locally

### 1. Clone Repository
```bash
git clone https://github.com/rachanarv17/Cybershield.ai.git
cd Cybershield.ai
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Start Backend API Server (Port 8000)
```bash
python -m uvicorn main:app --reload --port 8000
```
- API Base: `http://127.0.0.1:8000`
- Swagger API Docs: `http://127.0.0.1:8000/docs`

### 4. Start Frontend Web Server (Port 8080)
```bash
python -m http.server 8080
```
- Web Application: [http://127.0.0.1:8080/login.html](http://127.0.0.1:8080/login.html)

---

## 📡 REST API Reference

### `POST /analyze-profile`
Evaluates profile feature vectors and returns fake probabilities.
```json
// Request Body
{
  "profile pic": 1,
  "nums/length username": 0.0,
  "fullname words": 2,
  "description length": 45,
  "external URL": 1,
  "private": 0,
  "#posts": 42,
  "#followers": 850,
  "#follows": 320
}

// Response Body
{
  "prediction": "REAL",
  "fake_probability": 2.0,
  "real_probability": 98.0,
  "risk_level": "VERY LOW",
  "reasons": ["No major risk factors detected"],
  "positive_signals": [
    "Profile picture present",
    "Healthy posting activity (42 posts)",
    "Detailed bio description",
    "Established follower base (850 followers)"
  ]
}
```

---

## 👤 Author & Repository Link

- **GitHub Repository**: [https://github.com/rachanarv17/Cybershield.ai](https://github.com/rachanarv17/Cybershield.ai)
- **License**: MIT
