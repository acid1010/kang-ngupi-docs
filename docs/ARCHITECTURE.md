# Arsitektur Sistem — Kang Ngupi

## Komponen

### 1. WhatsApp Agent (Kang Ngupi)
- Platform: OpenClaw
- Model: GPT-5.4 (OpenAI)
- Fungsi: Terima pesanan, konfirmasi, handle pembayaran
- Persona: Barista tongkrongan, santai, natural

### 2. Backend API (Node.js)
- Framework: Express.js
- Port: 3001
- Fungsi: Bridge antara agent dan services
- Features:
  - Order management (CRUD)
  - QRIS payment (Pakasir integration)
  - Pawoon POS sync
  - WhatsApp notifications (wacli)
  - Internal scheduler (node-cron)

### 3. Database (Supabase)
- Engine: PostgreSQL
- Tables: orders, order_items, payments, users
- Auth: Service role key (server-side only)

### 4. Dashboard (Next.js)
- Framework: Next.js 15 + React
- Styling: Tailwind CSS
- Features:
  - Real-time order monitoring (SSE)
  - Status management (3-step flow)
  - Statistics cards
  - User management

### 5. Payment (Pakasir)
- Provider: Pakasir QRIS
- Flow: Create → QR generate → Send to WA → Verify (webhook + poller)
- Auto-cancel: 1 hour unpaid
- Reminder: 30 minutes

### 6. POS Integration (Pawoon)
- Sync: Menu auto-sync daily (107 items + 76 photos)
- Push: Order auto-push after payment confirmed
- Webhook: Receive POS transactions (dine-in)
- Sales types: SB-Delivery, SB-Pickup

## Data Flow

```
Customer → WhatsApp → OpenClaw Agent → State File (local)
                                            ↓
                                      sync-state.js
                                            ↓
                                    Backend API (/bridge)
                                     ↙        ↘
                              Supabase DB    Pakasir QRIS
                                  ↓              ↓
                            Dashboard SSE    WhatsApp QR
                                  ↓
                            Admin actions
                                  ↓
                          Status notifications → WhatsApp
                          Courier notifications → WhatsApp
                          Pawoon POS push
```

## Internal Scheduler

| Task | Schedule | Description |
|------|----------|-------------|
| QRIS remind/cancel | */10 9-22 WIB | Remind 30min, cancel 1hr |
| Expire stale | */6h | Move >24h orders to expired |
| Cleanup drafts | 00:00 WIB | Delete unpaid drafts |
| Customer backup | 22:00 WIB | Backup customer data |

## Security Layers

1. **Transport**: HTTPS + SSL (Let's Encrypt)
2. **Headers**: Helmet (X-Frame, HSTS, X-Content-Type)
3. **Auth**: JWT for dashboard, webhook secrets for Pakasir
4. **Rate Limiting**: API 100/min, login 5/min, webhook 30/min
5. **Input Validation**: UUID check, status whitelist, payload size limit
6. **Prompt Security**: Anti-injection rules, trigger word blocking
7. **Data**: Supabase RLS, service role key server-side only
