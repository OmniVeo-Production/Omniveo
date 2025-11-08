# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

OmniVeo is a multi-repository AI-powered video tutoring platform that helps users learn creative software through real-time screen sharing and voice-based AI assistance. The platform consists of six specialized repositories working together to deliver a comprehensive learning experience.

## Repository Structure

This is the **OmniVeo umbrella directory** containing specialized agent definitions for managing multiple repositories:

### Active Repositories

1. **omniveo-main** (React/Vite Web App)
   - Location: `~/Code/omniveo/omniveo-main`
   - GitHub: https://github.com/OmniVeo-Team/omniveo-main
   - Branch: `live-kit` (active development)
   - Stack: React 18.3, TypeScript, Vite 5.4, Tailwind CSS 3.4, LiveKit Client 2.15, Supabase JS 2.39
   - Purpose: Frontend web application for end-users

2. **omniveo-electron** (Desktop App)
   - Location: `~/Code/omniveo-electron`
   - GitHub: https://github.com/OmniVeo-Production/omniveo-electron
   - Status: Minimal prototype requiring complete rebuild
   - Stack: Electron (target: latest), TypeScript, React, Node.js
   - Purpose: Native desktop application wrapper

3. **omniveo-supabase** (Backend/Database)
   - Location: `~/Code/omniveo-supabase-be`
   - GitHub: https://github.com/OmniVeo-Production/omniveo-supabase
   - Project ID: `ynxpywyydzphyhejdmlc`
   - Stack: PostgreSQL 17, Supabase Platform, Deno 2 (Edge Functions)
   - Purpose: Database, auth, edge functions, storage

4. **omniveo-video-agent** (AI Backend)
   - Location: `~/Code/omniveo-video-agent`
   - GitHub: https://github.com/OmniVeo-Production/omniveo-video-agent
   - Stack: Python 3.11, LiveKit Agents SDK, OpenAI GPT-4o, Deepgram Nova-2, Pinecone RAG, Langfuse
   - Purpose: AI tutoring agent that joins LiveKit rooms

5. **omniveo-admin** (Admin Panel)
   - Location: `~/Code/omniveo-admin`
   - GitHub: https://github.com/OmniVeo-Team/omniveo-admin
   - Stack: Next.js 14.2 (App Router), TypeScript 5.6, Tailwind CSS 4.1.13, Supabase JS 2.57.4, Stripe 18.5.0
   - Purpose: Administrative dashboard for user/subscription management

## Specialized Agents

This repository contains agent definitions in `.claude/agents/` that should be used for specific tasks:

- **omniveo-webapp-specialist**: Web app features, React/Vite work, LiveKit client integration
- **omniveo-electron-specialist**: Desktop app development, native features, packaging
- **omniveo-supabase-specialist**: Database migrations, RLS policies, edge functions
- **omniveo-video-agent-specialist**: AI agent development, Python backend, LiveKit server integration
- **omniveo-admin-specialist**: Admin panel features, Stripe integration, user management
- **omniveo-research-analyst**: Cross-repository analysis, architecture decisions, technical investigation

## Architecture Overview

### User Flow
```
User → omniveo-main (Web) OR omniveo-electron (Desktop)
         ↓
    Supabase Auth (omniveo-supabase)
         ↓
    Start Learning Session
         ↓
    LiveKit Room Created (wss://omniveo-gl1tjjnp.livekit.cloud)
         ↓
    omniveo-video-agent Joins Room
         ↓
    User shares screen & speaks
         ↓
    Agent: Video frames (1 FPS) + Speech (Deepgram STT)
         ↓
    Query Pinecone RAG → GPT-4o → Response (OpenAI TTS)
         ↓
    Audio streamed back through LiveKit
```

### Key Integration Points

- **LiveKit Cloud**: Real-time video/audio communication hub
- **Supabase**: Centralized authentication, database, storage
- **OpenAI GPT-4o**: AI tutoring with vision capability
- **Pinecone**: Knowledge base for RAG (Assistant: "veo")
- **Deepgram**: Speech-to-text (Nova-2)
- **Langfuse**: Observability and tracing
- **Stripe**: Payment processing (via admin panel)
- **ElevenLabs**: Text-to-speech alternative

## Development Commands

### omniveo-main (Web App)
```bash
npm run dev          # Start Vite dev server
npm run build        # Production build (~1.26s)
supabase functions deploy livekit-token
supabase functions deploy ai-voice-chat
```

### omniveo-electron (Desktop App)
```bash
# Needs complete rebuild - current implementation is insecure prototype
npm run dev          # (target: electron-vite dev)
npm run build        # (target: electron-vite build)
npm run package:mac  # (target: electron-builder --mac)
npm run package:win  # (target: electron-builder --win)
```

### omniveo-supabase (Backend)
```bash
supabase link --project-ref ynxpywyydzphyhejdmlc
supabase db pull                    # Pull schema changes
supabase migration new <name>       # Create migration
supabase db reset                   # Apply migrations locally
supabase db push                    # Push migrations to remote
supabase functions deploy <name>    # Deploy edge function
supabase functions serve            # Run functions locally
```

### omniveo-video-agent (AI Agent)
```bash
pip install -r requirements.txt
python src/agent.py                 # Direct run

docker-compose up                   # Development (hot-reload)
docker build -t omniveo-video-agent .
docker run -p 8080:8080 --env-file .env omniveo-video-agent
```

### omniveo-admin (Admin Panel)
```bash
npm run dev     # Dev server on localhost:3000
npm run build   # Production build (confirmed working)
npm start       # Production server
```

## Critical Context & Known Issues

### omniveo-main (Web App)
- ⚠️ Rate limiting disabled in AuthContext.tsx (lines 216, 233, 244) - awaiting database functions
- ⚠️ Bundle size 801KB - exceeds 500KB target, needs code splitting
- ⚠️ Backup files present (.backup, .problematic) - clean after validation
- ✅ LiveKit integration recently added (useLiveKitSession.ts, useAIVoiceChat.ts)

### omniveo-electron (Desktop App)
- 🚨 **CRITICAL**: Current implementation is insecure (nodeIntegration: true)
- Only 26 lines of basic code - displays "Hello from Electron"
- Requires complete architectural rebuild before feature work
- Consider PWA alternative before investing in Electron

### omniveo-supabase (Backend)
- Project ID: `ynxpywyydzphyhejdmlc`
- Edge functions: livekit-token, livekit-webhook, invite-user, password-recovery
- Must never commit secrets to Git

### omniveo-video-agent (AI Agent)
- 🚨 **SECURITY**: Exposed .env file with production keys needs immediate rotation
- ⚠️ Empty README - needs documentation
- ⚠️ Health endpoint referenced but not implemented (/health:8080)
- ✅ Core functionality working (GPT-4o vision, Pinecone RAG, Langfuse tracing)
- Agent personality: "Veo" - enforces Two-Step Rule (max 2 steps per response)

### omniveo-admin (Admin Panel)
- ✅ Production-ready with successful builds
- Admin domain restriction: omniveo.io
- Service role key usage - must remain server-side only

## Agent Routing Guidelines

**Use the appropriate specialist agent for:**

- **Web UI/features**: omniveo-webapp-specialist
- **Desktop app**: omniveo-electron-specialist
- **Database/migrations**: omniveo-supabase-specialist
- **AI/Python backend**: omniveo-video-agent-specialist
- **Admin panel**: omniveo-admin-specialist
- **Cross-repo analysis**: omniveo-research-analyst

## Security Requirements

1. **Never commit**:
   - .env files with real credentials
   - API keys or secrets
   - Service role keys
   - Database connection strings with passwords

2. **Electron security** (when rebuilt):
   - NEVER use `nodeIntegration: true`
   - ALWAYS enable `contextIsolation: true`
   - ALWAYS enable `sandbox: true`
   - Use secure IPC patterns with preload scripts

3. **Admin panel**:
   - Always validate admin role (app_metadata.role === 'admin')
   - Keep service role key server-side only
   - Verify Stripe webhook signatures
   - Sanitize all user inputs

4. **Supabase**:
   - Implement RLS policies for all user-facing tables
   - Use service role only in secure edge functions
   - Never expose service role key to frontend

## Testing Guidelines

- **Web app**: TypeScript compilation, build success, no console errors
- **Backend**: SQL validation, RLS policy testing, edge function integration tests
- **AI agent**: Conversation flow testing, Langfuse trace review, video/audio validation
- **Admin panel**: API route authentication, Stripe test mode, email delivery

## Environment Variables

Each repository requires specific environment variables. Reference `.env.example` files in each repository. Key variables:

- **LiveKit**: `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`
- **Supabase**: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`
- **OpenAI**: `OPENAI_API_KEY`
- **Deepgram**: `DEEPGRAM_API_KEY`
- **Pinecone**: `PINECONE_API_KEY`, `PINECONE_ASSISTANT_NAME=veo`
- **Stripe**: `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`
- **Langfuse**: `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`

## Code Quality Standards

- **TypeScript**: Strict mode, no `any` types, comprehensive type hints
- **React**: Functional components, hooks patterns, proper memoization
- **Python**: Type hints, docstrings, PEP 8 compliance
- **SQL**: Parameterized queries, proper indexing, EXPLAIN ANALYZE for optimization
- **Git**: Conventional commit format (feat:, fix:, chore:, refactor:)

## Performance Targets

- Web app bundle: < 500KB (currently 801KB)
- Web app build time: ~1.26s (current)
- AI response time: Monitor via Langfuse
- Video frame capture: 1 FPS (3 frames sent to GPT-4o)
- Database queries: Index all frequently queried columns

## Collaboration Pattern

When work spans multiple repositories:
1. Use omniveo-research-analyst for initial investigation
2. Invoke appropriate specialist agents for implementation
3. Coordinate database changes via omniveo-supabase-specialist
4. Test integration points across repositories
5. Update documentation in all affected repositories
