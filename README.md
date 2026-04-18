# Kang Ngupi — Sistem Pemesanan Digital via WhatsApp

Sistem pemesanan kopi digital berbasis WhatsApp untuk **Kedai Ngupi Ngupi Purwakarta**.

## Overview

Kang Ngupi adalah asisten digital yang membantu pelanggan memesan kopi dan makanan langsung melalui WhatsApp — tanpa perlu download aplikasi tambahan.

### Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| 💬 Pemesanan WhatsApp | Order via chat, 24/7, bahasa santai |
| 💳 QRIS Otomatis | QR code auto-generate + verifikasi real-time |
| 📊 Dashboard | Monitor pesanan real-time via browser |
| 📱 Integrasi Pawoon POS | Menu sync + order push otomatis |
| 🧾 Struk Digital | Struk otomatis setelah pembayaran |
| 🔔 Notifikasi Status | Update otomatis ke pelanggan via WA |
| ⭐ Feedback & Rating | Rating setelah pesanan selesai |
| 📸 Foto Menu | 76 foto menu, kirim via WA |
| 🛵 Go Ngupi Delivery | Kurir sendiri, ongkir transparan |

### Tech Stack

| Komponen | Teknologi |
|----------|-----------|
| Backend | Node.js, Express.js |
| Database | Supabase (PostgreSQL) |
| Dashboard | Next.js, React, Tailwind CSS |
| POS | Pawoon Open API |
| Payment | Pakasir (QRIS) |
| Messaging | WhatsApp |
| AI Agent | OpenClaw Platform |
| Hosting | Cloud VPS, Nginx, PM2 |

## Arsitektur

```
Pelanggan (WhatsApp) → Kang Ngupi (AI Agent) → Backend (Node.js) → Pawoon POS
                                                    ↓
                                              Supabase (DB)
                                                    ↓
                                            Dashboard (Next.js)
```

## Alur Pemesanan

```
1. Customer chat WhatsApp
2. Kang Ngupi sapa + tanya nama
3. Customer sebut pesanan (bisa pakai alias: "kopsu", "amer")
4. Konfirmasi: item, harga, total, atas nama
5. Pilih pickup atau delivery
6. Pilih bayar QRIS atau COD
7. QRIS: QR auto-generate → bayar → struk digital
8. Order masuk dashboard → diproses → notifikasi ke customer
```

## Screenshots

### WhatsApp Chat Flow
_(lihat folder screenshots/)_

### Dashboard
_(lihat folder screenshots/)_

## Fitur Otomasi

| Fitur | Deskripsi |
|-------|-----------|
| Menu sync | Auto-sync 107 item dari Pawoon setiap hari |
| QRIS auto-cancel | Belum bayar >1 jam → otomatis dibatalkan |
| Payment reminder | Reminder otomatis setelah 30 menit |
| Status notification | Update otomatis ke pelanggan |
| Struk digital | Struk otomatis setelah bayar |
| Feedback request | Minta rating setelah selesai |
| Daily report | Summary penjualan ke admin tiap malam |
| Customer backup | Backup data customer harian |

## Keamanan

- Enkripsi end-to-end WhatsApp
- HTTPS + SSL
- Security headers (Helmet)
- Anti prompt injection
- Rate limiting
- Input validation
- Webhook secret verification

## Delivery — Go Ngupi

Layanan delivery dengan kurir sendiri:

| Zona | Jarak | Tarif |
|------|-------|-------|
| Zona 1 | 0-2 km | Rp 8.000 |
| Zona 2 | 2-5 km | Rp 10.000 + Rp 2.000/km |
| Zona 3 | 5-8 km | Rp 16.000 + Rp 3.000/km |

Keunggulan vs ojol:
- 0% komisi (GoFood/Grab: 20-35%)
- Harga menu sama (tanpa markup)
- Kurir standby di kedai
- 100% branding kedai

## Kemampuan Asisten

- Kenali alias menu ("kopsu" → Es Kopi Susu Original)
- Ingat nama pelanggan
- Kirim foto menu jika diminta
- Handle komplain dan reservasi
- Tolak pertanyaan teknis (keamanan)
- Adaptif waktu (pagi: semangat, malam: supportive)

## Live Demo

- 🌐 Dashboard: [ngupingupi.me/app](https://ngupingupi.me/app)
- 📱 WhatsApp: [+62 877-8643-4813](https://wa.me/6287786434813)

## Screenshots

### Order Flow
![Order Flow](screenshots/wa-order-flow.jpg)

### QRIS Payment
![QRIS Payment](screenshots/wa-qris-payment.jpg)

---

**Developed by Acid — Digital Solutions**
