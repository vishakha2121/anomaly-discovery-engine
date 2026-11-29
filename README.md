<div align="center">

# 🎯 Anomaly Hunter

### Universal Anomaly Discovery Engine

**Find the unknown, without labels.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18%2B-61DAFB.svg)](https://reactjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.0%2B-38B2AC.svg)](https://tailwindcss.com/)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57.svg)](https://www.sqlite.org/)
[![Gemini API](https://img.shields.io/badge/Gemini_AI-API-orange.svg)](https://deepmind.google/technologies/gemini/)

An advanced, full-stack web application designed to automatically detect unknown anomalies in high-dimensional datasets without any predefined labels. 

</div>

---

## 📖 Table of Contents
1. [Introduction](#introduction)
2. [Why "Universal"?](#why-universal)
3. [Features](#features)
4. [System Architecture](#system-architecture)
5. [Tech Stack](#tech-stack)
6. [Machine Learning Algorithms Used](#machine-learning-algorithms-used)
7. [Database Schema](#database-schema)
8. [API Endpoints](#api-endpoints)
9. [Project Folder Structure](#project-folder-structure)
10. [Installation & Setup Guide](#installation--setup-guide)
11. [Environment Variables](#environment-variables)
12. [How It Works (Flow)](#how-it-works-flow)
13. [Gemini AI Integration](#gemini-ai-integration)
14. [Screenshots](#screenshots)
15. [Future Scope](#future-scope)
16. [License](#license)

---

## 1. Introduction <a name="introduction"></a>

In today's data-driven world, finding the "odd one out" in a massive dataset is crucial. Whether it's detecting a fraudulent bank transaction, identifying a failing server, or spotting a rare disease in medical records, finding anomalies is the key to preventing disasters.

**Anomaly Hunter** is a Universal Anomaly Discovery Engine. Traditional machine learning models require "labels" (e.g., telling the model "this is a fraud, this is not"). This requires massive manual effort. 

Our engine uses **Unsupervised Machine Learning** to automatically find anomalies *without any labels*. Just upload a CSV file, pick your algorithm, and the engine will find the outliers for you, complete with AI-generated explanations.

---

## 2. Why "Universal"? <a name="why-universal"></a>

The term "Universal" is used because this engine is not hardcoded for a specific industry. It is designed to work on **any numeric dataset**. 
- 🏦 **Finance:** Credit card fraud detection
- 💻 **IT Operations:** Server log anomaly detection
- 🏥 **Healthcare:** Rare disease spotting in patient data
- 🏭 **Manufacturing:** Sensor failure detection in machinery
- 🌐 **Cybersecurity:** Network intrusion detection

By using generic dimensionality reduction and ensemble techniques, it adapts to any high-dimensional data.

---

## 3. Features <a name="features"></a>

- **Label-Free Detection:** No need for pre-labeled training data.
- **Multiple Algorithms:** Choose from Isolation Forest, Local Outlier Factor (LOF), DBSCAN, and KMeans.
- **Ensemble Mode:** Combines scores from multiple algorithms for higher accuracy.
- **Interactive Visualizations:** 2D PCA scatter plots to visually see the anomalies.
- **AI-Powered Explanations:** Integrated with Google Gemini API to explain *why* a data point is considered an anomaly in plain English.
- **Modern UI/UX:** A beautiful, dark-mode glassmorphism UI built with React and Tailwind CSS.
- **Data Privacy:** All processing happens locally on your CPU; no data is sent to external servers (except feature values for the Gemini explanation).
- **CPU Optimized:** Carefully selected algorithms that run blazing fast on standard laptops without requiring a dedicated GPU.

---

## 4. System Architecture <a name="system-architecture"></a>

The project follows a classic Client-Server architecture with a Machine Learning microservice pattern.

```text
[ User Browser (React) ]
          │
          ▼ (HTTP REST API)
[ FastAPI Backend (Python) ]
          │
          ├──> [ File Parser (Pandas) ]
          ├──> [ Preprocessor (Scikit-Learn) ]
          ├──> [ ML Engines (Isolation Forest, LOF, etc.) ]
          ├──> [ Gemini API (LLM) ]
          │
          ▼
[ SQLite Database ]
(Stores metadata, results, and explanations)

anomaly-discovery-engine/
│
├── 📁 backend/
│   ├── 📁 app/
│   │   ├── 📄 main.py                 # FastAPI entry point
│   │   ├── 📄 config.py               # Env vars & settings
│   │   ├── 📄 database.py             # SQLAlchemy setup
│   │   ├── 📁 models/                 # DB Tables (dataset, job, result)
│   │   ├── 📁 schemas/                # Pydantic models
│   │   ├── 📁 routers/                # API Endpoints
│   │   ├── 📁 services/               # ML Logic & Gemini API
│   │   └── 📁 utils/                  # Helpers & Loggers
│   ├── 📁 data/                       # SQLite DB & Sample CSVs
│   ├── 📁 uploads/                    # User uploaded files
│   ├── 📄 requirements.txt
│   └── 📄 .env
│
├── 📁 frontend/
│   ├── 📁 src/
│   │   ├── 📁 pages/                  # Home, Upload, Detect, Results
│   │   ├── 📁 components/             # UI Components (Charts, Buttons)
│   │   ├── 📁 services/               # Axios API calls
│   │   ├── 📁 hooks/                  # Custom React hooks
│   │   ├── 📄 App.jsx
│   │   └── 📄 index.css
│   ├── 📄 package.json
│   ├── 📄 tailwind.config.js
│   └── 📄 .env
│
├── 📄 .gitignore
└── 📄 README.md