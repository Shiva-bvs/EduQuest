# EduQuest

[![Live Demo](https://img.shields.io/badge/demo-live-success)](https://edu-quest-psi.vercel.app)

EduQuest is a gamified educational resource hub that helps learners discover free AI tools, courses, coding platforms, learning websites, games, and video resources. It combines a searchable, categorized interface with account-based progress tracking and a Gemini-powered AI quiz and tutor experience.

**Live demo:** https://edu-quest-psi.vercel.app

## Features

- Curated educational resources across AI, coding, learning, games, and video categories
- Search and category filters for quickly finding useful tools
- Login and registration with password hashing and JWT authentication
- Daily learning streaks and 30-day resource completion tracking
- AI-generated quizzes that become more challenging as streaks progress
- Gemini-powered AI chat tutor
- Offline resource and progress fallbacks for a usable experience when the backend is unavailable
- Responsive, game-inspired interface

## Tech Stack

**Frontend**
- HTML5
- CSS3
- Vanilla JavaScript

**Backend**
- Node.js
- Express
- MySQL
- JWT
- bcrypt

**AI**
- Google Gemini API via `@google/generative-ai`

## Project Structure

```text
EduQuest/
├── index.html    # Frontend interface and browser-side application logic
├── server.js     # Express API, authentication, progress, resources, and Gemini endpoints
├── package.json  # Node.js dependencies and scripts
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- MySQL
- A Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/Shiva-bvs/EduQuest.git
cd EduQuest
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure MySQL

Create a local database and the tables used by the API:

```sql
CREATE DATABASE eduquest_db;
USE eduquest_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL
);

CREATE TABLE resources (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(100),
    url TEXT,
    tags VARCHAR(255),
    price VARCHAR(100),
    icon VARCHAR(32)
);

CREATE TABLE quizzes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    resource_id INT NOT NULL,
    question TEXT,
    option_a TEXT,
    option_b TEXT,
    option_c TEXT,
    correct_option CHAR(1)
);

CREATE TABLE user_progress (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    resource_id INT NOT NULL,
    current_streak INT NOT NULL DEFAULT 1,
    last_played_date DATE,
    is_completed BOOLEAN NOT NULL DEFAULT FALSE,
    UNIQUE KEY user_resource (user_id, resource_id)
);
```

The server currently uses these local MySQL values:

```text
host: localhost
user: root
password: (empty)
database: eduquest_db
```

Update `server.js` if your local MySQL credentials differ.

### 4. Configure the Gemini API

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
```

### 5. Start the backend

```bash
npm start
```

The API runs at `http://localhost:3000`.

### 6. Start the frontend

Open `index.html` directly in a browser, or serve the directory with any static file server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Create a user account |
| `POST` | `/api/auth/login` | Authenticate a user |
| `GET` | `/api/resources` | List learning resources |
| `GET` | `/api/resources/:id` | Get a single resource |
| `GET` | `/api/progress` | Get the authenticated user's completed resources |
| `GET` | `/api/progress/:resourceId` | Get streak progress for a resource |
| `POST` | `/api/progress/:resourceId` | Update a resource streak |
| `GET` | `/api/quizzes/:resourceId` | Fetch quiz data for a resource |
| `GET` | `/api/gemini/quiz` | Generate an AI quiz question |
| `POST` | `/api/gemini/chat` | Ask the AI tutor a question |

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | API key used for Gemini quiz and chat generation |

## Security Note

The current authentication secret is hard-coded in `server.js`. Before deploying to production, move both the JWT secret and MySQL credentials to environment variables, and restrict database and CORS access appropriately.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes.
4. Push the branch and open a pull request.
