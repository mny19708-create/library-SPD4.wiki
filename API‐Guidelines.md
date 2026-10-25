### 📚 Library Documentation

- **[[Home]]**
- **[[Overview]]**
- **[[Architecture]]**
- **[[API-Guidelines]]**

---

### 🔌 API Endpoints
- **Auth:** 
  - `POST /api/auth/register`
  - `POST /api/auth/login`
- **Room & Booking:** 
  - `POST /api/rooms/book`
  - `POST /api/rooms/check-in`
- **Book Catalog & Hold:** 
  - `GET /api/books`
  - `POST /api/books/reserve` (កក់ ២៤ ម៉ោង)
- **Gamification:** 
  - `GET /api/points/ledger`
  - `POST /api/points/redeem`
  - `GET /api/points/certificate`

---

### ⚙️ Environment Variables
- `.env.example` Template:
  ```env
  PORT=5000
  DATABASE_URL=postgresql://user:password@host:port/dbname
  JWT_SECRET=your_super_secret_jwt_key
  SUPABASE_URL=your_supabase_project_url
  SUPABASE_ANON_KEY=your_supabase_anon_key
