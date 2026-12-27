# AI-Powered Institutional Task Management & Governance System

An AI-powered web-based **Institutional Task Management System** developed to manage, assign, track, monitor, and analyze academic and administrative tasks within an educational institution.

The system combines a centralized institutional task management platform with an **AI Agent powered by Ollama (Gemma 3)**, enabling users to interact with institutional data through natural language.

The AI Agent integrates with the existing Flask application and MySQL database to retrieve relevant institutional information, answer user queries, and provide insights into faculty activities, task assignments, pending tasks, and task progress.

The platform provides role-based access to **Institutional Leadership, HODs, and Faculty**, ensuring structured task governance, accountability, and institutional visibility.

---

## Features

### 1. AI-Powered Institutional Assistant

- AI Agent integration using Ollama and Gemma 3.
- Natural-language interaction with institutional data.
- Database-driven retrieval of faculty information.
- Access to institutional task information.
- Retrieval of task statistics and progress details.
- AI-generated responses based on institutional database records.
- Integration of a locally running Large Language Model (LLM).

### 2. Role-Based Authentication

The system supports different levels of institutional access:

- Principal
- Vice-Principal
- Deans
- HOD
- Faculty

### 3. Task Management

- Create institutional tasks.
- Assign tasks to responsible faculty or departments.
- Set task deadlines and due dates.
- Add task descriptions and instructions.
- Update task status and details.
- Monitor task completion.

### 4. Department-Based Management

- HODs can manage tasks related to their departments.
- Faculty can view and work on assigned tasks.
- Institutional Leadership can monitor institution-level tasks.
- Department-specific task management and monitoring.

### 5. Task Communication

- Faculty can communicate regarding assigned tasks.
- Previous messages related to a task can be viewed.
- Maintain task-related communication records.

### 6. Task Monitoring

- Track task details and deadlines.
- Monitor ongoing and completed tasks.
- View task progress.
- Maintain task-related records.

### 7. Audit / History Management

- Maintains historical records of task changes.
- Tracks updates made to institutional tasks.
- Provides visibility into task-related activities.

### 8. Email Support

- Flask-Mail integration.
- Support for sending system emails and notifications.

---

## AI Agent Integration

The system integrates an AI Agent using **Ollama with Gemma 3**, allowing users to interact with institutional information using natural-language queries.

### AI Integration Architecture

```text
              User Query
                  |
                  ▼
          AI Assistant Interface
                  |
                  ▼
             Flask Backend
                  |
                  ▼
             Ollama API
                  |
                  ▼
              Gemma 3
                  |
                  ▼
        Query Understanding
                  |
                  ▼
       Python Database Functions
                  |
                  ▼
             MySQL Database
                  |
                  ▼
          Retrieved Information
                  |
                  ▼
          AI-Generated Response
                  |
                  ▼
              User
```

### AI Agent Responsibilities

- Understand user queries in natural language.
- Identify the institutional information required.
- Retrieve relevant information through Python database functions.
- Access faculty and task-related information.
- Generate understandable responses using the LLM.

The AI integration aims to reduce the need for users to manually navigate multiple pages to obtain institutional information.

---

## User Roles

### Institutional Leadership

The following roles operate at the institutional leadership level:

- Principal
- Vice-Principal
- Deans

They can:

- Create institutional-level tasks.
- Assign tasks to departments or responsible personnel.
- Monitor institutional tasks.
- View task-related information.
- Track task progress and deadlines.
- Review task updates.

### HOD

The HOD manages tasks within their department and can:

- Create department-level tasks.
- Assign tasks to faculty.
- Monitor departmental tasks.
- Update relevant tasks.
- Communicate regarding tasks.

### Faculty

Faculty members can:

- View assigned tasks.
- View task details.
- Work on assigned tasks.
- Provide task-related updates.
- Communicate regarding tasks.

---

## Technology Stack

### Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap / Custom CSS
- Jinja2

### Backend

- Python
- Flask
- Flask-WTF
- Flask-Mail
- REST APIs

### Database

- MySQL
- PyMySQL

### Artificial Intelligence

- Ollama
- Gemma 3 (4B)
- Ollama REST API
- Large Language Models (LLMs)
- Python-based database integration

### Other Technologies

- CKEditor
- Select2
- Git & GitHub

---

## System Architecture

```text
       Institutional Leadership
      Principal | Vice-Principal
                 | Deans
                  |
                  ▼
                 HODs
        Department Management
                  |
                  ▼
                Faculty
           Assigned Tasks
                  |
                  ▼
          Flask Web Application
                  |
       ┌──────────┼───────────┐
       |          |           |
       ▼          ▼           ▼
 Authentication  Task       Communication
                  Management
       |          |           |
       └──────────┼───────────┘
                  |
                  ▼
             MySQL Database
                  |
       ┌──────────┴──────────┐
       |                     |
       ▼                     ▼
  Institutional         Task History
      Data               and Records
       |
       ▼
     AI Agent
       |
       ▼
   Ollama / Gemma 3
       |
       ▼
 Natural Language Responses
```

---

## Role-Based Access Control

The system uses role-based access control according to the responsibilities of each user.

```text
        Institutional Leadership
       ┌──────────┬───────────┐
       |          |           |
   Principal  Vice-Principal  Deans
       |          |           |
       └──────────┴───────────┘
                  |
                  ▼
                 HOD
                  |
                  ▼
                Faculty
```

The **Principal, Vice-Principal, and Deans** operate at the institutional level, while the **HOD** manages department-level activities and Faculty members work on assigned tasks.

Access to tasks and operations is determined based on the user's role and, where applicable, department.

---

## Task Workflow

```text
          Create Task
               |
               ▼
          Assign Task
               |
               ▼
   Responsible Department / Faculty
               |
               ▼
        Task Work / Updates
               |
               ▼
         Task Monitoring
               |
               ▼
       Completion / Review
```

---

## Database

The system uses **MySQL** for storing application data.

Important data includes:

- Faculty and user information.
- Department information.
- Institutional tasks.
- Task details and descriptions.
- Due dates.
- Task creators and assignees.
- Task history.
- Task-related communication.

The database maintains historical information to track changes made to institutional tasks.

The AI Agent retrieves relevant information from the database through Python functions.

---

## Project Structure

A simplified structure of the project is:

```text
Institutional-Task-Management-System/
│
├── main.py
│
├── templates/
│   ├── login.html
│   ├── dashboard.html
│   ├── tasks.html
│   ├── task_details.html
│   ├── ai_assistance.html
│   └── ...
│
├── pythonfunctions/
│   └── ...
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── README.md
├── requirements.txt
└── ...
```

The exact filenames and folders may vary depending on the current version of the project.

---

## Security

The project uses role-based access control to restrict functionality according to the user's role.

Security considerations for deployment:

- Store database credentials in environment variables.
- Do not commit passwords or secret keys.
- Use secure session configuration.
- Use HTTPS when deploying publicly.
- Validate and sanitize user input.
- Ensure AI database functions enforce appropriate access permissions.

---

## Purpose of the Project

The primary objective is to develop an intelligent institutional governance platform that combines conventional task management with AI-assisted access to institutional information.

Instead of depending entirely on manual navigation, informal communication, and separate records, the platform provides a centralized environment where institutional tasks can be:

- Created
- Assigned
- Tracked
- Updated
- Communicated
- Monitored
- Audited
- Queried using natural language through the AI Assistant

This approach aims to improve institutional visibility, accountability, and administrative efficiency.

---

## Future Enhancements

- AI-powered daily institutional briefings.
- Automated pending-task reminders.
- Voice-based interaction with the AI Assistant.
- Advanced task analytics and dashboards.
- Department-wise performance reports.
- Calendar-based task management.
- Committee creation and management.
- Enhanced AI-driven institutional insights.

---

## Project Status

**Status: Active Development**

The system is evolving from a conventional institutional task management platform into an AI-powered institutional task governance solution.

---

## Author

**Karthik Sharma**

B.Tech – Computer Science and Engineering  
G. Pulla Reddy Engineering College, Kurnool

GitHub: [Nkarthiksharma](https://github.com/Nkarthiksharma)
