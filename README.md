# InstaViral AI
### Intelligent Video Analyser and Content Optimiser for Instagram Reels

InstaViral AI is a full-stack, AI-powered video analysis platform designed to help Indian Instagram Reels creators evaluate and improve the viral potential of their content.

It analyses uploaded videos using multimodal AI techniques, including audio transcription, visual frame analysis, facial emotion detection, and video structural metrics. The platform calculates a **Viral Readiness Score (0–100)** by comparing video features against viral benchmark vectors and generates actionable, language-aware recommendations.

---

## Key Features

- **Viral Readiness Score:** Calculates a score from 0–100 using cosine similarity against viral benchmark vectors.
- **Multimodal Video Analysis:** Evaluates audio, visual frames, facial emotions, and video structure.
- **Multilingual Audio Processing:** Transcribes Hindi, Marathi, English, and other supported Indian languages using Groq Whisper.
- **AI-Powered Visual Analysis:** Examines key video frames for lighting, composition, visual energy, and colour vibrancy.
- **Emotion Detection:** Analyses facial expressions, positive emotion, smile ratio, and emotion variation.
- **Hook & CTA Detection:** Evaluates opening hook strength, audio sentiment, and call-to-action presence.
- **AI Improvement Report:** Generates a structured report with specific suggestions for improving content.
- **Caption & Hashtag Generation:** Creates optimised captions and up to 15 relevant hashtags.
- **Posting Time Recommendation:** Suggests an ideal posting time for Indian audiences.
- **Interactive Dashboard:** Displays a virality gauge, feature radar chart, emotion timeline, and feature gap analysis.

---

## System Architecture

InstaViral AI follows a three-tier architecture.

| Layer | Technology | Responsibility |
|---|---|---|
| Presentation | Streamlit, Plotly | Video upload and interactive results dashboard |
| Application | FastAPI, Uvicorn | REST API and AI analysis orchestration |
| Data | MongoDB, Motor | Analysis jobs, results, and viral benchmarks |

### Application Workflow

1. User uploads an Instagram Reel through the Streamlit frontend.
2. FastAPI accepts the video and initiates background analysis.
3. The video processing module extracts audio and key frames.
4. AI modules analyse audio, visual content, facial emotions, and structural metrics.
5. A normalised 14-dimensional feature vector is generated.
6. Cosine similarity compares the extracted features with viral benchmark vectors.
7. The suggestion generator creates an improvement report, caption, hashtags, and posting-time recommendation.
8. Analysis results are stored in MongoDB and displayed on the Streamlit dashboard.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.11 |
| Frontend | Streamlit |
| Visualisation | Plotly |
| Backend | FastAPI, Uvicorn |
| Database | MongoDB, Motor |
| LLM & AI Inference | Groq API, Llama 3.1 8B, Llama 3.3 70B, Llama 4 Scout |
| Speech Recognition | Groq Whisper large-v3 |
| Video Processing | OpenCV, PySceneDetect, FFmpeg |
| Audio Analysis | librosa |
| Emotion Recognition | EmotiEffLib, ONNX |
| Machine Learning | Scikit-learn |

---

## AI Analysis Modules

| Module | Functionality |
|---|---|
| `video_processor.py` | Audio extraction, scene detection, optical flow, colour analysis, and music detection |
| `audio_analyzer.py` | Multilingual transcription, translation, sentiment, hook, and CTA analysis |
| `vision_analyzer.py` | Key-frame analysis using Groq Llama 4 Scout Vision |
| `emotion_analyzer.py` | Facial emotion classification and emotion metrics |
| `feature_extractor.py` | Generates the 14-dimensional feature vector and calculates cosine similarity |
| `holistic_analyzer.py` | Produces a contextual visual assessment of the video |
| `suggestion_generator.py` | Generates improvement reports, captions, hashtags, and posting recommendations |
| `analyzer.py` | Coordinates the analysis pipeline and stores the final results |

---

## 14-Feature Virality Scoring System

Each uploaded video is represented by a normalised 14-dimensional feature vector, with values ranging from 0 to 1.

The Viral Readiness Score is calculated using cosine similarity between the extracted video feature vector and the average viral benchmark vector, scaled to a 0–100 score.

| # | Feature | Analysis Source |
|---|---|---|
| 1 | Audio Sentiment | Groq Llama 3.1 8B |
| 2 | Hook Strength | Groq Llama 3.1 8B |
| 3 | CTA Presence | Hybrid LLM + Rule-Based Detection |
| 4 | Visual Energy | Groq Llama 4 Scout |
| 5 | Lighting Quality | Groq Llama 4 Scout |
| 6 | Frame Composition | Groq Llama 4 Scout |
| 7 | Colour Vibrancy | OpenCV HSV + Groq Vision |
| 8 | On-Screen Text | Groq Llama 4 Scout |
| 9 | Positive Emotion | EmotiEffLib ONNX |
| 10 | Emotion Variance | EmotiEffLib ONNX |
| 11 | Smile Ratio | EmotiEffLib ONNX |
| 12 | Cuts Per Minute | PySceneDetect |
| 13 | Motion Intensity | OpenCV Optical Flow |
| 14 | Music Presence | librosa BPM Analysis |

---

## Dashboard & Analysis Outputs

The results dashboard provides:

- Viral Readiness Score with performance label.
- 14-feature radar chart comparing the video against viral targets.
- Emotion timeline across the video duration.
- Feature gap analysis with Critical, Weak, OK, and Strong indicators.
- AI-generated improvement report with five structured sections.
- Holistic visual assessment with frame-specific observations.
- Full transcript with original-language text and English translation.
- Suggested caption and optimised hashtag pack.
- Recommended posting day and time.
- Key-frame scene descriptions.

---

## REST API Endpoints

The FastAPI backend exposes the following endpoints:

| Endpoint | Method | Description |
|---|---|---|
| `/api/video/upload` | POST | Upload and save a video |
| `/api/analyze` | POST | Trigger the AI analysis pipeline |
| `/api/results/{video_id}` | GET | Retrieve analysis status and results |
| `/api/benchmarks/{category}` | GET | Retrieve viral benchmark data by niche |
| `/health` | GET | Check backend health |

---

## Project Structure

```text
InstaViral-AI/
│
├── backend/
│   ├── main.py
│   ├── routers/
│   ├── services/
│   └── ...
│
├── frontend/
│   └── app.py
│
├── seed_benchmarks.py
├── requirements.txt
├── .env.example
├── .gitignore
├── SETUP_GUIDE.md
├── start.bat
└── README.md
```

*Note: The directory structure above is a high-level representation. Refer to the actual project files for the complete module structure.*

---

## Installation & Setup

### Prerequisites

- Python 3.11
- MongoDB Community Server 7.0
- Groq API Key
- FFmpeg

### 1. Clone the Repository

```bash
git clone https://github.com/shravani-jadhav/InstaViral-AI.git
cd InstaViral-AI
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Never commit your actual API keys or `.env` file to GitHub.

### 5. Seed Viral Benchmark Data

Run this command once to initialise the benchmark data:

```bash
python seed_benchmarks.py --mode manual
```

### 6. Start the Backend

Open the first terminal:

```bash
python -m uvicorn backend.main:app --reload --port 8000
```

Backend URL:

```text
http://localhost:8000
```

### 7. Start the Frontend

Open a second terminal:

```bash
python -m streamlit run frontend/app.py
```

### 8. Open the Application

Visit:

```text
http://localhost:8501
```

### Alternative: One-Click Startup

You can also double-click `start.bat` in the project directory to launch the backend and frontend automatically.

---

## Future Enhancements

- Real-time video analysis through a mobile application.
- Support for YouTube Shorts, Moj, and Josh.
- A/B testing to compare different versions of a Reel.
- Automated trend detection for trending audio and hooks.
- Historical tracking of creator performance and virality scores.
- Cloud deployment on AWS or Google Cloud.
- Niche-specific feature weighting for more specialised scoring.

---

## Project Information

**Project:** InstaViral AI – Intelligent Video Analyser and Content Optimiser for Instagram Reels

**Institution:** Dhole Patil College of Engineering, Pune

**Department:** Computer Engineering

**Academic Year:** 2025–2026

**Group:** 014

---

## Acknowledgements & References

- [Groq Documentation](https://console.groq.com/docs)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [PySceneDetect Documentation](https://www.scenedetect.com/)
- [EmotiEffLib](https://github.com/sb-ai-lab/EmotiEffLib)
- [librosa Documentation](https://librosa.org/)
- [Scikit-learn Documentation](https://scikit-learn.org/)

---

**InstaViral AI — Turning Reels into Data-Driven Content.**
:::