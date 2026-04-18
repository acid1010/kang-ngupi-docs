# Changelog — Kang Ngupi

## 2026-04-18

### Features
- Digital receipt — struk otomatis ke WA setelah QRIS confirmed
- Daily sales report — cron 21:00 WIB ke WA admin
- Customer data backup — daily 22:00 WIB
- Pawoon webhook endpoint — receive POS transactions
- Pawoon sales type mapping (SB-Delivery, SB-Pickup)

### Performance
- QRIS fire-and-forget — instant reply, QR sent async (20s → 3s perceived)
- Internal scheduler — replace 3 OpenClaw crons, save 36 agent wakes/day
- Lazy-load menu — skip 30KB read on first message (9.4s → 5.4s)
- QRIS backend optimization — remove queue delay, direct DB create (10s → 5s)
- QR image size reduced (720px → 400px)

### Security
- Anti prompt injection rules (10+ trigger words)
- Helmet security headers
- Pawoon webhook payload validation (50KB limit)
- UUID validation on dashboard status update

### Rebrand
- SobatNgupi → Kang Ngupi
- Ngupi Express → Go Ngupi (customer-facing)
- Dashboard title + login + sidebar updated

### Bug Fixes
- go_ngupi → ngupi_express DB constraint (4 code paths)
- Konfirmasi "Atas nama:" enforcement
- Ongkir display format updated
- Feedback trigger: delivered → completed

## 2026-04-17

### Features
- Go Ngupi delivery system (ongkir calculator, 3 zones, max 8km)
- Customer WA notifications on status change
- Menu images (76 from Pawoon) + send via WA
- Dashboard simplified flow (8 → 3 steps)
- Dashboard favicon + PWA icons
- Integration test (17 tests)

### Bug Fixes
- 14 critical bugs fixed (see MEMORY.md for full list)
- Payment poller scope bug (courier + Pawoon silently failing)
- QRIS double message
- Pawoon payment method mapping
- Dashboard crashes (status update, filter, timestamp columns)
