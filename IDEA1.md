# Technical Architecture: AI-Driven Audio Personalization Engine

---

## 1. Hybrid Data Layer — Relational + Vector

Instead of just storing preferences, the core is a **Contextual Memory Store** built on two complementary layers.

**Relational Database (PostgreSQL / RDS)**
Manages ACID-compliant data — user IDs, subscription tiers, order statuses, and transaction logs.

**Vector Database (Pinecone / Milvus)**
Acts as the **Style-Matching Engine**. User "vibes" (e.g., *"upbeat 80s synth-pop for a marathon runner"*) are converted into embeddings and matched via similarity search against a library of **Success Templates** — previously successful prompts that produced high-quality Suno output. This ensures consistency and quality at scale.

---

## 2. The Generation Pipeline — Suno API Orchestration

Audio generation is inherently asynchronous. The pipeline is designed around that constraint.

**Task Queue (Celery / RabbitMQ)**
The service accepts the request, returns a `202 Accepted` immediately, and pushes the job to a background worker. The client polls for completion rather than waiting on a blocking connection.

**Prompt Engineering Layer**
Raw user text is never passed directly to Suno. A dedicated **Prompt Refiner** (LLM) translates user preferences into Suno-optimised metatags — for example: `[style: Lo-fi, male vocals, 90bpm]`. This layer is the difference between inconsistent output and repeatable quality.

---

## 3. The MCP Layer — Model Context Protocol

An MCP server turns the service into a modular tool consumable by any LLM-based agent — including Claude or internal bots.

**Standardised Schema**
The MCP server exposes clearly defined endpoints:
- `generate_song`
- `check_status`
- `get_spotify_link`

**Interoperability**
This allows the service to be integrated into existing Slack bots, web dashboards, or internal tooling without rewriting any core logic. Any agent that speaks MCP can call it natively.

---

## 4. "Clawbot" Skill and Automation — The Spotify Bridge

Since official Spotify Partner APIs for library writing are gated or expensive, the Skill acts as an **RPA (Robotic Process Automation)** layer.

**Headless Orchestration**
The skill triggers a secure background worker that handles the upload process end-to-end.

**Metadata Injector**
Before upload, the service uses FFmpeg or Mutagen to inject **ID3 tags** (Title, Artist, Album Art) directly into the audio file. This ensures the track appears professional and correctly attributed on the platform from the moment it is processed.

**CDN Hosting**
The file is simultaneously mirrored to a **CloudFront / S3 bucket**, giving the user a direct high-fidelity download link while the Spotify sync propagates in the background.
