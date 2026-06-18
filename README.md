# 🏭 AI-Powered Industrial Fault Triage Pipeline

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_GenAI-Gemini_2.0_Flash-4285F4?logo=google&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![Jupyter](https://img.shields.io/badge/JupyterLab-F37626?logo=jupyter&logoColor=white)

## 📌 Overview
An automated, resilient data pipeline built to ingest chaotic, unstructured industrial machinery logs and transform them into strictly validated, typed JSON payloads. This project leverages Large Language Models (LLMs) not as chatbots, but as rigorous data-parsing engines to automate factory-floor triage and populate historical dashboards.

## ✨ Key Features
* **Strict Data Structuring:** Utilizes **Pydantic v2** to force the Gemini 2.0 Flash model to return data conforming to exact schemas (e.g., categorizing components, assigning strict risk levels).
* **Defensive Architecture:** Engineered with **Tenacity** to handle external API latency and cloud rate limits (`429 RESOURCE_EXHAUSTED`). Integrates exponential backoff to automatically pause and retry failing requests without crashing the pipeline.
* **Graceful Degradation:** Custom `try/except` fallback logic ensures that if an API call fundamentally fails, the system generates a safe, default "Unknown/High Risk" schema rather than dropping the transaction.
* **Streaming Data Logger:** Bypasses traditional JSON overwriting risks by appending validated outputs to a **JSON Lines (`.jsonl`)** file, perfectly formatting the data for seamless ingestion into Power BI or cloud data lakes.
* **Terminal UI:** Uses `colorama` to provide a clean, color-coded dashboard directly in the Jupyter terminal for live operator feedback.

## 🛠️ Tech Stack
* **Language:** Python
* **Environment:** Jupyter Notebook / JupyterLab
* **AI/LLM SDK:** `google-genai` (Gemini 2.0 Flash)
* **Data Validation:** `pydantic`
* **Resilience & Networking:** `tenacity`
* **Formatting:** `colorama`, `json`

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/sc-freelance/industrial-triage-pipeline.git](https://github.com/sc-freelance/industrial-triage-pipeline.git)
   cd industrial-triage-pipeline

2. **Configure your API Key:**
   Set your Google AI Studio API key as an environment variable, or configure it directly in the notebook runtime:
   ```bash
   import os
   os.environ["GEMINI_API_KEY"] = "your_api_key_here"
3. **Launch the Notebook:**
4. ```bash
   jupyter lab
