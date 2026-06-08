# Code Box Powered by AI

Code Box Powered by AI is a full-stack coding practice and AI interview platform. It is similar to a small LeetCode-style app where users can browse coding problems, write code, submit solutions, run test cases, and practice technical interviews with an AI interviewer.

The project has a React frontend, a Django backend, a PostgreSQL database, Docker-based code execution, and an AI interview feature powered by Google Gemini through LangChain.

## Simple Explanation

Imagine a website where a student can:

1. Pick a coding problem.
2. Read the problem statement.
3. Write Python or C++ code.
4. Submit the code.
5. Let the system check the code with test cases.
6. Practice an interview with an AI that asks questions and gives responses.

That is what this project is building.

## Main Features

- User signup and login
- Problem list page
- Individual coding problem page
- Monaco-based code editor
- Python and C++ code submissions
- Test case execution and result checking
- Docker-isolated code runner
- AI interview sessions
- Real-time interview chat using WebSockets
- PostgreSQL database storage
- Profile and protected routes

## Tech Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- Monaco Editor
- React Router
- Axios
- Radix UI
- Lucide React
- Framer Motion
- Vitest

### Backend

- Python
- Django
- Django REST Framework
- Django Channels
- Daphne ASGI server
- PostgreSQL
- Simple JWT authentication
- django-cors-headers

### AI

- LangChain
- Google Gemini
- langchain-google-genai

### Code Execution

- Docker
- Python runner container
- C++ runner container
- g++ compiler
- CPU, memory, timeout, and network restrictions

### DevOps

- Docker Compose
- npm
- pip

## Project Structure

```text
.
├── backend/
│   ├── apps/
│   │   ├── discussions/
│   │   ├── interview/
│   │   ├── problems/
│   │   ├── submissions/
│   │   ├── tags/
│   │   └── user/
│   ├── config/
│   ├── docker/
│   ├── manage.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── pages/
│   ├── package.json
│   └── vite.config.ts
├── docker-compose.yml
├── package-lock.json
└── readme.md
```

## Frontend Overview

The frontend is the part users see in the browser. It is built with React, TypeScript, Vite, and Tailwind CSS.

Main frontend routes:

- `/` - Home page
- `/problems` - Problem list
- `/code/:slug` - Coding problem and editor page
- `/interview/:id` - AI interview page
- `/login` - Login page
- `/signup` - Signup page
- `/profile` - User profile page

Important frontend files:

- `frontend/src/App.tsx` - Main route setup
- `frontend/src/components/CodeLayout.tsx` - Coding page layout
- `frontend/src/components/CodeEditor/CodeEditor.tsx` - Code editor
- `frontend/src/pages/Problems/ProblemLists.tsx` - Problem list page
- `frontend/src/pages/Interview/Interview.tsx` - Interview page
- `frontend/src/context/authContext.tsx` - Authentication state

## Backend Overview

The backend is built with Django and Django REST Framework. It handles the API, users, problems, submissions, code execution, and AI interview sessions.

Main backend files:

- `backend/config/settings.py` - Django settings
- `backend/config/urls.py` - Main URL routes
- `backend/config/asgi.py` - ASGI setup for HTTP and WebSockets
- `backend/manage.py` - Django management script

Backend apps:

- `apps.user` - Users, login, signup, authentication
- `apps.problems` - Coding problems and test cases
- `apps.submissions` - Code submissions and execution results
- `apps.interview` - AI interview sessions and WebSocket chat
- `apps.discussions` - Discussion-related models/views
- `apps.tags` - Problem tags

## Problems App

The problems app stores coding questions.

Important file:

```text
backend/apps/problems/models.py
```

A problem stores:

- Title
- Slug
- Description
- Difficulty
- Time limit
- Memory limit
- Likes and dislikes
- Premium flag
- Acceptance rate
- Related problems
- Solution
- Topic tags
- Hints
- Default code templates

Each problem can also have many test cases. A test case stores:

- Input data
- Expected output
- Whether it is a sample test case
- Explanation
- Display order

Problem APIs are defined in:

```text
backend/apps/problems/api/views.py
```

## Submissions App

The submissions app stores user code and checks it against test cases.

Important files:

```text
backend/apps/submissions/models.py
backend/apps/submissions/api/views.py
backend/apps/submissions/services/code_executor.py
```

Supported languages:

- Python
- C++

Possible submission results include:

- Accepted
- Wrong Answer
- Time Limit Exceeded
- Memory Limit Exceeded
- Runtime Error
- Compilation Error

When code is submitted:

1. The backend receives the code.
2. The backend saves a submission.
3. The code executor starts a Docker container.
4. The submitted code is copied into the container.
5. The code runs against test cases.
6. Actual output is compared with expected output.
7. Results are sent back to the frontend.
8. The container is cleaned up.

## Code Execution

Code execution happens in:

```text
backend/apps/submissions/services/code_executor.py
```

The project uses Docker containers to avoid running submitted code directly on the host machine.

For Python:

- The submitted code is written to `main.py`.
- A `coderunner_python:latest` container is started.
- The code is copied into the container.
- The code is run with each test input.
- Output is compared with expected output.

For C++:

- The submitted code is written to `main.cpp`.
- A `coderunner_cpp:latest` container is started.
- The code is copied into the container.
- The code is compiled with `g++`.
- The compiled program is run with each test input.
- Output is compared with expected output.

The code runner applies limits such as:

- Limited memory
- Limited CPU
- No network access
- Execution timeout

## Docker's Role

Docker has two roles in this project.

First, Docker Compose runs the main services:

- Backend
- Frontend
- PostgreSQL database

Second, Docker runs submitted code in isolated containers. This is important because user-submitted code can be unsafe. Running it inside a container is safer than running it directly on the real computer.

The Docker Compose file is:

```text
docker-compose.yml
```

It starts:

- Frontend on port `3000`
- Backend on port `8000`
- PostgreSQL on port `5432`

## AI Interview Feature

The AI interview feature lets a user practice a technical interview for a coding problem.

Important files:

```text
backend/apps/interview/models.py
backend/apps/interview/consumers.py
backend/apps/interview/utils/ai_chat.py
backend/apps/interview/utils/prompt.py
```

The interview system stores:

- User
- Selected problem
- Start time
- End time
- Completion status
- Chat history
- AI notes
- Feedback

The chat uses Django Channels and WebSockets, so the frontend and backend can send messages in real time.

The AI uses Gemini through LangChain. It can:

- Welcome the candidate
- Ask about the approach
- Remember chat history
- Look at the latest code
- Consider remaining interview time
- Keep AI notes
- Give interview-style responses

The Gemini API key should be provided through:

```text
GEMINI_API_KEY
```

## Database

The project uses PostgreSQL.

In `docker-compose.yml`, the database service uses:

```text
POSTGRES_DB=your_db_name
POSTGRES_USER=your_db_user
POSTGRES_PASSWORD=your_db_password
```

The Django backend connects to the database using host `db`, which is the Docker Compose service name for PostgreSQL.

## Environment Variables

The backend expects an environment file:

```text
backend/.env
```

Possible variables include:

```text
GEMINI_API_KEY=
GOOGLE_OAUTH2_CLIENT_ID=
GOOGLE_OAUTH2_CLIENT_SECRET=
GOOGLE_OAUTH2_REDIRECT_URI=
FRONTEND_URL=http://localhost:3000
```

## Running the Project

Make sure Docker Desktop is running.

From the project root:

```sh
docker compose up --build
```

Then open:

```text
Frontend: http://localhost:3000
Backend:  http://localhost:8000
```

## Running Frontend Manually

```sh
cd frontend
npm install
npm run dev
```

The frontend runs on:

```text
http://localhost:3000
```

## Running Backend Manually

```sh
cd backend
pip install -r requirements.txt
python manage.py migrate
daphne -b 0.0.0.0 -p 8000 config.asgi:application
```

The backend runs on:

```text
http://localhost:8000
```

## Building Code Runner Images

The code executor expects Docker images for Python and C++ code execution.

Python runner:

```sh
docker build -t coderunner_python:latest backend/apps/submissions/services/python
```

C++ runner:

```sh
docker build -t coderunner_cpp:latest backend/apps/submissions/services/cpp
```

## Security Notes

This project runs user-submitted code, so security is very important.

Things to be careful about:

- The backend mounts the Docker socket, which is powerful and risky.
- User code execution must be sandboxed carefully.
- `DEBUG = True` should not be used in production.
- `SECRET_KEY` should come from environment variables in production.
- `ALLOWED_HOSTS = ["*"]` should not be used in production.
- `CORS_ALLOW_ALL_ORIGINS = True` should not be used in production.
- API keys should never be committed to the repository.
- Database credentials should be changed from placeholder values.

## Database Backup and Restore

### Backup Command

Run this command to create a backup of the database from the running PostgreSQL container:

```sh
docker exec -t <container_name> pg_dump -U <db_user> <db_name> > backup.sql
```

Replace:

- `<container_name>` with the PostgreSQL container name. Check it with `docker ps`.
- `<db_user>` with the database username.
- `<db_name>` with the database name.

The backup file will be saved as `backup.sql` in the current directory.

### Restore Command

If needed, restore the database using:

```sh
cat backup.sql | docker exec -i <container_name> psql -U <db_user> -d <db_name>
```

## Short Summary

Code Box Powered by AI is a React and Django coding platform where users solve programming problems, submit Python or C++ code, run test cases inside Docker containers, and practice AI-powered interviews with Gemini.
