# FactLens 2.0 - Cyber-Forensic Deepfake Detection

FactLens is an advanced, high-fidelity deepfake detection dashboard designed to provide enterprise-grade forensic analysis on media and text. It utilizes live internet retrieval (DuckDuckGo Search) and the Llama-3.1 LLM to verify claims with extreme precision, avoiding AI hallucination by grounding all verdicts strictly on live retrieved evidence.

![Dashboard Preview](./frontend/public/favicon.svg) <!-- Replace with actual screenshot path if available -->

## Features
- **Cyber-Forensic Dashboard**: A premium, dark-mode 2.5D UI featuring glassmorphism and glowing "X-ray" scan effects.
- **Fact-Checking Engine**: Automatic extraction of claims from text or scraped web URLs.
- **Zero Hallucination Verification**: Live web search verification using DuckDuckGo and Llama-3.1 to mathematically score authenticity.
- **Narrative Interpretability**: Toggle between "Expert View" for technical forensic details and "Layman View" for plain English explanations.
- **PDF Audits**: Native browser-based export capability for generating full Audit Reports.

## Project Structure
The repository is split into two primary workspaces:
- `/frontend/` - Contains the React + Vite dashboard.
- `/backend/` - Contains the FastAPI + Python forensic pipelines.

---

## 🚀 Quick Start Guide

### 1. Backend Setup (FastAPI + AI Engine)
Navigate to the backend directory and set up the Python environment:
```bash
cd backend
python -m venv .venv

# Activate Virtual Environment (Windows)
.\.venv\Scripts\activate
# Activate Virtual Environment (Mac/Linux)
source .venv/bin/activate

# Install Dependencies
pip install -r requirements.txt
```

**Environment Variables**
Create a `.env` file in the `/backend/` directory:
```env
NVIDIA_API_KEY=your_nvidia_api_key_here
PORT=8000
HOST=0.0.0.0
```

**Run the Backend**
```bash
python main.py
```
*The server will start on `http://localhost:8000`.*

---

### 2. Frontend Setup (React + Vite)
Navigate to the frontend directory:
```bash
cd frontend

# Install Node Modules
npm install

# Start the Development Server
npm run dev
```
*The dashboard will be available at `http://localhost:5173`.*

---

## Technical Stack
- **Frontend**: React 19, Tailwind CSS, Framer Motion, Lucide Icons, Vite.
- **Backend**: FastAPI, Uvicorn, BeautifulSoup4, DuckDuckGo Search (DDGS), OpenAI Python Client (Nvidia NIM Integration).
