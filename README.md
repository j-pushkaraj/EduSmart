<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:090a0f,55:111827,100:1e293b&height=175&section=header&text=EduSmart&fontSize=38&fontColor=f8fafc&fontAlignY=42&desc=AI-Proctored%20Assessments%20and%20Adaptive%20Remedial%20Learning&descColor=94a3b8&descAlignY=66&descSize=15&animation=fadeIn" width="100%" alt="EduSmart Banner" />

  <br />

  <!-- Tech Stack Badges -->
  <p>
    <img src="https://img.shields.io/badge/Python-3.10%2B-1E293B?logo=python&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Python" />
    <img src="https://img.shields.io/badge/Flask-3.1.1-1E293B?logo=flask&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Flask" />
    <img src="https://img.shields.io/badge/YOLOv8-Ultralytics-1E293B?logo=yolo&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="YOLOv8" />
    <img src="https://img.shields.io/badge/MediaPipe-Face%20Mesh-1E293B?logo=google&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="MediaPipe" />
    <img src="https://img.shields.io/badge/Google%20Gemini-2.5%20%20%202.0%20Flash-1E293B?logo=googlegemini&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Google Gemini" />
    <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-1E293B?logo=opencv&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="OpenCV" />
    <img src="https://img.shields.io/badge/SQLAlchemy-SQLite-1E293B?logo=sqlite&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="SQLAlchemy SQLite" />
  </p>

  <!-- GitHub Dynamic Badges -->
  <p>
    <img src="https://img.shields.io/github/stars/j-pushkaraj/EduSmart?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="GitHub Stars" />
    <img src="https://img.shields.io/github/forks/j-pushkaraj/EduSmart?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="GitHub Forks" />
    <img src="https://img.shields.io/github/repo-size/j-pushkaraj/EduSmart?style=flat-square&labelColor=090A0F&color=1E293B" alt="Repo Size" />
    <img src="https://img.shields.io/github/last-commit/j-pushkaraj/EduSmart?style=flat-square&labelColor=090A0F&color=1E293B" alt="Last Commit" />
  </p>

  <!-- Quick Anchor Nav Bar -->
  <p>
    <a href="#overview"><strong>Overview</strong></a> •
    <a href="#features"><strong>Features</strong></a> •
    <a href="#architecture"><strong>Architecture</strong></a> •
    <a href="#tech-stack"><strong>Tech Stack</strong></a> •
    <a href="#getting-started"><strong>Getting Started</strong></a> •
    <a href="#structure"><strong>Structure</strong></a> •
    <a href="#routes"><strong>Routes</strong></a>
  </p>
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="overview"></a>
## Overview

**EduSmart** is a full-stack **AI-proctored online examination and adaptive remedial learning platform** built with Flask, Computer Vision, and Google Gemini. It unifies classroom management, real-time exam integrity monitoring, and post-test personalized remediation into a single closed-loop learning workflow.

- **During Assessments:** Streams webcam frames every `1.5s` to a Flask backend powered by **YOLOv8n** (`yolov8n.pt`) and **MediaPipe Face Mesh** to detect candidate absence, multiple people, mobile phones, and off-screen eye gaze — issuing debounced warnings and auto-submitting after 5 violations.
- **After Assessments:** Diagnoses incorrect and unattempted questions using **Google Gemini (`gemini-2.5-flash` & `gemini-2.0-flash`)** to extract weak topics, generate concise 5-bullet study notes, curate **YouTube Data API v3** video lessons with 2-line AI summaries, and build customized follow-up MCQ assignments that track measurable mastery improvement.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="features"></a>
## Key Features

| Pillar | Capability | Implementation Details |
| :--- | :--- | :--- |
| 🛡️ **Real-Time AI Proctoring** | Live Webcam Integrity Engine | Streams base64 JPEG frames to `/student/analyze_frame`; runs `YOLOv8n` (`person`, `cell phone`) and `MediaPipe Face Mesh` eye-gaze checks with `ProctoringLog` persistence and 5-strike auto-submit. |
| 🧠 **Gemini Weak-Topic Remediation** | Automated Post-Test Diagnostics | Uses `gemini-2.5-flash` to identify granular weak concepts for missed questions and synthesize 5-bullet intuitive revision notes persisted per `Topic`. |
| 🎬 **Smart Video Curation** | YouTube API + AI Executive Summaries | Queries YouTube Data API v3 for top topic tutorials, embeds video previews, and summarizes educational value in 2 lines via Gemini (`RecommendedVideo`). |
| 🎯 **Adaptive Follow-Up Quizzes** | Targeted Mastery Verification | Generates fresh per-topic remedial MCQs (`gemini-2.0-flash`) complete with difficulty labels and AI hints (`FollowupAssignment`), then computes post-remediation improvement scores. |
| 🏫 **Classroom & Exam Arena** | End-to-End Assessment Workflow | Join-code classrooms, chapter hierarchies, timed tests with live countdown, AJAX answer auto-save, mark-for-review navigator, and question palette status tracking. |
| 📊 **Educator Analytics Suite** | Class & Test Performance Intelligence | Computes average/high/low scores, learner categorization (`Fast`, `Average`, `Slow`), non-attempt tracking, improvement deltas, and remaining weak topics across the cohort. |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="architecture"></a>
## System Architecture

```mermaid
flowchart TD
    subgraph Client["Client Layer (Browser + Bootstrap 5)"]
        Landing["Landing & Auth Portal"]
        StudentUI["Student Test Arena & Review UI"]
        Webcam["Webcam Canvas Streamer (1.5s interval)"]
        TeacherUI["Teacher Class & Analytics Dashboard"]
    end

    subgraph FlaskApp["Flask Backend (app.py + Blueprints)"]
        AuthBP["auth_bp (/login, /signup, /logout)"]
        StudentBP["student_bp (/student/*)"]
        TeacherBP["teacher_bp (/teacher/*)"]
        ORM[("SQLite + SQLAlchemy ORM - edusmart.db")]
    end

    subgraph AIVision["AI, Vision & External Services"]
        YOLO["YOLOv8n Object Detector (yolov8n.pt)"]
        FaceMesh["MediaPipe Face Mesh (Eye Gaze)"]
        Gemini["Google Gemini API (2.5-flash & 2.0-flash)"]
        YouTube["YouTube Data API v3"]
    end

    Landing --> AuthBP
    StudentUI -->|AJAX Save and Submit| StudentBP
    Webcam -->|POST /student/analyze_frame| StudentBP

    StudentBP -->|Decode Frame - OpenCV| YOLO
    StudentBP -->|Facial Landmarks| FaceMesh
    YOLO -->|Person and Phone Alerts| StudentBP
    FaceMesh -->|Gaze Deflection Check| StudentBP

    StudentBP -->|Missed Questions| Gemini
    Gemini -->|Topics, Notes and Follow-Up MCQs| StudentBP
    StudentBP -->|Topic Search| YouTube
    YouTube -->|Video Metadata| StudentBP
    StudentBP -->|Summarize Video| Gemini

    AuthBP --> ORM
    StudentBP -->|Logs, Attempts and Follow-Ups| ORM
    TeacherBP -->|Cohort Reports and Metrics| ORM
    ORM --> TeacherUI

    style Client fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
    style FlaskApp fill:#111827,stroke:#818cf8,stroke-width:1.5px,color:#f8fafc
    style AIVision fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
    style ORM fill:#0b1120,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc
    style YOLO fill:#171c2b,stroke:#a5b4fc,stroke-width:1.5px,color:#f8fafc
    style FaceMesh fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
    style Gemini fill:#111827,stroke:#818cf8,stroke-width:1.5px,color:#f8fafc
    style YouTube fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Web Framework** | ![Flask](https://img.shields.io/badge/Flask-3.1.1-1E293B?logo=flask&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) ![Jinja2](https://img.shields.io/badge/Jinja2-3.1.6-1E293B?logo=jinja&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Blueprint-modular HTTP server, templating, and REST/AJAX endpoints |
| **Auth & Forms** | ![Flask-Login](https://img.shields.io/badge/Flask--Login-0.6.3-1E293B?style=flat-square&labelColor=090A0F) ![WTForms](https://img.shields.io/badge/Flask--WTF-1.2.2-1E293B?style=flat-square&labelColor=090A0F) | Role-based session management (`student` / `teacher`) and form handling |
| **Database & Migrations** | ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0.41-1E293B?logo=sqlalchemy&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) ![SQLite](https://img.shields.io/badge/SQLite-Flask--Migrate-1E293B?logo=sqlite&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Relational schema for users, classes, tests, proctoring logs, analytics, and follow-ups |
| **Computer Vision** | ![YOLOv8](https://img.shields.io/badge/Ultralytics-YOLOv8n-1E293B?logo=yolo&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) ![OpenCV](https://img.shields.io/badge/OpenCV-cv2-1E293B?logo=opencv&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) ![MediaPipe](https://img.shields.io/badge/MediaPipe-Face%20Mesh-1E293B?style=flat-square&labelColor=090A0F) | Real-time person/phone detection and 3D eye-gaze tracking on webcam frames |
| **Generative AI** | ![Gemini](https://img.shields.io/badge/Google%20GenAI-Gemini%202.5%20%20%202.0%20Flash-1E293B?logo=googlegemini&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Weak-topic extraction, revision notes, video summaries, and remedial MCQ synthesis |
| **Media & HTTP** | ![YouTube](https://img.shields.io/badge/YouTube-Data%20API%20v3-1E293B?logo=youtube&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) ![Requests](https://img.shields.io/badge/Requests-HTTP-1E293B?style=flat-square&labelColor=090A0F) | Curated educational video lookup for weak topics |
| **Frontend UI** | ![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.2-1E293B?logo=bootstrap&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) ![JavaScript](https://img.shields.io/badge/JavaScript-Canvas%20%26%20Fetch-1E293B?logo=javascript&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Responsive exam arena, countdown timer, webcam capture, and educator analytics |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## Getting Started

### Prerequisites
- **Python 3.10+**
- Webcam-enabled browser (for live exam proctoring)
- A **Google Gemini API Key** ([Google AI Studio](https://aistudio.google.com/))
- A **YouTube Data API v3 Key** ([Google Cloud Console](https://console.cloud.google.com/))

### 1. Clone the Repository
```bash
git clone https://github.com/j-pushkaraj/EduSmart.git
cd EduSmart
```

### 2. Create & Activate a Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate      # macOS / Linux
# venv\Scripts\activate       # Windows
```

### 3. Install Dependencies
Install the core web packages from `requirements.txt`, plus the AI, vision, and migration packages imported by `app.py` and `routes/student.py`:
```bash
pip install --upgrade pip
pip install -r requirements.txt
pip install Flask-Migrate python-dotenv requests opencv-python numpy mediapipe ultralytics google-genai
```

### 4. Configure Environment Variables
Create a `.env` file in the repository root:
```env
GEMINI_API_KEY=your_gemini_api_key_here
YOUTUBE_API_KEY=your_youtube_data_api_v3_key_here
```

### 5. Launch the Application
`app.py` automatically creates SQLite tables (`edusmart.db`) on startup:
```bash
python app.py
```
Open your browser at **`http://127.0.0.1:5000`**.

> [!NOTE]
> `yolov8n.pt` (pre-trained Ultralytics YOLOv8 nano weights) is included in the repository root and loaded lazily on the first proctoring frame.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="structure"></a>
## Project Structure

```text
EduSmart/
├── app.py                              # Flask app setup, SQLite/Migrate/Login init & blueprints
├── extensions.py                       # Shared SQLAlchemy & LoginManager instances
├── models.py                           # 17 ORM models (User, Class, Test, ProctoringLog, Topic, FollowupAssignment, ...)
├── requirements.txt                    # Core Flask & SQLAlchemy dependencies
├── yolov8n.pt                          # Pre-trained YOLOv8 nano weights for proctoring
├── migrations/                         # Alembic / Flask-Migrate schema migrations
│   └── versions/
│       └── 22fca83fb8e0_initial_migration.py
├── routes/
│   ├── auth.py                         # Signup, login, logout (role-based redirect)
│   ├── student.py                      # Exam arena, AJAX saving, YOLO/MediaPipe proctoring, Gemini remediation
│   └── teacher.py                      # Class/chapter/test CRUD & detailed cohort analytics
├── static/
│   ├── css/                            # base.css, landing.css, login.css, signup.css
│   └── videos/
│       └── landing_video.mp4           # Hero landing background video
└── templates/
    ├── base.html                       # Master layout
    ├── landing.html                    # Public homepage
    ├── login.html / signup.html        # Authentication views
    ├── student/                        # dashboard, class_detail, start_test, review_test, followup_assignment
    └── teacher/                        # dashboard, create_class, view_class, create_chapter, create_test,
                                        # manage_test, class_students, class_analytics, test_analytics,
                                        # followup_analytics, student_report, view_students
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="routes"></a>
## Routes & Database Modules

<details>
<summary><strong>Click to expand Blueprint Routes & Core Data Models</strong></summary>

### Application Routes

| Blueprint | Endpoint | Methods | Description |
| :--- | :--- | :--- | :--- |
| **Core** | `/` | `GET` | Public landing page |
| **Auth** | `/signup`, `/login`, `/logout` | `GET`, `POST` | Account registration, login (username or email), role-based redirect |
| **Student** | `/student/dashboard` | `GET` | Enrolled classes and per-test attempt status |
| **Student** | `/student/join_class` | `POST` | Join a classroom using a unique `join_code` |
| **Student** | `/student/class/<class_id>` | `GET` | View class chapters, tests, and assignments |
| **Student** | `/student/start_test/<test_id>/<question_index>` | `GET`, `POST` | Timed proctored test arena with navigator & timer |
| **Student** | `/student/ajax_save_answer/<test_id>/<question_index>` | `POST` | Asynchronous save, mark-for-review, clear, and submit |
| **Student** | `/student/analyze_frame` | `POST` | YOLOv8n + MediaPipe frame analysis, logging & 5-strike auto-submit |
| **Student** | `/student/review_test/<attempt_id>` | `GET` | Gemini weak-topic extraction, 5-bullet notes & YouTube curation |
| **Student** | `/student/mark_review_done/<attempt_id>` | `POST` | Record completed topic reviews in `StudentReview` |
| **Student** | `/student/followup_assignment/<attempt_id>` | `GET`, `POST` | Generate & grade adaptive Gemini follow-up MCQs |
| **Teacher** | `/teacher/dashboard` | `GET` | Overview of classes created by the educator |
| **Teacher** | `/teacher/class/create` | `GET`, `POST` | Create a new classroom with a unique join code |
| **Teacher** | `/teacher/class/<class_id>` | `GET` | Class roster, chapters, and test score summaries |
| **Teacher** | `/teacher/class/<class_id>/create_chapter` | `GET`, `POST` | Add curriculum chapters to a class |
| **Teacher** | `/teacher/chapter/<chapter_id>/create_test` | `GET`, `POST` | Schedule a test with start/end windows, duration & max score |
| **Teacher** | `/teacher/test/<test_id>/manage` | `GET`, `POST` | Add, edit (`/question/<id>/edit`), or delete (`/question/<id>/delete`) MCQs |
| **Teacher** | `/teacher/class/<class_id>/students` | `GET` | Per-student attempt totals, average scores, weak & strong topics |
| **Teacher** | `/teacher/class/<class_id>/analytics` | `GET` | Class-level average score, weakest topic & non-attempt list |
| **Teacher** | `/teacher/test/<test_id>/analytics` | `GET` | Full cohort report: learner tiers, follow-up improvement & weak topics |

### Key SQLAlchemy Models (`models.py`)
`User` • `Class` • `StudentClass` • `Chapter` • `Test` • `Question` • `TestAttempt` • `StudentAnswer` • `Assignment` • `AssignmentSubmission` • `StudentAnalytics` • `ProctoringLog` • `StressLog` • `ProctoringSummary` • `Topic` • `FollowupAssignment` • `RecommendedVideo` • `TopicNote` • `TopicTrick` • `StudentReview`

</details>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

## Author

<div align="center">
  <strong>Pushkaraj Joshi</strong><br />
  <a href="https://github.com/j-pushkaraj">
    <img src="https://img.shields.io/badge/GitHub-j--pushkaraj-1E293B?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Pushkaraj Joshi GitHub" />
  </a>

  <br /><br />
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/footer.svg" width="100%" alt="EduSmart Footer" />
</div>
