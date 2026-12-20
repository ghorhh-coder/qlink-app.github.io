# Q-Link v3.0 — System Architecture Showcase

> **Note:** The application source code is private. This repository hosts the public documentation site and architectural overview for **Q-Link v3.0** — a full-stack real-time E2EE messaging, social, and WebRTC calling platform across **Web, PWA, and Electron Desktop**.
>
> **Live App:** https://q-link-v3-0.vercel.app/

## System Architecture

```mermaid
flowchart LR
    subgraph Clients["Clients (Web / PWA / Electron Desktop)"]
        UI["Next.js 16 + React 19 UI<br/>Zero-Knowledge E2EE"]
        RTC["WebRTC Media Engine<br/>DTLS-SRTP Audio/Video"]
    end

    subgraph Edge["API & Edge Layer"]
        API["Next.js 16 App Router API<br/>NextAuth v4 + Zod v4"]
        ETAG["RFC 9110 ETag Middleware<br/>304 Not Modified"]
    end

    subgraph Realtime["Signaling & Fallback"]
        MQTT["WSS MQTT Signaling<br/>Dead-Peer Lease Eviction"]
        RELAY["HTTPS Relay Fallback"]
    end

    subgraph Data["Data & Protection"]
        REDIS["Upstash Redis<br/>Rate Limiting & Caching"]
        PG["PostgreSQL (Supabase)<br/>Multi-Schema Prisma ORM"]
    end

    UI <-->|HTTPS / ETag| ETAG --> API
    API <--> REDIS
    API <--> PG
    UI <-->|Signaling| MQTT
    UI -.->|Fallback| RELAY
    RTC <-->|P2P DTLS-SRTP| RTC
```

## Database & Signaling Overview

### Multi-Schema Database Layout (PostgreSQL + Prisma)
- **Domain Isolation:** Separates authentication/sessions, real-time messaging/conversations, social graph/posts, and operational metadata across dedicated PostgreSQL schemas managed via multi-schema Prisma ORM on Supabase.
- **Validation & Access Control:** Every API mutation passes through **Zod v4** runtime schema validation and **NextAuth v4** session checks before touching Prisma.
- **Hot-Path Caching & Rate Limiting:** **Upstash Redis** sits in front of high-frequency endpoints to enforce per-user rate limits, cache hot reads, and shield PostgreSQL from burst traffic.
- **Bandwidth Optimization:** **RFC 9110 ETag** middleware returns `304 Not Modified` on unchanged payloads across Web, PWA, and Electron clients.

### Signaling & Call Lifecycle (WSS MQTT + WebRTC)
- **Polite-Peer Glare Resolution:** Assigns deterministic polite/impolite roles during simultaneous WebRTC SDP offer/answer collisions so calls never stall in incompatible ICE states.
- **Dead-Peer Lease Eviction:** Clients maintain expiring presence/session leases over **WSS MQTT**; disconnected peers are evicted automatically rather than leaving zombie call state.
- **HTTPS Relay Fallback:** When strict corporate NATs or firewalls block direct signaling or P2P media paths, traffic falls back gracefully over HTTPS relays.

## Key Engineering Highlights

- **Polite-Peer Glare Resolution (WebRTC):** Deterministic offer/answer collision handling keeps simultaneous call initiations and renegotiations reliable.
- **Dead-Peer Lease Eviction (WSS MQTT):** Expiring leases detect dropped clients and clean up stale presence/call state automatically.
- **Multi-Schema Prisma ORM & PostgreSQL (Supabase):** Clean separation of concerns across schemas with strict Zod v4 validation and NextAuth v4 enforcement.
- **Upstash Redis Rate Limiting & Caching:** Protects API routes and reduces database latency under burst load.
- **RFC 9110 ETag Edge Caching (`304 Not Modified`):** Eliminates redundant payload transfers across Web, PWA, and Electron clients.
- **Standalone Electron Windows Builds:** Packages the same Next.js client into a desktop app with native system-tray alerts and background notifications.

## Tech Stack

- **Frontend / Desktop:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, PWA, Electron
- **Backend / Data:** PostgreSQL (Supabase), multi-schema Prisma ORM, Upstash Redis, NextAuth v4, Zod v4
- **Real-Time / Security:** WebRTC (`DTLS-SRTP`), WSS MQTT signaling, HTTPS relay fallback, client-side E2EE, RFC 9110 ETags
