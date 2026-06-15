# 🎬 CineBook — Movie Seat Booking System

A production-grade, full-stack movie seat booking platform built with **React**, **Node.js/Express**, and **MySQL** — engineered specifically to demonstrate industry-standard DBMS concepts for technical interviews.

---

## 📁 Project Structure

```
movie-booking/
├── backend/
│   ├── config/
│   │   └── db.js                  ← MySQL connection pool
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── movieController.js
│   │   ├── showController.js
│   │   └── bookingController.js   ← ⭐ Transaction-heavy core
│   ├── middleware/
│   │   └── authMiddleware.js      ← JWT + RBAC
│   ├── models/
│   │   ├── userModel.js
│   │   ├── movieModel.js
│   │   ├── showModel.js
│   │   └── bookingModel.js        ← ⭐ SELECT...FOR UPDATE locking
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── movieRoutes.js
│   │   ├── showRoutes.js
│   │   └── bookingRoutes.js
│   ├── utils/
│   │   └── jwtHelper.js
│   ├── schema.sql                 ← ⭐ Full normalized schema
│   ├── seed.sql                   ← Demo data
│   ├── server.js
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── api/axios.js
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   ├── MovieCard.jsx
    │   │   ├── SeatMatrix.jsx     ← ⭐ Interactive seat grid
    │   │   └── ProtectedRoute.jsx
    │   ├── context/AuthContext.jsx
    │   └── pages/
    │       ├── HomePage.jsx
    │       ├── LoginPage.jsx
    │       ├── RegisterPage.jsx
    │       ├── MovieDetailPage.jsx
    │       ├── BookingPage.jsx    ← ⭐ 2-phase booking flow
    │       └── MyBookingsPage.jsx
    └── index.html
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- MySQL 8.0+

### 1. Database Setup
```bash
mysql -u root -p
"C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -u root -p
```
```sql
source /path/to/backend/schema.sql;
source /path/to/backend/seed.sql;
```

### 2. Backend
```bash
cd backend
cp .env.example .env        # Fill in your DB credentials
npm install
npm run dev                  # Starts on http://localhost:5000
```

### 3. Frontend
```bash
cd frontend
npm install
npm run dev                  # Starts on http://localhost:5173
```

---

## 🔌 API Reference

### Auth
| Method | Endpoint            | Auth | Description         |
|--------|---------------------|------|---------------------|
| POST   | `/api/auth/register`| ✗    | Register new user   |
| POST   | `/api/auth/login`   | ✗    | Login, returns JWT  |
| GET    | `/api/auth/me`      | ✓    | Get profile         |

### Movies
| Method | Endpoint                              | Auth | Description                          |
|--------|---------------------------------------|------|--------------------------------------|
| GET    | `/api/movies`                         | ✗    | List active movies                   |
| GET    | `/api/movies?title=X&genre=Y&actor=Z` | ✗    | Search (future advanced search hook) |
| GET    | `/api/movies/:id`                     | ✗    | Movie detail + cast + genres         |

### Shows
| Method | Endpoint                      | Auth | Description              |
|--------|-------------------------------|------|--------------------------|
| GET    | `/api/shows/movie/:movieId`   | ✗    | Upcoming shows for movie |
| GET    | `/api/shows/:showId`          | ✗    | Show detail              |

### Bookings ⭐ (Core)
| Method | Endpoint                      | Auth | Description                         |
|--------|-------------------------------|------|-------------------------------------|
| GET    | `/api/bookings/seats/:showId` | ✓    | Seat matrix with real-time status   |
| POST   | `/api/bookings/lock`          | ✓    | **Phase 1** — Pessimistic lock seats |
| POST   | `/api/bookings/confirm`       | ✓    | **Phase 2** — Confirm after payment |
| POST   | `/api/bookings/release`       | ✓    | Release seats (cancel/failure)      |
| GET    | `/api/bookings/my`            | ✓    | User's booking history              |

**Lock request body:**
```json
{ "show_id": 1, "seat_ids": [101, 102, 103] }
```

**Confirm request body:**
```json
{
  "show_id": 1,
  "seat_ids": [101, 102, 103],
  "payment_method": "UPI",
  "payment_ref": "TXN_XYZ123"
}
```

---

## 🎓 DBMS Concepts — Interview Preparation Guide

### 1. Concurrency Control & Pessimistic Locking ⭐

**"How do you prevent two users from booking the same seat?"**

The critical code in `bookingModel.js`:
```sql
BEGIN;
SELECT show_seat_id, status FROM ShowSeats
WHERE show_seat_id IN (101, 102)
FOR UPDATE;              -- ← Exclusive row lock acquired here
-- Concurrent tx blocks on this line until we COMMIT
UPDATE ShowSeats SET status='locked', locked_by=5, locked_until='...'
WHERE show_seat_id IN (101, 102);
COMMIT;                  -- ← Lock released; concurrent tx now unblocks
```

**Why InnoDB?** Only InnoDB supports **row-level locking**. MyISAM uses table-level locks — a single booking would block ALL other bookings on the entire table.

**Alternative — Optimistic Locking** (not used here, but know it):
```sql
UPDATE ShowSeats SET status='locked', version=version+1
WHERE show_seat_id=101 AND status='available' AND version=7;
-- If 0 rows affected → another tx won the race → retry
```
Pessimistic is better for high-contention resources (popular shows). Optimistic is better for low-contention (editing profile data).

---

### 2. ACID Properties

| Property | Implementation in this project |
|----------|-------------------------------|
| **Atomicity** | `conn.rollback()` in every catch block — if payment fails mid-booking, ALL seat updates are undone |
| **Consistency** | FK constraints + ENUM types — a seat cannot reference a non-existent show; status can only be `available/locked/booked` |
| **Isolation** | `FOR UPDATE` gives SERIALIZABLE isolation at the row level; default tx isolation is REPEATABLE READ |
| **Durability** | InnoDB writes to the redo log (WAL) before confirming COMMIT — a server crash after COMMIT won't lose the booking |

---

### 3. Database Normalization (3NF)

**1NF** — No repeating groups. Genres are in `MovieGenres` junction table, not a comma-separated column on `Movies`.

**2NF** — Every non-key column depends on the whole primary key. `ShowSeats.price` depends on `(show_id, layout_id)`, not just one.

**3NF** — No transitive dependencies:
- ❌ Bad: `Shows.theater_city` — city depends on theater, not on the show
- ✅ Good: City is on `Theaters`; Shows JOIN Theaters to get it

**Static vs Dynamic split** (most important design decision):
- `SeatLayouts` — physical seat configuration (rarely changes)
- `ShowSeats` — per-show booking state (changes frequently)
- Mixing them would violate 3NF: seat status would transitively depend on show_id through layout_id

---

### 4. Indexing Strategy

```sql
-- B-Tree index lookup: O(log N) vs full scan O(N)

-- Home page — filters active movies
INDEX idx_movies_active (is_active)

-- Show lookup per movie (movie detail page)
INDEX idx_shows_movie (movie_id)

-- COMPOSITE index — both columns always used together in WHERE clause
-- Much more selective than two separate single-column indexes
INDEX idx_ss_show_status (show_id, status)

-- User bookings page
INDEX idx_bookings_user (user_id)

-- Unique index = implicit constraint + fast lookup
UNIQUE KEY uq_users_email (email)   -- O(1) login lookup
```

**Interview follow-up:** "When would you NOT add an index?"
- Columns with very low cardinality (e.g., `is_active` has only 2 values) — index may not be used
- Heavily written tables — indexes slow down INSERT/UPDATE/DELETE
- Small tables where full scan is faster than index traversal

---

### 5. Connection Pooling

```js
// Instead of: new Connection() per request (~50-100ms overhead)
// We use:     pool.getConnection() (~0.1ms from pool)

const pool = mysql.createPool({
  connectionLimit: 10,      // 10 concurrent DB connections
  waitForConnections: true, // queue instead of crash when pool exhausted
});
```

**Interview:** "What happens when all 10 connections are in use?"
New requests join a wait queue. `queueLimit: 0` means unlimited queue. In production, set a finite queue limit and return 503 when exceeded (load shedding).

---

### 6. Two-Phase Booking (Distributed Systems Pattern)

The booking flow mimics a **Saga Pattern** with compensating transactions:

```
Phase 1 — LOCK (synchronous, immediate COMMIT)
  User clicks "Proceed" → POST /lock
  DB: status = 'locked', locked_until = NOW() + 10min
  Frontend: shows countdown timer, renders payment form

Phase 2 — CONFIRM (after payment gateway callback)
  Payment gateway POSTs webhook → POST /confirm
  DB: status = 'booked', INSERT INTO Bookings

Compensation (if Phase 2 never arrives)
  MySQL Event Scheduler runs release_expired_locks() every 2 min
  DB: status = 'available' WHERE locked_until < NOW()
```

**Why not keep the transaction open during payment?**
Payment takes 2–30 seconds. Holding a DB transaction open that long would hold the `FOR UPDATE` lock, blocking ALL other users from even viewing those seats. By COMMITting the lock, other users can see "⌛ Locked" status without blocking.

---

### 7. Future Extension Points (Zero Rewrite Required)

| Feature | Hook already in schema/code |
|---------|------------------------------|
| **OTP Verification** | `Users.phone`, `Users.is_verified`, `jwtHelper.js` for short-lived tokens |
| **Payment Gateway** | `Bookings.payment_ref`, `Bookings.payment_method`, two-phase confirm flow |
| **Advanced Search** | `MovieGenres`, `MovieCasts`, `searchMovies()` with dynamic WHERE builder |
| **Location-Based** | `Theaters.latitude/longitude`, `Theaters.city`, `idx_theaters_city` index |

---

## 🛡️ Security Checklist

- ✅ Passwords hashed with bcrypt (cost factor 12)
- ✅ JWT for stateless auth (7-day expiry)
- ✅ Parameterized queries throughout (`?` placeholders, never string interpolation)
- ✅ Helmet.js sets secure HTTP headers
- ✅ CORS restricted to known frontend origin
- ✅ Role-based access control middleware (`authorize('admin')`)
- ✅ Seat lock validated against `locked_by = userId` on confirm (prevents session hijacking)
