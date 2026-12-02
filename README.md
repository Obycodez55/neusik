# Neusik - AI-Powered Audio Separation

Neusik is a web application that uses AI to remove background music from audio/video files, leaving only clear, isolated speech/vocals.

**Live demo:** https://frontend-six-rho-18.vercel.app. The processing API behind it runs through an ngrok tunnel, so uploads only work while that tunnel is up.

## Features

- Upload audio (MP3, WAV, M4A, FLAC, OGG, AAC) or video (MP4, MPEG, MOV, AVI, WebM, MKV), up to 100 MB by default
- Vocal separation with Demucs
- Progress updates while the job runs (the frontend polls the job status)
- Download the isolated vocals

## Tech Stack

- **Frontend**: Next.js 16, React, TypeScript, Tailwind CSS
- **Backend**: Node.js, Express.js, TypeScript, BullMQ
- **AI Processing**: Python 3.11+, Demucs 4.0
- **Queue**: Redis, BullMQ
- **Containerization**: Docker, Docker Compose

## Quick Start with Docker

### Prerequisites

- Docker 20.10+
- Docker Compose 2.0+

### Start All Services

```bash
# Clone repository
git clone https://github.com/Obycodez55/neusik.git
cd neusik

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f
```

### Access Application

- **Frontend**: http://localhost:8001
- **Backend API**: http://localhost:8000
- **Redis**: localhost:6389

These are the host ports mapped in `docker-compose.yml`.

### Stop Services

```bash
docker-compose down
```

## Local Development (Without Docker)

### Backend

```bash
cd backend
npm install
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Python Worker

```bash
cd python-worker
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Redis

```bash
# macOS
brew install redis
brew services start redis

# Linux
sudo apt-get install redis-server
sudo systemctl start redis
```

## Project Structure

```
neusik/
├── backend/          # Express.js API server
├── frontend/         # Next.js frontend
├── python-worker/    # Python audio processing
├── docker-compose.yml
└── DEPLOYMENT.md     # Deployment guide
```

## Environment Variables

The backend reads its settings from `backend/.env`. The variables and their defaults are listed in the [Backend README](backend/README.md#3-environment-configuration). `docker-compose.yml` sets them for the Docker setup.

## Documentation

- [Backend README](backend/README.md)
- [Frontend README](frontend/README.md)
- [Python Worker README](python-worker/README.md)
- [Deployment Guide](DEPLOYMENT.md)

## License

ISC

