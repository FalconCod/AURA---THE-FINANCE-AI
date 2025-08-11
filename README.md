
# AURA — The Finance AI 

## My Contributions

* Improved UI styling and responsiveness
* Optimized API calls for better performance
* Updated documentation for easier local setup
* Refactored code in specific modules for clarity and maintainability
* Added additional deployment instructions for smoother onboarding

---

## Overview

AURA is a cutting-edge AI-powered financial intelligence platform that combines 5 specialized AI agents with real-time market data to provide personalized financial strategies, quantitative analysis, and actionable insights for wealth management.

---

## Key Highlights

* Multi-Agent AI: 5 specialized financial AI agents working in orchestration
* Real-Time Data: Live market feeds and portfolio analytics
* Secure Integration: Bank-grade security with Fi Money MCP
* Cloud-Native: Deployed on Google Cloud App Engine
* Modern UI: Responsive design with bento grid layout
* Real-Time Chat: Interactive financial consultation

---

## Features

### Core Capabilities

| Feature             | Description                                     | Status |
| ------------------- | ----------------------------------------------- | ------ |
| Multi-Agent AI      | 5 specialized agents for comprehensive analysis | ✅      |
| Portfolio Analytics | Real-time performance tracking & insights       | ✅      |
| Market Intelligence | Live NSE/BSE data integration                   | ✅      |
| Risk Assessment     | Advanced risk scoring & management              | ✅      |
| Goal Planning       | Personalized financial goal setting             | ✅      |
| Real-Time Chat      | Interactive AI financial consultation           | ✅      |
| Dashboard           | Modern, responsive portfolio dashboard          | ✅      |
| Security            | Bank-grade encryption & data protection         | ✅      |

### Dashboard Features

* Net Worth Tracking: Real-time portfolio valuation
* Credit Management: Credit score & utilization monitoring
* Goal Setting: Financial milestone tracking
* Market News: Latest financial news & trends
* Risk Analysis: Portfolio risk assessment
* Investment Insights: Top performing investments
* Transaction History: Detailed transaction analytics
* Market Overview: Sector performance & indicators

---

## Architecture

AURA follows a microservices architecture with clear separation of concerns.

### AI Agents

**Strategist Agent** — Financial planning, risk assessment, asset allocation
**Quant Agent** — Quantitative analysis, risk metrics, volatility analysis
**Doer Agent** — Action plans, implementation guidance
**Realist Agent** — Market data integration and validation
**Communicator Agent** — Personalized communication and user engagement

---

## Quick Start

### Prerequisites

* Node.js 20+
* Go 1.22+
* Google Cloud Account with billing enabled
* Gemini API Key from Google AI Studio

### Local Development

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd AURA

# 2. Install Node.js dependencies
cd aura-platform
npm install

# 3. Set up environment variables
cp .env.example .env
# Add your GEMINI_API_KEY to .env

# 4. Start the main platform
npm start
# Platform runs on http://localhost:3000

# 5. Start Fi MCP service (separate terminal)
cd ../fi-mcp-dev
go run main.go
# MCP service runs on http://localhost:8080
```

---

## Access the Platform

* Main App: [http://localhost:3000](http://localhost:3000)
* Dashboard: [http://localhost:3000/dashboard.html](http://localhost:3000/dashboard.html)
* API Health: [http://localhost:3000/api/health](http://localhost:3000/api/health)

---

## Installation

### Dependencies

**Node.js (Main Platform)**

```json
{
  "express": "^4.18.0",
  "socket.io": "^4.7.0",
  "@google/generative-ai": "^0.1.0",
  "axios": "^1.6.0",
  "cors": "^2.8.5",
  "helmet": "^7.1.0",
  "express-rate-limit": "^7.1.0"
}
```

**Go (Fi MCP Service)**

```go
module fi-mcp-dev

go 1.22

require (
    github.com/gorilla/mux v1.8.0
    github.com/gorilla/handlers v1.5.1
)
```

---

## Environment Setup

Create `.env` file in `aura-platform/`:

```env
NODE_ENV=development
PORT=3000
GEMINI_API_KEY=your-gemini-api-key-here
FIREBASE_PROJECT_ID=your-project-id
FI_MCP_URL=http://localhost:8080
```

---

## Deployment (Google Cloud App Engine)

### Prerequisites

```bash
brew install --cask google-cloud-sdk
gcloud auth login
gcloud config set project your-project-id
```

### Automated Deployment

```bash
python3 deploy.py
```

### Manual Deployment

```bash
# Deploy main platform
cd aura-platform
gcloud app deploy app.yaml --quiet

# Deploy Fi MCP service
cd ../fi-mcp-dev
gcloud app deploy app.yaml --quiet

# Deploy dispatch rules
gcloud app deploy dispatch.yaml --quiet
```

---

## Live Deployment

The platform is live at:
`https://aura-financial-assistant.uc.r.appspot.com`

---

## API Reference

**Chat API**

```
POST /api/chat
Content-Type: application/json
{
  "message": "What should be my investment strategy?",
  "sessionId": "user-session-123"
}
```

**Health Check**

```
GET /api/health
```

**Fi MCP Integration**

```
POST /api/fi-mcp/net-worth
Content-Type: application/json
{
  "phoneNumber": "1234567890"
}
```

---

## Project Structure

```
AURA/
├── aura-platform/         # Main Node.js application
│   ├── agents/            # AI agent implementations
│   ├── orchestrator/      # Agent coordination
│   ├── services/          # External service integrations
│   ├── public/            # Frontend assets
│   ├── server.js          # Express server
│   └── app.yaml           # App Engine config
├── fi-mcp-dev/            # Go-based MCP service
├── deployment/            # Deployment scripts
├── dispatch.yaml          # App Engine routing
└── README.md
```

---

## Configuration

**API Keys Required**

* Gemini AI (Google AI Studio)
* Firebase (Authentication)
* TrueData API (Optional)

**Security Features**

* Rate Limiting
* CORS
* Helmet Security Headers
* Input Validation
* Secure Error Handling

---

## Roadmap

* Mobile App (React Native)
* Advanced Analytics (ML-powered insights)
* Social Features (Investment communities)
* API Gateway for third-party integrations
* White Label version for partners

---

## License

MIT License — see LICENSE file for details.

---