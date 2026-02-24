# ClinervaAI 🏥

ClinervaAI is an AI-powered medical intelligent layer designed to bridge the gap between complex clinical data and patient understanding. It simplifies handwritten prescriptions, analyzes lab reports, and generates summaries in multiple regional languages.

---

## 🌟 Key Features

- **Handwriting OCR**: Specifically tuned to decode Indian doctors' handwritten prescriptions using Google Gemini Vision.
- **Multi-Agent Orchestration**: Four specialized AI agents (Clinical Examiner, Safety Officer, Communicator, and Digitizer) process data in parallel for high precision.
- **EHR Integration**: Seamlessly pull data from Electronic Health Records (EHR) and push analyzed summaries back.
- **SafeGuard Chatbot**: A grounded patient assistant that only answers based on doctor-approved summaries, preventing medical misinformation.
- **Regional Languages**: Summaries available in English, Hindi, Tamil, Telugu, and Malayalam.

---

## 🛠 Tech Stack

- **Frontend**: React.js (Custom CSS, responsive design)
- **Backend**: Python, Flask
- **Database**: SQLite
- **AI Models**: Google Gemini 2.0 Flash (Vision) & 1.5 Flash

---

## 🚀 Getting Started

### 1. Prerequisites
- Node.js & npm
- Python 3.8+
- Google Gemini API Key

### 2. Backend Setup
1. Navigate to the root directory.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Update your API key in `finalapp4.py`.
4. Run the server:
   ```bash
   python finalapp4.py
   ```

### 3. Frontend Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the application:
   ```bash
   npm start
   ```

---

## 📂 Project Structure

- `finalapp4.py`: Main Flask backend and AI agent logic.
- `src/pages/`: React components for Doctor, Patient, and EHR portals.
- `medibridge.db`: Local SQLite database for clinical data storage.

---

## 📝 License
Proprietary / Educational Project
