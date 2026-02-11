# Sally — Enterprise Real-Time Voice AI Platform

<div align="center">

![Voice AI](https://img.shields.io/badge/Voice%20AI-Enterprise-0f2027?style=for-the-badge)
![Real-Time](https://img.shields.io/badge/End--to--End_Latency-<500ms-0f2027?style=for-the-badge)
![Production](https://img.shields.io/badge/Status-Production-success?style=for-the-badge)

**Production-deployed conversational AI platform with real-time voice synthesis, neural turn-taking, and retrieval-augmented response generation.**

Used by 20+ firms across U.S. markets.

</div>

---

> **Note:** This is a portfolio showcase repo. The production codebase is maintained in the [100x.inc](https://100x.inc) organization. This repo documents my contributions, the system architecture I designed, and the engineering decisions behind the platform.

---

## My Role & Contributions

I joined 100x.inc as the **Founding AI Engineer** and led the end-to-end design, development, and deployment of Sally from initial prototype to production. Specifically, I:

- **Designed and built the full voice pipeline** — turn-taking engine, streaming transcription integration, LLM orchestration layer, and neural speech synthesis with progressive streaming
- **Architected the conversation engine** — a stateful DAG-based workflow system that manages multi-turn dialogue across distinct conversation phases, with retrieval-augmented generation for grounded responses
- **Built the RAG pipeline** — semantic chunking, vector similarity search, and an evidence-gating mechanism that prevents the agent from making unsupported claims
- **Engineered sub-500ms end-to-end latency** — optimized every stage of the pipeline from VAD trigger to first audio output, including async retrieval with fallback and progressive TTS streaming
- **Deployed and scaled the platform** — containerized microservices architecture across edge CDN, container platform, and cloud media infrastructure
- **Worked directly with customers** — partnered with real estate firms to gather feedback, iterate on conversation quality, and scale deployments across Arizona and Florida markets

---

## System Architecture

### High-Level Overview

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Browser["Browser<br/>━━━━━━━━━━<br/>WebRTC · Opus Codec"]
    end

    subgraph Edge["Edge Network"]
        CDN["CDN<br/>━━━━━━━━━━<br/>Static Assets · TLS"]
    end

    subgraph Session["Session Management"]
        API["Session API<br/>━━━━━━━━━━<br/>Token Minting · Room Provisioning"]
    end

    subgraph Media["Real-Time Media"]
        SFU["Media Router<br/>━━━━━━━━━━<br/>WebRTC SFU · DTLS-SRTP"]
    end

    subgraph Processing["Voice Processing Cluster"]
        VAD["Turn-Taking<br/>Engine"]
        STT["Speech<br/>Recognition"]
        Agent["Conversation<br/>Engine"]
        TTS["Speech<br/>Synthesis"]
        KB["Knowledge<br/>Retrieval"]
    end

    Browser <-->|WebRTC| SFU
    Browser -->|HTTPS| CDN
    Browser -->|REST| API
    SFU <-->|Audio Frames| VAD
    VAD -->|Speech Segments| STT
    STT -->|Transcripts| Agent
    Agent <-->|Query/Retrieve| KB
    Agent -->|Response Text| TTS
    TTS -->|Synthesized Audio| SFU

    style Client fill:#1a1a2e,color:#fff
    style Edge fill:#16213e,color:#fff
    style Session fill:#0f3460,color:#fff
    style Media fill:#533483,color:#fff
    style Processing fill:#e94560,color:#fff
```

### Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant SFU as Media Router
    participant VAD as Turn-Taking
    participant STT as Speech Pipeline
    participant DAG as Conversation Engine
    participant KB as Knowledge System
    participant TTS as Synthesis

    U->>SFU: Audio stream (WebRTC)
    SFU->>VAD: Decoded PCM
    VAD->>VAD: Neural voice activity detection
    VAD->>STT: Speech segment boundary
    STT->>STT: Streaming recognition
    STT->>DAG: Final transcript
    DAG->>KB: Semantic query
    KB-->>DAG: Retrieved evidence + relevance scores
    DAG->>DAG: Evidence gating · Phase-aware generation
    DAG->>TTS: Response text
    TTS->>SFU: Progressive audio stream
    SFU->>U: Synthesized response

    Note over U,TTS: Interruption: user speech cancels<br/>active synthesis within ~100ms
```

---

## Key Engineering Decisions

### 1. Neural Turn-Taking Over Heuristic VAD

Most voice AI systems use simple energy-based VAD (volume threshold + silence timer). I implemented a neural VAD model with adaptive thresholding and minimum speech/silence duration filtering. This dramatically reduced false triggers and made conversations feel natural rather than robotic.

**The pipeline:**
```
Audio frames → Feature extraction → Neural VAD inference → Activation thresholding
                                                                    ↓
                                              ┌─────────────────────┴──────────────────┐
                                              ↓                                        ↓
                                        SPEECH_START                             SPEECH_END
                                        • Cancel active TTS                      • Commit segment
                                        • Begin buffering                        • Trigger STT finalize
```

### 2. DAG-Based Conversation Engine

Instead of a linear prompt chain, I built the conversation engine as a directed acyclic graph using LangGraph. Each node handles a distinct responsibility — query understanding, context retrieval, response generation — with state passed through the graph. This made the system modular, testable, and easy to extend with new conversation phases.

```mermaid
graph LR
    A["Parse Input"] --> B["Query Understanding<br/>+ Phase Detection"]
    B --> C["Context Retrieval<br/>(async, with timeout)"]
    C --> D["Evidence-Gated<br/>Response Generation"]
    D --> E["Output Sanitization<br/>+ Voice Optimization"]

    style A fill:#2d3436,color:#fff
    style B fill:#0984e3,color:#fff
    style C fill:#00b894,color:#fff
    style D fill:#e17055,color:#fff
    style E fill:#2d3436,color:#fff
```

### 3. Evidence Gating in RAG

A major problem with RAG-powered voice agents is hallucination — the model makes claims that aren't grounded in the knowledge base. I built an evidence-gating layer that checks retrieval relevance scores before generation. If evidence is insufficient, the agent pivots to asking questions rather than fabricating answers. This was critical for maintaining trust in a sales context.

### 4. Progressive TTS Streaming

Instead of waiting for full response generation before synthesis, I pipe text to the TTS engine progressively. Combined with a streaming neural vocoder, this achieves time-to-first-audio under 120ms from the moment text generation begins. The result is a conversation that feels responsive rather than turn-based.

### 5. Interruption Handling

Real conversations involve interruptions. When the turn-taking engine detects user speech during active synthesis, it cancels TTS output within ~100ms, flushes the audio buffer, and starts a new recognition cycle with full conversation context preserved.

---

## Performance

| Pipeline Stage | P50 Latency | P95 Latency |
|:--------------|:------------|:------------|
| Turn detection | <50ms | <80ms |
| Transcription | <250ms | <400ms |
| RAG retrieval | <100ms | <200ms |
| LLM generation (first token) | <150ms | <300ms |
| TTS synthesis (first audio) | <80ms | <150ms |
| **End-to-end** | **<500ms** | **<800ms** |

---

## Tech Stack

| Layer | Technologies |
|:------|:------------|
| **Voice pipeline** | Neural VAD, streaming STT, progressive TTS, WebRTC (DTLS-SRTP) |
| **Conversation engine** | LangGraph, DAG-based state machine, phase-aware prompting |
| **RAG** | Semantic embeddings, vector similarity search, evidence gating |
| **LLM** | GPT-4o-mini for low-latency conversational generation |
| **Infrastructure** | Python, FastAPI, Docker, containerized microservices |
| **Real-time media** | WebRTC SFU, Opus codec, adaptive jitter buffering |
| **Frontend** | Vanilla JS, WebRTC client, AudioContext API |
| **Deployment** | Edge CDN + container platform + cloud media infrastructure |

---

## Architecture Principles

These are the principles I followed while building Sally, and they generalize to any production real-time AI system:

- **Latency is a feature.** Every millisecond matters in voice. I optimized each pipeline stage independently and ran them concurrently where possible.
- **Never hallucinate to a customer.** The evidence-gating layer exists because a voice agent that makes things up destroys trust faster than one that says "let me find out."
- **Interruptions are normal.** Any voice system that can't handle barge-in isn't ready for production.
- **Modularity over monoliths.** The DAG architecture means I can swap any component — STT provider, LLM, TTS engine — without rewriting the system.
- **Sanitize for the medium.** Text that reads well looks terrible when spoken. URLs, markdown, and self-references all get stripped before synthesis.

---

## Impact

- Deployed across **20+ real estate firms** in Arizona and Florida
- Handles **production workloads** with 99.9% uptime
- Reduced average lead qualification time from manual outreach to automated first-contact
- Customer feedback directly shaped conversation design across three major iterations (v1 → v3)

---

<div align="center">

**Built by [Joe Tom Ryan](https://github.com/joetomryan) as Founding AI Engineer at [100x.inc](https://100x.inc)**

Production codebase maintained in the 100x.inc organization.

</div>
