# ShowPass — Event Ticketing & Management System

A full-stack web application for multi-event ticketing, built with Node.js, Express, MySQL, and vanilla HTML/CSS/JS.

> Developed as part of an internship project at a digital marketing agency. Client data has been replaced with simulated dummy data to maintain confidentiality.

---

## Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Auth System** | JWT-based register/login with role-based access control (Admin, Organizer, Attendee) |
| 2 | **Event Management** | Full CRUD for events with type, venue, city, status workflow (draft → published → completed) |
| 3 | **Ticket Booking** | Tier-based seat selection, 10-min hold with cron expiry, DB transaction to prevent overselling |
| 4 | **QR Ticket Generation** | Unique QR code per confirmed booking, base64 PNG, single-use validation endpoint |

---

## Tech Stack

- **Backend:** Node.js, Express.js, MySQL2, JWT, bcryptjs, node-cron, qrcode, uuid
- **Frontend:** HTML5, CSS3, Vanilla JS (no framework)
- **Database:** MySQL

---

## Project Structure

```
showpass/
├── backend/
│   ├── config/
│   │   ├── db.js               # MySQL connection pool
│   │   └── schema.sql          # Full database schema
│   ├── controllers/
│   │   ├── authController.js   # Register, login, getMe, changePassword
│   │   ├── eventController.js  # Event CRUD, status, ticket tiers
│   │   ├── bookingController.js# Booking, payment simulation, cancellation
│   │   └── qrController.js     # QR validation & retrieval
│   ├── middleware/
│   │   └── auth.js             # JWT authentication + role authorization
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── eventRoutes.js
│   │   ├── bookingRoutes.js
│   │   └── qrRoutes.js
│   ├── utils/
│   │   ├── qrGenerator.js      # QR code generation utility
│   │   └── cronJobs.js         # Booking hold expiry background job
│   ├── .env.example
│   ├── package.json
│   └── server.js               # Express app entry point
│
└── frontend/
    ├── index.html              # Event listing + auth
    ├── event-detail.html       # Event detail + booking flow
    └── my-tickets.html         # Attendee ticket dashboard
```

---

## Setup Instructions

### 1. Database
```sql
-- Run the schema file in MySQL
source backend/config/schema.sql
```

### 2. Backend
```bash
cd backend
cp .env.example .env
# Edit .env with your MySQL credentials

npm install
npm start
# API runs on http://localhost:5000
```

### 3. Frontend
Open `frontend/index.html` in a browser directly, or serve with:
```bash
npx serve frontend
```

---

## API Endpoints

### Auth
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/auth/register` | Public | Register new user |
| POST | `/api/auth/login` | Public | Login & receive JWT |
| GET | `/api/auth/me` | Private | Get logged-in user |
| POST | `/api/auth/change-password` | Private | Change password |

### Events
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/events` | Public | List all published events (filter by type, city) |
| GET | `/api/events/:id` | Public | Get event with ticket tiers |
| POST | `/api/events` | Organizer/Admin | Create new event |
| PUT | `/api/events/:id` | Organizer/Admin | Update event details |
| PATCH | `/api/events/:id/status` | Organizer/Admin | Update event status |
| DELETE | `/api/events/:id` | Admin | Delete event |
| POST | `/api/events/:id/tiers` | Organizer/Admin | Add ticket tier |

### Bookings
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/bookings` | Attendee | Create booking (10-min hold) |
| POST | `/api/bookings/:id/pay` | Attendee | Confirm payment (simulated) |
| GET | `/api/bookings/my` | Attendee | Get my bookings with QR |
| GET | `/api/bookings/event/:id` | Organizer/Admin | Get bookings for an event |
| PATCH | `/api/bookings/:id/cancel` | Attendee | Cancel booking |

### QR
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/qr/validate` | Organizer/Admin | Validate ticket QR at entry |
| GET | `/api/qr/booking/:id` | Attendee | Retrieve QR image for booking |

---

## Key Technical Notes

### Booking Hold System
When an attendee books a ticket, seats are temporarily reserved and marked as `held`. A `node-cron` job runs every minute to expire any held bookings whose `hold_expires_at` has passed — restoring the seats automatically.

### Race Condition Prevention
The booking creation uses MySQL transactions with `SELECT ... FOR UPDATE` to lock the ticket tier row, preventing multiple users from booking the same last seats simultaneously.

### QR Code
Each confirmed ticket gets a unique UUID-based token embedded in a QR code (generated as base64 PNG using the `qrcode` npm package). The validation endpoint marks the token as used after the first scan, preventing re-entry.

### Payment Simulation
Payment is simulated — no real gateway is integrated. In production, the `confirmPayment` controller would call the bKash or Nagad API before confirming the booking. This is standard for internship/prototype builds where API credentials are managed by the senior team.
