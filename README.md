AI-Enhanced Collaborative Diagramming Platform
A public, open-source project for real-time team diagramming, featuring seamless AI assistance for tidying and aligning collaborative workspaces. Designed for creative, enterprise-grade brainstorming and technical diagramming with smart, responsive automation.

Project Highlights
Real-Time Multi-User Canvas
Co-create and edit diagrams live with team members, with instant updates across devices.

AI Diagram Optimization
Instantly enhance, align, and format your sketches using integrated AI-driven suggestions.

Secure Access
Robust JWT-based authentication to protect collaborative sessions and user data.

Advanced Diagram Management
Store, version, and revert changes to diagrams; never lose your team's work.

Live Collaboration Indicators
Track active editors, presence, and cursor positions for organized teamwork.

Technical Pillars
WebSockets for Live Sync
All updates are broadcast and reflected in real time thanks to efficient WebSocket connections.

Responsive, Modern UI
Elegant design powered by Tailwind CSS and built for seamless use across desktop and mobile scenarios.

Componentized Frontend (React)
Modular, maintainable UI leveraging the latest React features and state management with Zustand.

Microservices-Ready Backend (FastAPI)
Clean architecture supporting scalable deployments and component-based feature growth.

System Architecture
Backend:

FastAPI for API development and async logic

SQLAlchemy ORM & PostgreSQL for reliable data storage

Redis for ultra-fast messaging and cache management

Secure JWT authentication

Fully integrated WebSocket support

Frontend:

React 18+ with functional hooks and context API

Fabric.js for intuitive, performant drawing experiences

Tailwind for utility-first, developer-friendly styling

Zustand for lightweight, scalable state organization

React Router for flexible client navigation

Getting Started
Prerequisites:

Docker & Docker Compose

Node.js (v18+)

Python (>=3.11)

Quickstart (Docker):

Clone this repo
git clone <repo-url> && cd ai-enhanced-collaborative-diagramming

Copy the example environment configuration
cp .env.example .env
Edit .env for your setup

Start all services
docker-compose up -d

Access:

Frontend: localhost:3000

Backend API: localhost:8000

Docs: localhost:8000/docs

Local Development:

Backend

Create and activate a virtual environment (e.g. python -m venv venv)

Install dependencies: pip install -r requirements.txt

Start databases (Postgres & Redis):
docker-compose up postgres redis -d

Apply migrations:
alembic upgrade head

Run API server:
uvicorn app.main:app --reload --port 8000

Frontend

Install deps: npm install

Run dev server: npm start

Directory Overview
text
├── backend/           # FastAPI backend with business & DB logic
│   └── app/
│       ├── api/         # REST/WebSocket endpoints
│       ├── core/        # Settings/config/database
│       ├── models/      # ORM data models
│       ├── schemas/     # Pydantic type validation
│       └── services/    # Core backend features
├── frontend/          # React app 
│   └── src/
│       ├── components/  # UI elements
│       ├── contexts/    # App-wide providers
│       ├── pages/       # Route pages
│       └── services/    # API connection logic
├── db/                # Database migrations/scripts
├── docker/            # Docker-specific config
├── docker-compose.yml # App orchestration
└── README.md          # This file
Configuration Reference
Fill out the .env file for your environment:

text
DATABASE_URL=postgresql://user:password@localhost/diagram_app
REDIS_URL=redis://localhost:6379
SECRET_KEY=your-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001
AI_API_KEY=your-ai-api-key
AI_SERVICE_URL=https://api.openai.com/v1
Roadmap
Phase 1: Core scaffolding, auth, initial API & UI

Phase 2: Real-time features, drawing sync, user presence

Phase 3: AI enhancement—diagram recognition, smart clean-up

Phase 4: QA, optimization, deployment support

How to Contribute
Fork, branch, and propose your changes with clear commits.

Push your branch and open a Pull Request.

Review and feedback welcome—let's build together!

License
Distributed under the MIT License. See the LICENSE file for full terms.

Support
Review and report issues in the Issues tab.

For major questions, open a discussion, or reach out to the core team.

Credits
The FastAPI, React, Fabric.js, and Tailwind CSS open-source communities for powerful libraries and frameworks.

