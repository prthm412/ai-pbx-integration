# AI-PBX Integration Gateway

> Full Stack Internship Technical Challenge - PBX Integration with AI Processing

## 🚧 Project Status: In Development

This project implements a middleware service that bridges live telephony events with an AI processing layer using FreePBX and Asterisk.

## 📋 Project Overview

A FastAPI-based middleware that:
- Tracks real-time call events via AMI (Asterisk Manager Interface)
- Handles voice interactions via ARI (Asterisk REST Interface)
- Processes voice recordings with mock AI transcription
- Provides RESTful API for call history and analytics

## 🏗️ Architecture
```
[Asterisk PBX] ←→ [Middleware Service] ←→ [PostgreSQL Database]
     ↓                    ↓
   AMI/ARI            FastAPI API
```

## 🛠️ Tech Stack

- **Backend**: FastAPI (Python 3.11+)
- **Database**: PostgreSQL 15
- **PBX**: FreePBX 17 on Debian 12
- **Key Libraries**: panoramisk, SQLAlchemy, asyncpg, uvicorn

## 📁 Project Structure
```
ai-pbx-integration/
├── app/                 # Main application code
├── config/              # Configuration files
├── docs/                # Documentation and logs
├── tests/               # Test suites
└── scripts/             # Utility scripts
```

## 🚀 Quick Start

_(Documentation will be updated as development progresses)_

### Prerequisites

- Python 3.11+
- PostgreSQL 15+
- FreePBX 17 (Debian 12)
- Git

### Installation
```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/ai-pbx-integration.git
cd ai-pbx-integration

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your credentials
```

## 📚 Documentation

- [Installation Log](docs/installation_log.md) - Phase 1 deployment notes
- [Architecture Details](docs/architecture.md) - System design decisions
- API Documentation: Available at `/docs` when running the server

## 🧪 Testing
```bash
# Run tests
pytest tests/

# Run with coverage
pytest --cov=app tests/
```

## 📝 Development Progress

- [x] Repository setup and project structure
- [ ] Phase 1: FreePBX installation and configuration
- [ ] Phase 2A: AMI integration for call tracking
- [ ] Phase 2B: ARI integration for voice-to-AI pipeline
- [ ] Phase 3: Reliability testing and API endpoints

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

## 📄 License

This project is created as part of a technical challenge for internship application.

---

**Last Updated**: 29 January 2026
