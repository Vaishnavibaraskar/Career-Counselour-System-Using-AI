<div align="center">

# 🎓 AI Career Counselor System

### AI-Powered Career Guidance & Skill Gap Analysis Platform

<p>
  <strong>Helping students discover suitable career paths through assessment, document analysis, and AI-powered recommendations.</strong>
</p>

<br>

![AI Career Counselor](docs/images/home.png)

<br>

</div>

---

## 📌 About the Project

**AI Career Counselor System** is an AI-powered web application designed to assist students in making informed career decisions.

The system combines:

* 🎯 Career interests
* 📝 Assessment performance
* 🧠 Analytical and personality responses
* 📄 Academic document information
* 📊 Domain-wise interest analysis
* 🤖 AI-powered career recommendations

Based on this information, the system provides personalized career guidance, recommended career paths, skill-gap analysis, and learning suggestions.

---

## ✨ Key Features

| Feature                   | Description                                          |
| ------------------------- | ---------------------------------------------------- |
| 🔐 User Authentication    | Secure registration, login and logout                |
| 📝 Career Assessment      | 15-question personalized assessment                  |
| 🎯 Interest Analysis      | Identifies areas of career interest                  |
| 🧠 Analytical Assessment  | Evaluates logical and domain-specific abilities      |
| 👤 Personality Assessment | Evaluates behavioral preferences                     |
| 📊 Domain Analysis        | Calculates domain-wise interest scores               |
| 📄 Document Processing    | Extracts information from uploaded documents         |
| 🔍 OCR                    | Extracts text from image-based documents             |
| 🤖 AI Recommendations     | Generates personalized career guidance using Groq AI |
| 📈 Skill Gap Analysis     | Identifies skills that may need improvement          |
| 📥 PDF Report             | Allows users to generate a career report             |

---

# 🖥️ Application Screenshots

## 🏠 Home Page

The home page introduces the AI Career Counselor system and provides navigation to the assessment and other modules.

<div align="center">

![Home Page](docs/images/home.png)

</div>

---

## 📝 Career Assessment

Users provide their academic information, career interests, and relevant document information before starting the assessment.

<div align="center">

![Career Assessment](docs/images/assessment.png)

</div>

---

## 🧠 Career Assessment Test

The system dynamically generates a **15-question assessment** based on the user's selected career-interest area.

<div align="center">

![Career Assessment Test](docs/images/test.png)

</div>

### Assessment Structure

| Category            | Questions |
| ------------------- | --------: |
| 🎯 Interest         |         5 |
| 🧠 Analytical       |         3 |
| 👤 Personality      |         4 |
| 📚 Domain Knowledge |         3 |
| **Total**           |    **15** |

---

## 📊 AI Career Results

After completing the assessment, the system presents the user's scores and AI-generated career recommendations.

<div align="center">

![AI Career Results](docs/images/result.png)

</div>

The result page provides:

* Interest score
* Analytical score
* Personality score
* Domain knowledge score
* Domain-wise interest analysis
* Career recommendations
* Reasons for recommendations
* Skill gaps
* Learning suggestions

---

## 🔐 Authentication

The application provides registration and login functionality for users.

<div align="center">

![Login](docs/images/login.png)

</div>

Passwords are stored using password hashing rather than plain-text storage.

---

# 🔄 System Workflow

```text
                    ┌──────────────────────┐
                    │        USER          │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Registration /     │
                    │       Login          │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Career Profile     │
                    │   & Interest Input   │
                    └──────────┬───────────┘
                               │
                    ┌──────────┴──────────┐
                    │                     │
                    ▼                     ▼
             ┌──────────────┐     ┌──────────────┐
             │  Assessment  │     │   Document   │
             │    Test      │     │   Processing │
             └──────┬───────┘     └──────┬───────┘
                    │                    │
                    │              OCR / PDF
                    │              Extraction
                    │                    │
                    └──────────┬─────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │  AI Recommendation   │
                    │      Engine           │
                    │      Groq API         │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Career Recommendation│
                    │ & Skill Gap Analysis │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │    PDF Career        │
                    │       Report         │
                    └──────────────────────┘
```

---

# 🤖 AI Recommendation Engine

The system uses the **Groq API** as its AI recommendation engine.

The AI receives relevant information such as:

```text
Academic Level
      +
Career Interests
      +
Assessment Scores
      +
Domain Interest Scores
      +
Extracted Document Information
      ↓
   Groq AI
      ↓
Career Recommendations
      +
Reasons
      +
Skill Gaps
      +
Learning Suggestions
```

This allows the system to provide recommendations that are personalized to the individual student's information.

---

# 📄 Document Processing & OCR

The system supports document-based information extraction.

### PDF Processing

PDF documents are processed using:

**pdfplumber**

### Image Processing

Image-based documents are processed using:

**Pillow + Tesseract OCR**

### Processing Flow

```text
Uploaded Document
       │
       ▼
 ┌───────────────┐
 │ PDF or Image? │
 └───────┬───────┘
         │
    ┌────┴─────┐
    ▼          ▼
  PDF        Image
    │          │
    ▼          ▼
pdfplumber  Tesseract OCR
    │          │
    └────┬─────┘
         ▼
    Extracted Text
         │
         ▼
      Groq AI
```

---

# 🎯 Supported Career Domains

The assessment currently supports the following areas:

* 💻 **Engineering / Technology**
* 🏥 **Medical / Healthcare**
* 💼 **Business / Management**
* ⚖️ **Law / Legal Studies**
* 🏛️ **Architecture / Design**
* 📖 **Arts / Humanities**
* 🌍 **Social Sciences**
* 💰 **Economics / Finance**
* 🌱 **Agriculture / Environmental Science**
* 👩‍🏫 **Education / Teaching**

---

# 🛠️ Technology Stack

### Frontend

* HTML5
* CSS3
* JavaScript
* Bootstrap

### Backend

* Python
* Flask

### Database

* MySQL
* Flask-SQLAlchemy
* PyMySQL

### Artificial Intelligence

* Groq API
* LLM-based career recommendation

### Document Processing

* pdfplumber
* Tesseract OCR
* Pillow

### Other Tools

* python-dotenv
* html2pdf
* Git
* GitHub

---

# 📂 Project Structure

```text
Career-Counselour-System-Using-AI/
│
├── app.py
│
├── backend/
│   ├── models/
│   │   └── user_model.py
│   │
│   ├── routes/
│   │   └── auth_routes.py
│   │
│   └── services/
│       └── grok_service.py
│
├── static/
│   └── css/
│       └── style.css
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── login.html
│   ├── signup.html
│   ├── assessment.html
│   ├── test.html
│   ├── result.html
│   └── about.html
│
├── docs/
│   └── images/
│       ├── home.png
│       ├── assessment.png
│       ├── test.png
│       ├── result.png
│       └── login.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

# ⚙️ Installation & Setup

## 1. Clone the Repository

```bash
git clone https://github.com/Vaishnavibaraskar/Career-Counselour-System-Using-AI.git
```

Move into the project directory:

```bash
cd Career-Counselour-System-Using-AI
```

---

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🗄️ Database Configuration

This application uses **MySQL**.

Create the database:

```sql
CREATE DATABASE career_counselor_db;
```

Make sure your MySQL server is running before starting the application.

---

# 🔑 Environment Configuration

Create a `.env` file in the project root:

```env
SECRET_KEY=your_secret_key
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=career_counselor_db
GROQ_API_KEY=your_groq_api_key
```

### ⚠️ Security Notice

**Never commit your `.env` file or API key to GitHub.**

Keep all credentials private.

---

# 🔍 OCR Configuration

The application uses **Tesseract OCR** for extracting text from image documents.

Make sure Tesseract OCR is installed on your computer and configured correctly for `pytesseract`.

---

# ▶️ Run the Application

Activate your virtual environment:

```bash
venv\Scripts\activate
```

Then run:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

# 👨‍🎓 How the System Works for a Student

### Step 1 — Create an Account

Register using your name, email, and password.

### Step 2 — Login

Login to access the career assessment.

### Step 3 — Enter Career Information

Provide your academic level and career interests.

### Step 4 — Upload Document

Upload a relevant PDF/image document if required.

### Step 5 — Complete Assessment

Answer the dynamically generated 15 questions.

### Step 6 — View Analysis

The system calculates the assessment scores and domain interests.

### Step 7 — Get AI Recommendations

The AI recommendation engine generates personalized career guidance.

### Step 8 — Download Report

Generate the final career analysis as a PDF.

---

# 📊 Assessment Scoring

The assessment evaluates four major areas:

```text
┌────────────────────────────┐
│       Career Assessment    │
├────────────────────────────┤
│ 🎯 Interest       5 Q      │
│ 🧠 Analytical     3 Q      │
│ 👤 Personality    4 Q      │
│ 📚 Domain         3 Q      │
├────────────────────────────┤
│ Total             15 Q     │
└────────────────────────────┘
```

The scores are normalized and presented visually on the result page.

---

# 🔐 Security Features

The project includes:

* 🔒 Password hashing
* 🔑 Environment-based API configuration
* 🛡️ Session-based authentication
* 🚫 `.gitignore` for sensitive local files
* 🔐 Database authentication

---

# 🚀 Future Scope

The system can be further enhanced with:

* 📌 Machine-learning-based career prediction
* 📌 Advanced resume parsing
* 📌 Automated skill extraction
* 📌 Job-market trend analysis
* 📌 Personalized learning roadmaps
* 📌 Career recommendation history
* 📌 Student progress dashboard
* 📌 Cloud deployment
* 📌 Integration with educational platforms
* 📌 More advanced adaptive testing

---

# 🎓 Project Objective

The primary objective of this project is to develop an **AI-assisted career counseling platform** that helps students make better-informed career decisions.

By combining assessment, document processing, interest analysis, and AI-generated recommendations, the system aims to provide students with a personalized career guidance experience.

---

# 🌟 Why This Project?

Traditional career counseling may not always provide personalized guidance to every student.

This system attempts to make career guidance:

**Personalized → Data-Informed → AI-Assisted → Accessible**

---

# 👩‍💻 Technologies Used

```text
Python
   │
   ├── Flask
   ├── SQLAlchemy
   ├── PyMySQL
   ├── pdfplumber
   ├── Pillow
   ├── Tesseract OCR
   └── Groq API

Frontend
   │
   ├── HTML
   ├── CSS
   ├── JavaScript
   └── Bootstrap

Database
   │
   └── MySQL
```

---

# 📜 License

This project was developed as an academic project for educational and demonstration purposes.

---

<div align="center">

### 🎓 AI Career Counselor System

**Empowering students to make informed career decisions with AI.**

<br>

⭐ **If you find this project useful, consider giving the repository a star!**

</div>

