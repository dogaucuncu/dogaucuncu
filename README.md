## Doğa Üçüncü

Software engineer in Ankara, Türkiye. I work on backend services and security tooling,
with a background in embedded control software — three years writing STM32 firmware in C
and the C#/.NET operator interfaces that drive remotely operated vehicles, plus the test
engineering on those same systems: reproducing field faults and proving the fix held
across units and operating conditions.

That background is the through-line in what I build now. The interesting part of a system
is rarely the happy path — it is what happens when a link drops mid-transfer, a payment
callback replays, a device reboots half-way through a write, or an operator sends the one
command nobody wrote a test for.

### Selected work

| Project | What it is | Stack |
|---|---|---|
| [aegis](https://github.com/dogaucuncu/aegis) | Self-hosted mini-SOC: endpoint telemetry over mTLS, YAML rule engine, tamper-evident hash-chained event log, ML detection (NIDS, phishing, UEBA, DGA) and a web/port scanner whose findings carry MITRE ATT&CK or OWASP LLM identifiers | Python, FastAPI, scikit-learn, React |
| Qrpay *(private)* | Multi-tenant QR ordering and at-table payment SaaS. Marketplace payment split so each restaurant settles to its own IBAN; ordering and waiter channels merge into one open tab | NestJS, Next.js, PostgreSQL, Prisma, Redis |
| Rotaract ABRK *(private)* | Member and meeting management platform for a club with 650+ meetings of history. Permissions bound to elected office rather than role flags, so authority expires with the term | NestJS, Next.js, Expo, PostgreSQL, BullMQ |
| [ai-trade-bot](https://github.com/dogaucuncu/ai-trade-bot) | Autonomous crypto and equities trading system: LSTM price model, ensemble strategy engine, backtesting, and a layered risk manager with a sentiment gate that vetoes orders opening against strongly adverse news | Python, PyTorch, FastAPI, SQLAlchemy |
| [instatracker](https://github.com/dogaucuncu/instatracker) | Local-first Instagram follower tracker — snapshot diffing to detect unfollowers, blockers and deactivated accounts. No data leaves the machine | Python, FastAPI, SQLite |

### Background

- **Embedded and systems** — STM32 firmware in C, device drivers, TCP/IP, CUDA; hardware-in-the-loop and field-fault test engineering on remotely operated vehicles.
- **Backend** — Node.js, NestJS, Express, FastAPI, .NET; PostgreSQL, MongoDB, Redis, BullMQ; Docker, Nginx, GitHub Actions.
- **Security** — AES-GCM, Ed25519, X25519 ECDH, Argon2, JWT, TOTP; OWASP Top 10 and OWASP LLM Top 10; CodeQL in CI.
- **Frontend and mobile** — React, Next.js, Flutter, SwiftUI, React Native (Expo).

Outside engineering I served as president of the Ankara Bahçelievler Rotaract Club for the
2025–2026 term, and I sail competitively out of Bodrum.

📫 [LinkedIn](https://www.linkedin.com/in/doga-ucuncu) · dogaucuncu@hotmail.com
