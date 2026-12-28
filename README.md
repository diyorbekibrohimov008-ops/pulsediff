# PulseDiff

> **Website & API Uptime Monitoring with 30-Second Checks, Live Response Diffs, Auto-Healing Webhooks, and White-Label Status Pages**

Watch your websites and APIs around the clock and inspect the exact change when something breaks: **30-second checks**, **white-label status pages**, **live JSON/HTML response-body diffing**, and **optional auto-healing webhooks**.

---

## Live Production Demo
- **Live App Dashboard:** [https://pulsediff-uptime.vercel.app](https://pulsediff-uptime.vercel.app)
- **Public White-Label Status Page:** [https://pulsediff-uptime.vercel.app/s/default](https://pulsediff-uptime.vercel.app/s/default)

---

## Key Capabilities
- **Check Frequency:** 30-second monitoring intervals.
- **Status Pages:** Custom domain CNAME verification and white-label branding (`hidePlatformBranding` enabled by default).
- **Outage Context:** Structural JSON field diff, HTTP header diff, and HTML error trace diff against the saved healthy baseline.
- **TLS & Latency Breakdown:** Complete socket waterfall (`DNS`, `TCP`, `TLS`, `TTFB`, `Body Transfer`) plus X.509 certificate metadata.
- **Remediation:** Auto-healing webhooks with HMAC-SHA256 signing and cooldown guardrails.

---

## Key Features

### 1. Live Response Body & Header Diffing
Whenever a watched website or API fails or changes unexpectedly:
- Captures the exact JSON response or HTML error page returned during the failure.
- Computes structural JSON field differences against the saved healthy baseline (added, removed, or modified fields) plus HTTP header diffs.
- Displays a clear unified diff so you immediately see *what* changed before digging through server logs.

### 2. Optional Auto-Fix Rules (Auto-Healing Webhooks)
Turn downtime alerts into automatic recovery:
- **Supported Providers:** Vercel deploy hooks, GitHub Actions dispatch (`workflow_dispatch`), AWS Lambda function URLs, and Custom webhooks.
- **HMAC-SHA256 Signing:** Outbound payloads can be signed with `x-pulsediff-signature`.
- **Guardrails:** Consecutive failure thresholds, cooldown timers to prevent restart loops, and masked sensitive headers in logs.
- **Incident Lifecycle:** Delivery logs record request payloads, response codes, and latency, and automatically mark incidents resolved once the next probe succeeds.

### 3. Connection Speed Breakdown & SSL Inspector
Every check captures microsecond-level timing across a fresh socket:
- `DNS Lookup`, `TCP Connect`, `TLS Handshake`, `TTFB (Server)`, and `Body Transfer`.
- **SSL / TLS Inspector:** Protocol version, cipher suite, subject/issuer CN, SANs, and days remaining before certificate expiry.

### 4. White-Label Status Pages
- Hosted at `/s/:slug` with your brand name, logo, accent color, dark/light theme, and custom domain CNAME verification.
- `hidePlatformBranding` is enabled by default — zero PulseDiff watermarks.

### 5. Built-In Outage Sandbox
Includes local test endpoints (`/api/sim/target` and `/api/sim/restart`) so you can safely simulate HTTP 500 JSON failures, HTTP 502 HTML crash pages, and 750ms latency spikes and watch live diffing and automatic recovery in action.

---

## Architecture & Deployment

- **Vercel:** Serverless API routing (`api/handler.ts`) with `@vercel/blob` (`VercelBlobKvStore`).
- **Standalone Node.js / Docker:** `server.mjs` with an embedded 15-second scheduler loop, local file storage (`FileKvStore`), and `Dockerfile`.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS v4, Lucide Icons, Vite
- **Backend:** Node.js 20+ (24 recommended), REST API (`/api/*`), Vercel Serverless
- **Storage:** Pluggable KV Store (`VercelBlobKvStore`, `FileKvStore`, `MemoryKvStore`)
- **Testing:** Vitest covering response diffing, probe engine, SSRF guardrails, auto-heal webhooks, and HTTP server

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/diyorbekibrohimov008-ops/pulsediff.git
cd pulsediff

# Install dependencies
npm install

# Run development server
npm run dev

# Run tests
npm test

# Run type check
npm run typecheck

# Build for production
npm run build
```

The app will be available locally at `http://localhost:3000` (or set `PORT=<port>`).

---

## License

MIT License.
