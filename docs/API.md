# API Reference — Kang Ngupi Backend

Base URL: `https://ngupingupi.me`

## Health

### GET /health
Check backend status.

**Response:**
```json
{
  "ok": true,
  "service": "ngupi-backend",
  "uptime": 3600,
  "memoryMB": 45,
  "db": "ok"
}
```

## Orders

### GET /dashboard/orders
List orders with filters.

**Query params:**
- `status` — filter by status (comma-separated)
- `page` — page number
- `limit` — items per page
- `show_all` — include unpaid orders

### GET /dashboard/orders/:id
Get order detail.

### PATCH /dashboard/orders/:id/status
Update order status.

**Body:**
```json
{
  "status": "preparing|on_the_way|ready_for_pickup|completed|cancelled"
}
```

**Auto-triggers:**
- Customer WA notification on status change
- Feedback request on completed
- Digital receipt on payment confirmed

## Dashboard Stats

### GET /dashboard/stats
Get daily statistics.

**Response:**
```json
{
  "ok": true,
  "data": {
    "totalOrders": 15,
    "totalRevenue": 450000,
    "pendingOrders": 2,
    "completedOrders": 13
  }
}
```

## SSE (Server-Sent Events)

### GET /dashboard/events
Real-time order updates stream.

**Events:**
- `order_update` — order status changed
- `new_order` — new order received

## Webhooks

### POST /webhooks/pakasir
Pakasir payment webhook (QRIS verification).

### POST /webhooks/pawoon
Pawoon POS webhook (dine-in transactions).

## Auth

### POST /dashboard/auth/login
Dashboard login.

**Body:**
```json
{
  "username": "admin",
  "password": "..."
}
```

**Response:**
```json
{
  "ok": true,
  "token": "jwt...",
  "user": { "id": "...", "username": "admin", "role": "admin" }
}
```

All dashboard endpoints require `Authorization: Bearer <token>` header.
