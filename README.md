# 🌍 TripMind - AI-Powered Travel Planning Application

TripMind is an intelligent travel companion that generates complete personalized travel plans and helps users explore destinations efficiently. The app combines AI planning, interactive maps, smart recommendations, and real-time adaptability.

## 🎯 Core Features

- **AI Trip Planner**: Day-by-day, hour-by-hour optimized itineraries
- **Smart Map System**: Interactive map-based interface with category filters
- **Restaurant Recommendations**: Context-aware food discovery engine
- **Hotel Rankings**: AI-powered hotel recommendation system
- **Hidden Gems**: Local, non-touristic experiences
- **AI Travel Assistant**: Conversational chat for real-time suggestions
- **Voice Mode**: Hands-free travel assistance
- **AR Travel Mode**: Real-time landmark and restaurant identification
- **Budget Management**: Trip expense tracking and alerts
- **Personality Profiles**: Travel type customization
- **Travel Memory**: Trip history and timeline
- **Smart Timing**: Crowd prediction and weather optimization
- **Community Layer**: User reviews and local recommendations

## 🏗️ Tech Stack

### Frontend
- **Framework**: Next.js 14 (React)
- **Styling**: Tailwind CSS + Material You Design System
- **Map Library**: Mapbox GL JS
- **State Management**: Redux Toolkit
- **Mobile**: React Native / Expo

### Backend
- **Runtime**: Node.js with Express.js
- **Database**: PostgreSQL + Redis Cache
- **ORM**: Prisma
- **Authentication**: JWT + OAuth 2.0

### AI & External Services
- **LLM**: OpenAI GPT-4 API
- **Maps API**: Mapbox

## 📁 Project Structure

```
TripMind/
├── frontend/                 # Next.js web app
├── backend/                  # Express.js API
├── mobile/                   # React Native app
├── docs/                     # Documentation
├── shared/                   # Shared types
└── docker-compose.yml        # Local development
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- Docker & Docker Compose

### Installation

```bash
git clone https://github.com/Walidkss/TripMind.git
cd TripMind
npm install
cp .env.example .env.local
npm run dev
```

## 💡 How It Works

1. User inputs destination, duration, budget, travel type
2. AI generates optimized day-by-day itinerary
3. Map displays recommended locations with interactive pins
4. User can chat with AI assistant for real-time adjustments
5. System tracks budget and adapts recommendations

## 💰 Monetization

- **Free Tier**: Basic itineraries, limited recommendations
- **Premium Tier**: Full AI planning, offline maps, hidden gems, AR features

## 📱 Platforms

- Web (Next.js)
- iOS & Android (React Native)
- Progressive Web App (PWA)

---

**Built with ❤️ by the TripMind Team**