# Project OmniVeo

This repository contains the configuration for the AI agents that work on the OmniVeo project. OmniVeo is a learning platform with a web application, a desktop application (Electron), an admin panel, and an AI video tutoring agent.

## Project Overview

OmniVeo is a complex system with multiple components, each with its own repository and technology stack. The project is built around a Supabase backend, which provides the database, authentication, and serverless functions.

The different components of the project are:

*   **Web App (`omniveo-main`):** The main web application for users to access the learning platform.
*   **Admin Panel (`omniveo-admin`):** A web-based interface for administrators to manage users, subscriptions, and other aspects of the platform.
*   **AI Video Agent (`omniveo-video-agent`):** A Python-based AI agent that provides real-time video tutoring to users.
*   **Supabase Backend (`omniveo-supabase`):** The core backend of the platform, providing the database, authentication, and serverless functions.

## Components

### Web App (`omniveo-main`)

*   **Repository:** `~/Code/omniveo/omniveo-main` (local) / `https://github.com/OmniVeo-Team/omniveo-main`
*   **Tech Stack:** React 18.3, TypeScript, Vite 5.4, Tailwind CSS 3.4, LiveKit Client 2.15, Supabase JS 2.39
*   **Build & Run:**
    ```bash
    # Development
    npm run dev

    # Build
    npm run build
    ```

### Admin Panel (`omniveo-admin`)

*   **Repository:** `~/Code/omniveo-admin` (local) / `https://github.com/OmniVeo-Team/omniveo-admin`
*   **Tech Stack:** Next.js 14.2 (App Router), TypeScript 5.6, Tailwind CSS 4.1.13, Supabase JS 2.57.4, Stripe 18.5.0
*   **Build & Run:**
    ```bash
    # Development
    npm run dev

    # Build
    npm run build

    # Production
    npm start
    ```

### AI Video Agent (`omniveo-video-agent`)

*   **Repository:** `~/Code/omniveo-video-agent` (local) / `https://github.com/OmniVeo-Production/omniveo-video-agent`
*   **Tech Stack:** Python 3.11, LiveKit Agents SDK, OpenAI GPT-4o, Deepgram Nova-2, Pinecone RAG, Langfuse
*   **Build & Run:**
    ```bash
    # Local Development
    pip install -r requirements.txt
    python src/agent.py

    # Docker Development
    docker-compose up

    # Docker Production Build
    docker build -t omniveo-video-agent .

    # Docker Production Run
    docker run -p 8080:8080 --env-file .env omniveo-video-agent
    ```

### Supabase Backend (`omniveo-supabase`)

*   **Repository:** `~/Code/omniveo-supabase-be` (local) / `https://github.com/OmniVeo-Production/omniveo-supabase`
*   **Tech Stack:** PostgreSQL 17, Supabase Platform, Deno 2 (Edge Functions), SQL
*   **Development:**
    ```bash
    # Link to remote project
    supabase link --project-ref ynxpywyydzphyhejdmlc

    # Apply migrations locally
    supabase db reset

    # Start local Supabase
    supabase start
    ```

## AI Agents

This repository contains the configuration for the AI agents that work on the OmniVeo project. The agents are defined in the `.claude/agents` directory. Each agent has a specific role and a set of responsibilities, as described in their respective markdown files.

The agents are:

*   `omniveo-webapp-specialist`: For work related to the OmniVeo web application.
*   `omniveo-supabase-specialist`: For work related to the OmniVeo Supabase backend.
*   `omniveo-video-agent-specialist`: For work related to the OmniVeo AI video tutoring agent.
*   `omniveo-admin-specialist`: For work related to the OmniVeo admin panel.
*   `omniveo-research-analyst`: For research, analysis, and technical investigation across the OmniVeo project.
