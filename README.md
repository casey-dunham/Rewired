# Rewired

**Transform limiting beliefs through science-backed neuroplasticity.**

> This is a showcase repository. Source code is private.
>
> Rewired is a production iOS app actively in development. This repo exists to provide an overview of the project's scope, architecture, and technical decisions for prospective employers and collaborators. No proprietary source code is included.

---

## About

Rewired is a production-ready iOS app that helps users identify and transform limiting beliefs using science-backed neuroplasticity techniques. It combines psychoeducation, AI-powered coaching, personalized exercises, and spaced-repetition maintenance into a structured belief transformation journey. The app guides users through a multi-phase process -- from recognizing cognitive patterns to actively rewiring neural pathways -- supported by real-time AI coaching with voice input and output.

## Key Features

### Belief Transformation
- Structured belief lifecycle: Preparation, Action, Integration, Maintenance
- State machine session flow across 6 phases: Lesson, Reinforcement, Exercise, Integration, Complete
- 14,000+ lines of canonical content (beliefs, lessons, exercises, reinforcements)
- Spaced-repetition scheduling for long-term maintenance

### AI Coaching
- Real-time AI chat with Claude and GPT via smart model routing
- Haiku for simple queries, Sonnet for complex reasoning (~80% API cost reduction)
- ElevenLabs text-to-speech for voice coaching
- Native iOS speech recognition for voice input

### Neuroplasticity Index (NPI)
- Proprietary assessment system across 8 psychological dimensions
- Tracks neuroplastic growth over time with quantified progress

### Safety & Crisis Detection
- Real-time crisis detection with 70+ trigger keywords
- Escalation system with curated safety resources

### User Experience
- 16 major feature modules: AI Chat, Sessions, Dashboard, Maintenance, Discovery, and more
- 97 customizable avatars
- Offline-first: full functionality without an internet connection
- Marketing website at [joinrewired.com](https://joinrewired.com)

## Architecture

### Offline-First Data Layer
All user data persists locally in SQLite via GRDB, giving the app full offline functionality. When connectivity is available, data syncs bidirectionally with Supabase (PostgreSQL). This means sessions, beliefs, progress, and chat history are never lost -- even without a network connection.

### Smart AI Routing
AI requests are routed through a cost-optimization layer. Simple, low-latency queries go to Claude Haiku while complex reasoning tasks route to Claude Sonnet, cutting API costs by approximately 80% without sacrificing response quality where it matters.

### Backend Pipeline
The Supabase backend runs 21 Deno Edge Functions handling session generation, context refresh, maintenance monitoring, and cron-based scheduling. PostgreSQL Row-Level Security (RLS) ensures data isolation per user.

### State Management
The app uses SwiftUI's native `@Observable` macro for reactive state management, avoiding third-party dependencies for UI state. Session flow is governed by a deterministic state machine that progresses through well-defined phases.

## Tech Stack

### iOS
- **Language:** Swift (57,760+ lines)
- **UI:** SwiftUI, iOS 17+
- **State:** `@Observable` macro
- **Local DB:** GRDB (SQLite)
- **Speech:** Native iOS Speech Recognition

### Backend
- **Platform:** Supabase
- **Database:** PostgreSQL with Row-Level Security
- **Functions:** 21 Deno Edge Functions
- **Auth:** Supabase Auth

### AI & Services
- **LLMs:** Claude (Haiku / Sonnet), GPT
- **Voice:** ElevenLabs text-to-speech
- **Routing:** Custom smart model routing layer

### Infrastructure
- **Subscriptions:** RevenueCat
- **Analytics:** TelemetryDeck
- **Crash Reporting:** Sentry
- **Push Notifications:** OneSignal

## By the Numbers

| Metric | Value |
|---|---|
| Lines of Swift | 57,760+ |
| Feature Modules | 16 |
| Edge Functions | 21 |
| Content (JSON) | 14,000+ lines |
| Psychological Dimensions | 8 |
| Crisis Keywords | 70+ |
| Customizable Avatars | 97 |

---

Built by [Casey Dunham](https://github.com/casey-dunham)
