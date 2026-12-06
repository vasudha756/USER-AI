# Student AI – College Assistance System

## Project Description
Student AI is an AI-powered college assistance system designed to help students get information about college admissions, examinations, placements, and college policies. It provides quick and relevant answers to student queries.

## Features
- Admission information and guidance
- Examination-related information
- Placement and career assistance
- College policy question answering
- AI-based student query handling
- Docker support for application deployment

## Technologies Used
- Python
- AI and LangChain/LangGraph
- FastAPI
- HTML, CSS, JavaScript
- Docker
- Git and GitHub

## Project Structure

```text
user_ai/
│
├── data/
├── docs/
├── src/
├── tests/
├── requirements.txt
├── Dockerfile
├── text_ai.py
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Dishalohar/user-ai-project.git
```

### 2. Open Project Folder

```bash
cd user-ai-project
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

Linux / Cloud Shell:

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

## Run the Project

Run the appropriate Python application file:

```bash
python text_ai.py
```

## Docker Deployment

Build the Docker image:

```bash
docker build -t user_ai .
```

Run the container:

```bash
docker run -d --name student-ai -p 8000:8000 user_ai
```

## Project Objective

The main objective of this project is to simplify communication between students and college departments by providing quick access to useful academic and administrative information.

## Future Enhancements
- Student login and registration
- Voice-based question answering
- Real-time college notifications
- Improved AI-based responses

## Author
**Disha Dattatraya Lohar**

BCA Final Year Student

## Conclusion
Student AI makes college information more accessible and helps students get answers to their academic and administrative questions through an AI-powered assistance system.
