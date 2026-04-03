# AI-Driven Automated Recruitment and Interview Management System


# 👥 Team Members

| Name           | Roll Number |
| -------------- | ----------- |
| T. V. Sumathi  | 22491A0558  |
| M. V. Manvitha | 22491A0559  |
| V. Kousalya    | 22491A0560  |
| Y. Likhitha    | 22491A0564  |
| B. Ashok       | 22491A0571  |
| K. Prem Kumar  | 22491A0590  |

**Institution:** QIS College of Engineering
**Department:** Computer Science Engineering
**Academic Year:** 2025–2026

---

## 📌 Project Overview

The **AI-Driven Automated Recruitment and Interview Management System** is a web-based application developed using the Django framework that automates the recruitment process.
The system allows candidates to upload resumes, analyzes resume content using Artificial Intelligence and Natural Language Processing (NLP), automatically generates interview questions, records interview responses, and evaluates candidate performance.

This system helps organizations **reduce manual screening time and improve recruitment efficiency**.

---

# 🚀 Features

## 👤 Candidate Module

* Candidate registration and login
* Resume upload (PDF / DOCX)
* AI-based resume parsing
* Automatic interview question generation
* Online interview recording
* Interview video upload
* Candidate dashboard to track application status

## 👨‍💼 Admin Module

* Admin login
* View all candidates
* Download candidate resumes
* View interview videos
* Score candidate interview performance
* Accept or reject candidates
* Automatic email notification to candidates

---

# 🧠 Artificial Intelligence Features

The system integrates AI technologies to automate recruitment tasks:

* Resume text extraction
* Skill extraction using NLP
* AI-based interview question generation
* Interview evaluation based on:

  * Communication
  * Relevance
  * Confidence
* Candidate ranking using machine learning algorithms

---

# 🛠 Technologies Used

## Backend

* Python 3.8
* Django Framework

## Database

* MySQL

## Artificial Intelligence & NLP

* NLTK
* spaCy
* Scikit-learn

## Resume Processing

* pdfminer.six (PDF resume text extraction)
* python-docx (Word resume parsing)

## File Handling

* Pillow
* python-magic

## Form Handling

* django-crispy-forms

## Data Processing

* openpyxl

---

# 📂 Project Structure

```
AI-Driven-Automated-Recruitment-and-Interview-Management-System
│
├── analyzerapp
│   ├── ai
│   │   ├── resume_parser.py
│   │   ├── question_generator.py
│   │   └── scoring_model.py
│   │
│   ├── migrations
│   ├── templates
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   └── admin.py
│
├── media
│   ├── resumes
│   └── interviews
│
├── static
├── manage.py
└── requirements.txt
```

---

# ⚙️ Installation Guide

## 1️⃣ Clone the Repository

```
git clone https://github.com/yourusername/AI-Driven-Automated-Recruitment-and-Interview-Management-System.git
```

## 2️⃣ Navigate to the Project Directory

```
cd AI-Driven-Automated-Recruitment-and-Interview-Management-System
```

## 3️⃣ Install Required Libraries

```
pip install -r requirements.txt
```

## 4️⃣ Run Database Migrations

```
python manage.py migrate
```

## 5️⃣ Create Admin User

```
python manage.py createsuperuser
```

---

# ▶️ Running the Project

Start the Django development server using the following command:

```
python manage.py runserver
```

After running the command, the server will start and display:

```
Starting development server at http://127.0.0.1:8000/
```

Open your browser and go to:

```
http://127.0.0.1:8000
```

---

# 🔑 Admin Panel

To access the admin dashboard:

```
http://127.0.0.1:8000/admin
```

Login using the admin credentials created with:

```
python manage.py createsuperuser
```

---

# 🔄 System Workflow

1. Candidate registers in the system.
2. Candidate uploads resume.
3. AI extracts resume text and identifies skills.
4. System generates interview questions automatically.
5. Candidate records interview responses.
6. Interview video is uploaded to the system.
7. Admin reviews candidate details.
8. Admin assigns interview scores.
9. Candidate receives status notification via email.

---

# 🔒 Security Features

* CSRF protection
* Session-based authentication
* Secure file upload handling
* Email validation
* Role-based access control (Admin / Candidate)

---

# 🔮 Future Enhancements

* Real-time speech-to-text interview analysis
* Emotion detection during interviews
* AI-based candidate ranking
* Integration with LinkedIn profiles
* Cloud deployment using Docker and AWS

---


# 📜 License

This project is developed for **educational and academic purposes**.
