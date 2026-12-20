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

## Key Engineering Highlights

- **Polite-Peer Glare Resolution (WebRTC):** Implements deterministic offer/answer collision handling so simultaneous call initiations or renegotiations resolve cleanly without stuck ICE states.
- **Dead-Peer Lease Eviction (WSS MQTT):** Uses expiring peer leases over WSS MQTT signaling to detect dropped clients and evict stale presence/call state automatically, backed by HTTPS relay fallbacks for restrictive networks.
- **Multi-Schema Prisma ORM & PostgreSQL (Supabase):** Separates messaging, social, auth, and operational concerns across PostgreSQL schemas with strict Zod v4 runtime validation and NextAuth v4 session enforcement.
- **Upstash Redis Rate Limiting & Caching:** Protects API routes from abuse and lowers database read latency for high-frequency messaging and presence checks.
- **RFC 9110 ETag Edge Caching (`304 Not Modified`):** Eliminates redundant payload transfers on unchanged resources across Web, PWA, and Electron clients.
- **Standalone Electron Windows Builds:** Packages the same Next.js client into a desktop app with native system-tray alerts and background notifications.

## Tech Stack

- **Frontend / Desktop:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, PWA, Electron
- **Backend / Data:** PostgreSQL (Supabase), multi-schema Prisma ORM, Upstash Redis, NextAuth v4, Zod v4
- **Real-Time / Security:** WebRTC (`DTLS-SRTP`), WSS MQTT signaling, HTTPS relay fallback, client-side E2EE, RFC 9110 ETags
