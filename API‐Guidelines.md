# API Guidelines & Standards

## 🌐 Base URL Format
`https://api.library.domain/v1`

## 🔑 Authentication
All protected routes require a Bearer JWT Token in headers:
`Authorization: Bearer <jwt_token>`

## 📩 Response Structure
```json
{
  "success": true,
  "data": {},
  "message": "Operation completed successfully"
}
### 4. បង្កើតទំព័រ `_Sidebar` សម្រាប់ Navigation លើ Wiki

បង្កើតទំព័រមួយក្នុង Wiki ដាក់ឈ្មោះថា **`_Sidebar`** ហើយ Paste ខ្លឹមសារនេះចូល៖

```markdown
### 📚 Library Documentation

- **[[Home]]**
- **[[Overview]]**
- **[[Architecture]]**
- **[[API-Guidelines]]**
5 API Endpoints
Auth Endpoints: POST /api/auth/register, POST /api/auth/login

Room & Booking Endpoints: POST /api/rooms/book, POST /api/rooms/check-in

Book Catalog & Hold Endpoints: GET /api/books, POST /api/books/reserve (សម្រាប់កក់ ២៤ ម៉ោង)

Gamification Endpoints: GET /api/points/ledger, POST /api/points/redeem, GET /api/points/certificate

6. Environment Variables Specification (.env.example)
7Template នៃ .env ក្នុង Documentation ដើម្បីឱ្យសមាជិកក្រុមដឹងថាត្រូវកំណត់ Variable អ្វីខ្លះ៖

Code snippet
PORT=5000
DATABASE_URL=postgresql://user:password@host:port/dbname
JWT_SECRET=your_super_secret_jwt_key
SUPABASE_URL=your_supabase_project_url
SUPABASE_ANON_KEY=your_supabase_anon_key
