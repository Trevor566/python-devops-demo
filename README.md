# Flask DevOps Demo — CI/CD with GitHub Actions & Docker

A simple Flask app demonstrating a production-style DevOps pipeline.

## What this shows
- Dockerised Python web service
- Automated testing with pytest
- CI/CD pipeline using GitHub Actions (test → build → health check)
- Clean separation of app, tests, and infrastructure config

## Tech Stack
- Python 3.11 / Flask
- Docker
- GitHub Actions

## Run locally
docker build -t devops-demo .
docker run -p 5000:5000 devops-demo

Visit http://localhost:5000/health

## Pipeline
Every push to main triggers:
1. Unit tests via pytest
2. Docker image build
3. Container health check
