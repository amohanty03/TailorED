# TailorEd: AI Study Assistant

An intelligent study assistant application that helps students learn more effectively by generating personalized study materials from their course documents. Upload PDFs and PowerPoint presentations to automatically generate summaries, flashcards, and interactive quizzes powered by AI.

## Features

- **Document Processing**: Upload and manage PDF and PowerPoint files
- **AI-Powered Content Generation**:
  - Smart summaries with text-to-speech audio
  - Interactive flashcards
  - Auto-generated quizzes with multiple choice and true/false questions
- **Course Management**: Organize documents by courses and topics
- **Study Library**: Access all your generated study materials in one place
- **Progress Tracking**: Review your quiz performance and study history
- **User Authentication**: Secure account management with JWT-based authentication

## Technologies Used

### Backend
- **Python 3.12** - Core programming language
- **Flask** - Web framework
- **SQLAlchemy** - ORM for database management
- **SQLite** - Database (configurable)
- **JWT** (PyJWT) - Authentication tokens
- **bcrypt** - Password hashing
- **PDFPlumber** - PDF text extraction
- **python-pptx** - PowerPoint parsing
- **gTTS** (Google Text-to-Speech) - Audio generation
- **Gunicorn** - Production WSGI server

### Frontend
- **React 19** - UI framework
- **TypeScript** - Type-safe JavaScript
- **Vite** - Build tool and dev server
- **React Router v7** - Client-side routing
- **Axios** - HTTP client
- **TailwindCSS** - Utility-first CSS framework
- **PostCSS** & **Autoprefixer** - CSS processing

### AI/LLM Integration
- **Ollama** - Local LLM inference engine (default: llama3.2:1b)
- **OpenRouter** - Cloud-based LLM API (alternative provider)
- Supports model selection via environment variables

### Infrastructure & DevOps
- **Docker** & **Docker Compose** - Containerization
- **Caddy 2** - Reverse proxy and web server
- **Multi-stage builds** - Optimized container images
- **Volume persistence** - Data and model storage

## Prerequisites

- **Docker** (version 20.10 or higher)
- **Docker Compose** (version 2.0 or higher)
- **OpenRouter API Key** (optional, if using cloud LLM instead of local Ollama)

## Running Locally

### 1. Clone the Repository

```bash
git clone <repository-url>
cd ai-study-assistant-main
```

### 2. Configure Environment Variables

Copy the example environment file and configure it:

```bash
cp .env.example .env
```

Edit the `.env` file with your preferred settings:

```env
# Flask Configuration
FLASK_ENV=development
SECRET_KEY=your_secret_key_here

# Database
DATABASE_URL=sqlite:////app/data/app.sqlite

# LLM Provider: Choose 'ollama' (local) or 'openrouter' (cloud)
LLM_PROVIDER=ollama

# Ollama Configuration (for local LLM)
OLLAMA_URL=http://ollama:11434
OLLAMA_MODEL=llama3.2:1b

# OpenRouter Configuration (for cloud LLM)
OPENROUTER_API_KEY=your_api_key_here
OPENROUTER_MODEL=qwen/qwen-2.5-72b-instruct

# Optional: Google OAuth (if implementing)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

**LLM Provider Options:**
- **Ollama (Recommended for local development)**: Free, runs locally, no API key needed. The first startup will download the model (~1-2GB for llama3.2:1b).
- **OpenRouter**: Cloud-based, requires API key, supports more powerful models, pay-per-use.

### 3. Start the Application

Run the entire stack with Docker Compose:

```bash
docker-compose up --build
```

This will:
1. Start the Ollama service and download the specified model (if using local LLM)
2. Build and start the Flask backend API
3. Build and start the React frontend
4. Start the Caddy reverse proxy

### 4. Access the Application

Once all services are running:

- **Frontend**: http://localhost
- **Backend API**: http://localhost/api
- **Ollama Service** (if enabled): http://localhost:11434

### 5. Create an Account

1. Navigate to http://localhost
2. Click "Sign up" to create a new account
3. Log in with your credentials
4. Start uploading documents and generating study materials!

## Development Workflow

### Running Backend Only (for development)

```bash
cd backend
pip install -r requirements.txt
python -m backend.app
```

The backend will run on http://localhost:5000

### Running Frontend Only (for development)

```bash
cd frontend
npm install
npm run dev
```

The frontend will run on http://localhost:5173 with hot-reload enabled.

### Stopping the Application

Press `Ctrl+C` in the terminal, then run:

```bash
docker-compose down
```

To remove all data and volumes:

```bash
docker-compose down -v
```

## Project Structure

```
.
├── backend/              # Flask backend API
│   ├── services/        # AI services (LLM, extraction, generation)
│   ├── app.py          # Main Flask application
│   ├── models.py       # Database models
│   ├── routes_*.py     # API route handlers
│   └── Dockerfile      # Backend container config
├── frontend/            # React frontend
│   ├── src/
│   │   ├── components/ # Reusable UI components
│   │   ├── pages/      # Page components
│   │   └── lib/        # Utilities and API client
│   └── Dockerfile      # Frontend container config
├── proxy/              # Caddy reverse proxy configuration
│   └── Caddyfile
├── docker-compose.yml  # Service orchestration
└── .env.example       # Environment variables template
```

## API Routes

- `/api/auth/*` - Authentication (login, signup, logout)
- `/api/courses/*` - Course management
- `/api/topics/*` - Topic organization
- `/api/files/*` - Document upload and management
- `/api/summaries/*` - Summary generation and retrieval
- `/api/flashcards/*` - Flashcard set management
- `/api/quizzes/*` - Quiz generation and submission
- `/api/reviews/*` - Study history and performance

## Troubleshooting

### Ollama Model Download Issues

If the model doesn't download automatically:

```bash
docker-compose exec ollama ollama pull llama3.2:1b
```

### Port Conflicts

If port 80 is already in use, modify `docker-compose.yml`:

```yaml
proxy:
  ports:
    - "8080:80"  # Change to a different port
```

Then access the app at http://localhost:8080

### Database Reset

To start with a fresh database:

```bash
docker-compose down -v
docker-compose up --build
```

## License

This is an academic project.
