# Lazy Learning

An AI-powered personalized micro-learning platform that allows users to create their own AI teachers and learn topics through personalized lessons.

Users can create an AI teacher by uploading a character image, selecting a predefined AI voice, and providing a topic to learn. The system generates educational lesson content and converts it into speech.

The long-term goal is to create an interactive learning experience where an AI character teaches users through voice and animation.

> **Project Status:** In Development — Django backend prototype.

> **Project Type:** Learning and Portfolio Project.

---

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Solution](#solution)
3. [Project Objectives](#project-objectives)
4. [Features](#features)
5. [Application Workflow](#application-workflow)
6. [Business Rules](#business-rules)
7. [Technology Stack](#technology-stack)
8. [Project Structure](#project-structure)
9. [Database Design](#database-design)
10. [Getting Started](#getting-started)
11. [Development Roadmap](#development-roadmap)
12. [Documentation](#documentation)

---

## Problem Statement

Traditional online learning platforms generally provide the same learning content to many users.

Some learners find it difficult to stay interested when learning through long videos, text-based tutorials, or traditional study materials.

There is an opportunity to make learning more engaging through personalized AI-generated lessons, voice-based explanations, and visual teaching characters.

## Solution

Lazy Learning aims to provide a personalized AI learning experience.

Users can create their own AI teachers by:

1. Providing a teacher name.
2. Uploading a character or teacher image.
3. Selecting a predefined AI voice.
4. Entering a topic they want to learn.
5. Selecting their learning level.

The application generates educational lesson content based on the selected topic and learning level.

The generated lesson can then be converted into speech using a Text-to-Speech (TTS) service.

In future versions, the character image will be animated and synchronized with the generated speech.

---

## Project Objectives

- Make learning more interactive and engaging.
- Allow users to create personalized AI teachers.
- Generate educational content using AI.
- Support different learning levels.
- Convert generated lessons into speech.
- Provide a visual teaching experience using character images.
- Track lessons and learning progress.
- Introduce quizzes and assessments in future versions.

---

## Features

### Core Features — Version 1

- [x] Django project setup.
- [x] Django applications setup.
- [x] Teacher model creation.
- [x] Teacher image upload.
- [x] Teacher management through Django Admin.
- [ ] User registration and login.
- [ ] Create, update, view, and delete AI teachers.
- [ ] Select predefined AI voices.
- [ ] Enter learning topics.
- [ ] Select learning difficulty or skill level.
- [ ] Generate lesson content using an AI API.
- [ ] Convert lesson text into speech using a TTS API.
- [ ] Display generated lessons.

### Advanced Features — Future Enhancements

- [ ] Animated AI teaching characters.
- [ ] Lip-sync between character animation and generated speech.
- [ ] Multiple AI teachers.
- [ ] Different teaching personalities and styles.
- [ ] Interactive quizzes.
- [ ] Learning progress tracking.
- [ ] Lesson history.
- [ ] Personalized learning recommendations.
- [ ] Support for multiple languages.

---

## Application Workflow

The expected application workflow is:

1. The user registers or logs in.
2. The user creates a personalized AI teacher.
3. The user uploads a teacher or character image.
4. The user selects a predefined AI voice.
5. The user enters a topic they want to learn.
6. The user selects their learning level.
7. The application sends the information to an AI service.
8. The AI service generates lesson content.
9. The generated text is sent to a Text-to-Speech service.
10. The application displays the lesson and provides generated audio.
11. In future versions, an animated character will teach the lesson.

---

## Business Rules

| ID | Business Rule |
|---|---|
| BR-01 | Each registered user can manage their own AI teachers. |
| BR-02 | A teacher must have a name and an uploaded image. |
| BR-03 | Users select an available predefined voice for their AI teacher. |
| BR-04 | Users do not upload voice recordings as part of the initial version. |
| BR-05 | Lesson content is generated based on the selected topic and learning level. |
| BR-06 | Generated lesson content is converted into speech through an authorized TTS service. |
| BR-07 | Users should only be able to access their own private teachers and lessons. |
| BR-08 | Long-running AI and audio-generation tasks should not block normal application requests. |
| BR-09 | Character images and voices must be original, licensed, or used with appropriate authorization. |
| BR-10 | Generated lessons should be associated with the user and the relevant AI teacher. |

---

## Technology Stack

### Currently Implemented

- Python
- Django
- SQLite (default development database)
- HTML
- Git and GitHub

### Planned Backend Technologies

- Django REST Framework
- PostgreSQL
- Django Authentication
- Python APIs

### Planned Frontend Technologies

- HTML
- CSS
- JavaScript
- React.js

### Planned AI Integrations

- Large Language Model (LLM) API for lesson generation.
- Text-to-Speech (TTS) API for speech generation.
- Image-to-video or talking-avatar API for character animation.
- FFmpeg for audio/video processing.

### Additional Technologies — When Required

- Celery for background task processing.
- Redis as a message broker.
- Postman for API testing.
- Pytest for automated testing.
- Docker for containerization.
- GitHub Actions for CI/CD.

---

## Project Structure

The current Django project is organized into separate applications.

```text
Lazy-Learning/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── accounts/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   └── ...
│
├── teachers/
│   ├── migrations/
│   ├── templates/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
│
├── lessons/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   └── ...
│
├── media/
│   └── teachers/
│       └── images/
│
├── manage.py
├── db.sqlite3
├── README.md
└── SRS.md
```

*Note: This represents the intended project organization. Some files and directories will be added as development progresses.*

---

## Database Design

The following are the main planned database entities.

| Table | Purpose |
|---|---|
| User | Stores registered user information. |
| Teacher | Stores AI teacher details, image, selected voice, and owner. |
| Lesson | Stores lesson information, topic, learning level, and generated content. |
| LessonAudio | Stores generated audio information and its associated lesson. |
| Quiz | Stores questions and assessments associated with lessons. |
| UserProgress | Tracks user learning progress and completed lessons. |

### Relationships

- One User can have multiple Teachers.
- One User can have multiple Lessons.
- One Teacher can be associated with multiple Lessons.
- One Lesson can have multiple audio files or generated versions.
- One Lesson can have multiple Quiz questions.
- One User can have multiple Progress records.

The database design will evolve as new features are implemented.

---

## Getting Started

### Prerequisites

- Python 3.11 or later.
- pip.
- Git.
- VS Code or another Python-compatible editor.

### Setup — Windows PowerShell

**1. Clone the repository**

```powershell
git clone <your-github-repository-url>
cd Lazy-Learning
```

**2. Create a virtual environment**

```powershell
python -m venv venv
```

**3. Activate the virtual environment**

```powershell
venv\Scripts\activate
```

**4. Install dependencies**

```powershell
pip install django Pillow
```

**5. Apply database migrations**

```powershell
python manage.py makemigrations
python manage.py migrate
```

**6. Create an administrator account**

```powershell
python manage.py createsuperuser
```

**7. Start the development server**

```powershell
python manage.py runserver
```

Open the application:

```text
http://127.0.0.1:8000/
```

Django Admin:

```text
http://127.0.0.1:8000/admin/
```

---

## Development Roadmap

- [x] Project idea and initial planning.
- [x] Django project setup.
- [x] Create accounts, teachers, and lessons applications.
- [x] Create Teacher model.
- [x] Configure teacher image upload.
- [x] Register Teacher model in Django Admin.
- [ ] Display AI teachers on a webpage.
- [ ] Implement teacher CRUD operations.
- [ ] Implement user registration and login.
- [ ] Implement lesson model and lesson management.
- [ ] Integrate AI lesson generation.
- [ ] Integrate Text-to-Speech.
- [ ] Develop REST APIs using Django REST Framework.
- [ ] Integrate React frontend.
- [ ] Add quizzes and learning progress.
- [ ] Integrate animated teaching characters.
- [ ] Add automated tests.
- [ ] Deploy the application.

---

## Documentation

- [Software Requirements Specification (SRS)](SRS.md)

---

## Author

**Chandan Nayak**

Lazy Learning is being developed as a portfolio project to gain practical experience in Python, Django, backend development, API integration, and AI-powered application development.