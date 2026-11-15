Markdown# 📚 Database Reference & API Conventions

## 1. Overview
The Ebook Reading platform allows users to browse ebooks (PDFs hosted on Google Drive), track their reading progress, earn a certificate upon completion, and save their favorite books.

### Summary of Tables
| Table | Purpose |
| :--- | :--- |
| `categories` | Ebook categories / genres |
| `ebooks` | Ebook metadata, PDF link, and cover image |
| `users` | Registered user accounts |
| `user_reading_progress` | Per-user, per-ebook reading state and certificate tracking |
| `favorites` | Bookmarked/favorite books for each user |

> **Note:** All primary keys are UUIDs, except `favorites.id`, which is a serial integer.

---

## 2. Entity Relationships

```text
categories 1 ──── * ebooks 1 ──── * user_reading_progress * ──── 1 users
                      │                                              │
                      └──────────── * favorites * ───────────────────┘
```
Foreign Key Cascades & Deletion Rulesebooks.category_id → categories.id: ON DELETE SET NULL (The ebook is kept, but its category is cleared to NULL).user_reading_progress.user_id → users.id: ON DELETE CASCADEuser_reading_progress.ebook_id → ebooks.id: ON DELETE CASCADEfavorites.user_id → users.id: ON DELETE CASCADEfavorites.book_id → ebooks.id: ON DELETE CASCADE3. Database Schema (Tables Detail)3.1. categoriesColumnTypeConstraintsDescriptionidUUIDPK, DEFAULT gen_random_uuid()Category IDnameTEXTNOT NULL, UNIQUECategory namedescriptionTEXTOptionalOptional descriptioncreated_atTIMESTAMPTZNOT NULL, DEFAULT now (UTC)Creation timestamp3.2. ebooksColumnTypeConstraintsDescriptionidUUIDPK, DEFAULT gen_random_uuid()Ebook IDtitleTEXTNOT NULLTitle of the ebookdescriptionTEXTOptionalOptional descriptionpdf_urlTEXTNOT NULLGoogle Drive direct link to the PDFcategory_idUUIDFK → categories.idAssociated categoryimage_urlTEXT-Cover image URLestimated_reading_timeINTEGERDEFAULT 0Estimated reading time (in minutes)created_atTIMESTAMPTZNOT NULL, DEFAULT now (UTC)Creation timestamp3.3. usersColumnTypeConstraintsDescriptionidUUIDPK, DEFAULT gen_random_uuid()User IDusernameVARCHAR(100)NOT NULLDisplay nameemailVARCHAR(150)NOT NULL, UNIQUELogin email addresspasswordVARCHAR(255)NOT NULLPassword hash (never plain text)created_atTIMESTAMPDEFAULT CURRENT_TIMESTAMPRegistration timestamp3.4. user_reading_progressColumnTypeConstraintsDescriptionidUUIDPK, DEFAULT gen_random_uuid()Row IDuser_idUUIDFK → users.idReader IDebook_idUUIDFK → ebooks.idEbook being readis_completedBOOLEANDEFAULT FALSEFinished reading statuscertificate_issued_atTIMESTAMPNULL until completedTimestamp when certificate was issuedcurrent_pageINTEGERDEFAULT 0Last page reachedreading_secondsINTEGERDEFAULT 0Total reading time in seconds (source of truth)reading_duration_minutesINTEGERDEFAULT 0Legacy field, kept for compatibilitylast_read_atTIMESTAMPDEFAULT NOW()Last reading activity timestampUnique Constraint: user_ebook_unique (user_id, ebook_id) — Ensures only one progress record exists per user per ebook.3.5. favoritesColumnTypeConstraintsDescriptionidSERIALPKRow IDuser_idUUIDNOT NULL, FK → users.idOwner user IDbook_idUUIDNOT NULL, FK → ebooks.idFavorited ebook IDcreated_atTIMESTAMPDEFAULT CURRENT_TIMESTAMPTimestamp when addedUnique Constraint: unique_user_book (user_id, book_id) — Prevents a user from favoriting the exact same book twice.4. Consolidated SQL Schema (Fresh Database Setup)You can run this complete script safely on a fresh database:SQL-- 1. Categories
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL UNIQUE,
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 2. Ebooks (PDF stored as a Google Drive link)
CREATE TABLE ebooks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title TEXT NOT NULL,
    description TEXT,
    pdf_url TEXT NOT NULL,
    category_id UUID REFERENCES categories(id) ON DELETE SET NULL,
    image_url TEXT,
    estimated_reading_time INTEGER DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 3. Users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 4. Reading progress
CREATE TABLE user_reading_progress (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    ebook_id UUID REFERENCES ebooks(id) ON DELETE CASCADE,
    is_completed BOOLEAN DEFAULT FALSE,
    certificate_issued_at TIMESTAMP,
    reading_duration_minutes INTEGER DEFAULT 0,
    reading_seconds INTEGER DEFAULT 0,
    current_page INTEGER DEFAULT 0,
    last_read_at TIMESTAMP DEFAULT NOW(),
    CONSTRAINT user_ebook_unique (user_id, ebook_id)
);

-- 5. Favorites
CREATE TABLE favorites (
    id SERIAL PRIMARY KEY,
    user_id UUID NOT NULL,
    book_id UUID NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_book FOREIGN KEY (book_id) REFERENCES public.ebooks(id) ON DELETE CASCADE,
    CONSTRAINT unique_user_book UNIQUE (user_id, book_id)
);
5. Business RulesProgress Upserts: Reading progress must be upserted using the unique key (user_id, ebook_id) via: INSERT ... ON CONFLICT (user_id, ebook_id) DO UPDATE.Reading Time Handling: Reading time is tracked in reading_seconds. Convert to minutes in API responses (reading_seconds / 60). Avoid writing new logic to reading_duration_minutes.Completion & Certificates: When is_completed turns TRUE, set certificate_issued_at = NOW() exactly once. Never overwrite an existing timestamp value.Favorites Idempotency: Adding an already favorited book returns a conflict, so handle it idempotently using ON CONFLICT DO NOTHING.Category Deletion: Deleting a category does not delete its associated ebooks; their category_id simply updates to NULL.6. API ConventionsGeneral ConfigurationsBase Path: /apiFormat: JSON request and response bodies using snake_case field naming.Data Types: IDs are UUID strings; timestamps follow ISO 8601 (UTC).Authentication: Protected routes require the header: Authorization: Bearer <token>Endpoints ListMethodPathDescriptionPOST/api/auth/registerCreate a new user accountPOST/api/auth/loginLog in and receive an authentication tokenGET/api/categoriesList all ebook categoriesGET/api/ebooksList ebooks (Supports query parameters: ?category_id=, ?search=, ?page=, ?limit=)GET/api/ebooks/:idGet details for a specific ebookGET/api/me/progressGet all reading progress records for the current userGET/api/me/progress/:ebook_idGet reading progress for a specific ebookPUT/api/me/progress/:ebook_idUpdate page, seconds, and completion status (Upsert)GET/api/favoritesList all favorite books for the current userPOST/api/favoritesAdd a book to favorites ({ "book_id": "..." })DELETE/api/favorites/:book_idRemove a book from favoritesExample Request: Update ProgressHTTPPUT /api/me/progress/3f2b8c1e-0000-0000-0000-000000000000
Content-Type: application/json

{
  "current_page": 42,
  "reading_seconds": 1830,
  "is_completed": false
}
Status Codes & Error Format200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 404 Not Found, 409 Conflict (Duplicate email, duplicate favorite)Error Response Body Example:JSON{
  "error": {
    "code": "FAVORITE_EXISTS",
    "message": "This book is already in your favorites."
  }
}
7. Security NotesPassword Hashing: Always hash user passwords with bcrypt or argon2 before storing them in users.password. Never return the password field in any API response.User Context: Always retrieve the user_id securely from the authenticated token payload rather than trusting values sent in the request body.Supabase Row Level Security (RLS): Enable RLS on user_reading_progress and favorites tables so that users can strictly read and modify only their own data records.Google Drive Link Configuration: PDF links (pdf_url) hosted on Google Drive must be shared publicly with the "Anyone with the link" permission so the reader frontend can load and render them correctly.