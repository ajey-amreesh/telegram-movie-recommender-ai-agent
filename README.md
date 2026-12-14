# 🎬 Telegram Movie & Series Recommender AI Agent

An intelligent Telegram-based movie and series discovery system built with n8n, TMDB API, and Telegram Bot API. Designed to support personalised recommendations, direct title searches, interactive media cards, session-based recommendation navigation, and persistent user watchlists.

## 📌 Project Overview

The goal was to build more than a basic recommendation bot that simply returns movie names.

The system allows users to discover movies and TV series, explore detailed information, access trailers and streaming availability, save titles to personal watchlists, and request additional recommendations within an interactive Telegram experience.

The system is built using a modular n8n architecture comprising approximately 20 interconnected workflows, each handling specific responsibilities across request processing, intent-based routing, recommendation discovery, direct information retrieval, callback handling, user management, and Telegram interactions.

This separation allows individual components to operate independently while working together through a structured central routing system.

## ✨ Key Capabilities

- **Intent-Based Request Routing:** Identifies incoming user requests and dispatches them to dedicated workflows.
- **Movie & Series Recommendations:** Discovers, filters, and ranks titles using requested criteria and TMDB data.
- **Rich Telegram Recommendation Cards:** Presents posters, ratings, genres, release information, runtime, language, country, and story details.
- **Interactive Inline Keyboards:** Supports trailer links, streaming availability, IMDb, watchlist actions, and recommendation navigation.
- **Session-Based Recommendations:** Maintains candidate order and retrieves the next available recommendation without repeating the initial discovery process.
- **Personal Watchlist:** Stores user-selected titles independently from temporary recommendation sessions.
- **Direct Movie Information:** Retrieves detailed movie information and selects suitable official trailers.
- **Dynamic TV Series Processing:** Processes individual seasons, retrieves season-specific information and videos, and aggregates the results dynamically.
- **Fallback & Error Handling:** Handles missing posters, unavailable trailers, missing identifiers, and external-service response variations.

## 🏗️ System Architecture

### 1. Telegram Entry & Central Routing

The system receives Telegram messages, commands, and callback queries through a Telegram Trigger.

Incoming updates are normalised into a consistent data structure. An intent parser identifies the request and prepares the information required by the main router.

The router dispatches requests into dedicated workflows:

| Request Type | Workflow |
|---|---|
| Recommendation requests | Recommendation Engine |
| Recommendation follow-ups | Recommendation Engine |
| Direct movie information | Movie Information |
| Direct series information | Series Information |
| Watchlist and preference actions | User Library |
| Telegram commands | Command Handler |
| Inline keyboard interactions | Callback Router |
| General messages and fallback | General Response |

### 2. Recommendation Engine

The recommendation workflow uses TMDB to discover potential titles based on the user's requested criteria.

The workflow processes the criteria, retrieves matching candidates, filters and ranks results, and prepares structured recommendation records for Telegram.

### 3. Interactive Telegram Cards

Recommendations are delivered as formatted Telegram cards with relevant movie or series information and posters.

Available actions include:

| Button | Function |
|---|---|
| Watch Trailer | Opens an available YouTube trailer |
| Where to Watch | Opens streaming availability information |
| IMDb | Opens the IMDb title page when available |
| Add to Watchlist | Saves the selected title |
| Next Recommendation | Retrieves the next candidate in the current session |

The card logic accounts for missing information and adjusts the available actions accordingly.

### 4. Session Management & Data Architecture

Two separate data tables support different purposes:

**Recommendation Records**
- Stores temporary recommendation candidates.
- Maintains session identifiers and candidate order.
- Tracks the next available recommendation.
- Removes temporary records after a session is completed.

**User Watchlist**
- Stores titles explicitly saved by users.
- Associates records with the user, media type, and TMDB ID.
- Uses a unique key to prevent duplicate entries.
- Keeps saved titles independent of recommendation-session cleanup.

### 5. Direct Movie & Series Information

Movie and series information requests use separate processing workflows rather than unnecessarily invoking the recommendation engine.

**Movie Information**
- Exact-title search and selection.
- Movie metadata and artwork retrieval.
- Trailer retrieval and selection.
- Structured information preparation for Telegram.

**Series Information**
- Dynamic season retrieval.
- Individual season processing through a loop.
- Season-specific information and trailer retrieval.
- Aggregation into a consolidated series response.

The season-processing logic works with varying season counts without relying on hardcoded series IDs or season numbers.

### 6. Callback Architecture

A central callback routing approach handles Telegram inline keyboard interactions independently from the original message-processing workflows.

Callback data carries relevant information such as session identifiers, candidate order, media type, and TMDB IDs.

This supports watchlist actions, recommendation navigation, and external links through a consistent interaction structure.

## 🧩 Technical Challenges & Engineering

Some of the main implementation challenges involved:

- Preserving original Telegram request data across HTTP Request nodes and external API responses.
- Handling differences between TMDB movie and TV series response structures.
- Maintaining the correct relationship between series, seasons, and associated videos.
- Filtering trailers from unrelated clips, featurettes, teasers, and recaps.
- Managing external-service connectivity through a dedicated Cloudflare Worker for cloud relay access.
- Adapting Telegram output formatting to message and photo-caption limitations.

These challenges required examining actual request and response payloads, refining data structures, and testing behaviour across different workflow paths.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Workflow Automation | n8n |
| Media Discovery & Information | TMDB API |
| User Interface & Interactions | Telegram Bot API |
| Connectivity | Cloudflare Workers |
| Data & Integration | JSON, HTTP Requests, REST APIs, Webhooks |

## 📂 Workflow Architecture Showcase

The project consists of approximately 20 interconnected n8n workflows, organised into dedicated functional groups.

The architecture screenshots provide a visual overview of the individual workflow structures and how the different components contribute to the overall system.

**[📁 Explore the Workflow Architecture Screenshots](./workflow_screenshots/)**

The collection covers:
- Main Telegram routing and request handling
- Recommendation processing
- Movie and series information retrieval
- User library and watchlist management
- Telegram commands and callback routing
- Supporting workflow components

## 📄 Complete Technical Documentation

The complete project documentation provides detailed explanations of the system architecture, workflow responsibilities, implementation logic, technical challenges, and actual Telegram output.

**[📖 View Complete Technical Documentation (PDF)](./project_summary.pdf)**

The 16-page document includes actual application screenshots demonstrating recommendation cards, direct movie and series searches, and watchlist interactions.

## 🎥 Project Demonstrations

The following six-part technical walkthrough covers the project architecture, workflow implementation, testing, and Telegram interactions.

### Part 1 — Introduction & Challenges

[▶ Watch Part 1](https://youtu.be/mIR2XoDh7zA)

### Part 2 — User Command Workflow

[▶ Watch Part 2](https://youtu.be/gCeUHbSol3s)

### Part 3 — User Message Workflow

[▶ Watch Part 3](https://youtu.be/J--lsBTGW5Y)

### Part 4 — Recommendation Testing & Telegram Output

[▶ Watch Part 4](https://youtu.be/kPUBbpHiMQk)

### Part 5 — Callback Workflow

[▶ Watch Part 5](https://youtu.be/N19bSgWJqQQ)

### Part 6 — Direct Movie & Series Information Routing

[▶ Watch Part 6](https://youtu.be/lr2Dj2aNIJs)

**Language Note:** The original demonstrations are narrated in Tamil to make the technical walkthrough accessible to my native-speaking community. English subtitles are available through YouTube CC → Auto-translate → English. The project documentation is provided in English.

## 🔒 Complete Workflow Implementation

The complete n8n workflow exports and supporting implementation files are maintained in a separate private repository.

The implementation is kept under restricted access to protect the complete workflow architecture, detailed implementation logic, and reusable development assets from unrestricted distribution.

The public repository provides an overview of the system, architecture screenshots, technical documentation, and working demonstrations, while the private repository maintains the corresponding complete implementation.

**Private Implementation Repository:**

[🔐 Telegram Movie Recommender — Complete n8n Workflows](https://github.com/ajey-amreesh/telegram-movie-recommender-n8n-workflows/tree/main/n8n_json_workflow)

Access to the complete implementation can be arranged for authorised technical reviewers during interviews or professional evaluations.

## 🎯 Project Outcome

The result is an integrated Telegram movie and series assistant that combines recommendation discovery, direct information retrieval, interactive navigation, and personal watchlist management.

I designed, connected, tested, and refined the workflows, including their routing logic, data structures, API integrations, callback handling, and final Telegram presentation.
