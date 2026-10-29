<html>
<body>
<!--StartFragment--><html><head></head><body><response-element class="no-md md-has-block-component" ng-version="0.0.0-PLACEHOLDER" style="--animation-duration: 485ms; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><code-block _nghost-ng-c1667141901="" class="ng-tns-c1667141901-90 enable-luminous-code-block ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><div _ngcontent-ng-c1667141901="" class="code-block ng-tns-c1667141901-90 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:W1sicl83YTI2NTdjYWU0YTNlMWQ3IiwiY19lZDUzMDIzOTAwNzRmMjE3IixudWxsLCJyY18xNzZlYTYyOGM1N2YzZGI0IixudWxsLG51bGwsImttIixudWxsLDEsbnVsbCxudWxsLDAsMF1d" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwiUx_PVkN6XAxUAAAAAHQAAAAAQjAY" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><div _ngcontent-ng-c1667141901="" class="formatted-code-block-internal-container ng-tns-c1667141901-90" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><div _ngcontent-ng-c1667141901="" class="animated-opacity ng-tns-c1667141901-90" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><pre _ngcontent-ng-c1667141901="" class="ng-tns-c1667141901-90" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><code _ngcontent-ng-c1667141901="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1667141901-90" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><span class="hljs-section" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"># 🗄 Database Schema &amp; API Documentation</span>

ទំព័រនេះពិពណ៌នាអំពីទម្រង់រចនាសម្ព័ន្ធទិន្នន័យ (Database Schema) និងចំណុចតភ្ជាប់ (API Endpoints) សម្រាប់ប្រព័ន្ធ <span class="hljs-strong" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">**Library System**</span>។

---

<span class="hljs-section" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">## 1. Database Schema (PostgreSQL)</span>

ប្រព័ន្ធប្រើប្រាស់ <span class="hljs-strong" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">**PostgreSQL**</span> សម្រាប់រក្សាទុកទិន្នន័យអ្នកប្រើប្រាស់ និងព័ត៌មានសៀវភៅ។

<span class="hljs-section" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">### 1.1. តារាង `users` (គណនីអ្នកប្រើប្រាស់)</span>
រក្សាទុកព័ត៌មានគណនី និងពាក្យសម្ងាត់របស់អ្នកប្រើប្រាស់។

| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| <span class="hljs-code" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">`id`</span> | SERIAL | PRIMARY KEY | លេខសម្គាល់អ្នកប្រើប្រាស់ (Auto-increment) |
| <span class="hljs-code" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">`username`</span> | VARCHAR(100) | UNIQUE, NOT NULL | ឈ្មោះគណនីប្រើប្រាស់ |
| <span class="hljs-code" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">`password`</span> | VARCHAR(255) | NOT NULL | ពាក្យសម្ងាត់ (Hashed) |
| <span class="hljs-code" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">`created_at`</span> | TIMESTAMP WITH TIME ZONE | DEFAULT CURRENT<span class="hljs-emphasis" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">_TIMESTAMP | កាលបរិច្ឆេទបង្កើតគណនី |

### 1.2. តារាង `books` (ព័ត៌មានសៀវភៅ)
រក្សាទុកព័ត៌មានសៀវភៅ, តំណភ្ជាប់ Google Drive, និងរូបភាពគម្របសៀវភៅជា Base64។

| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | SERIAL | PRIMARY KEY | លេខសម្គាល់សៀវភៅ |
| `title` | VARCHAR(255) | NOT NULL | ចំណងជើងសៀវភៅ |
| `author` | VARCHAR(150) | NULLABLE | ឈ្មោះអ្នកនិពន្ធ |
| `category` | VARCHAR(100) | NOT NULL | ប្រភេទទឹកដី/ប្រភេទសៀវភៅ |
| `drive_</span>link` | TEXT | NOT NULL | តំណភ្ជាប់ Google Drive (PDF) |
| <span class="hljs-code" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">`cover_image`</span> | TEXT | NULLABLE | រូបភាពគម្របសៀវភៅ (ទម្រង់ Base64 String) |
| <span class="hljs-code" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">`views`</span> | INT | DEFAULT 0 | ចំនួនដងនៃការចូលមើល/អាន |
| <span class="hljs-code" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">`created_at`</span> | TIMESTAMP WITH TIME ZONE | DEFAULT CURRENT<span class="hljs-emphasis" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">_TIMESTAMP | កាលបរិច្ឆេទបញ្ចូលសៀវភៅ |

---

## 2. SQL DDL Scripts

```sql
-- 1. បង្កើតតារាង USERS
CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_</span>at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT<span class="hljs-emphasis" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">_TIMESTAMP
);

-- 2. បង្កើតតារាង BOOKS
CREATE TABLE IF NOT EXISTS books (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(150),
    category VARCHAR(100) NOT NULL,
    drive_</span>link TEXT NOT NULL,
<span class="hljs-code" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">    cover_image TEXT, -- រក្សាទុករូបភាពជា Base64
    views INT DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```
</span></code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h2 data-path-to-node="3" class="" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3. RESTful API Documentation</h2><h3 data-path-to-node="4" class="" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.1. Auth Endpoints (<code data-path-to-node="4" data-index-in-node="21" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">/api/auth</code>)</h3>
Method | Endpoint | Description | Request Body | Response
-- | -- | -- | -- | --
POST | /api/auth/register | ចុះឈ្មោះគណនីថ្មី | { "username": "...", "password": "..." } | 201 Created
POST | /api/auth/login | ចូលប្រើប្រាស់ប្រព័ន្ធ | { "username": "...", "password": "..." } | 200 OK (Token/Session)

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="6" class="" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.2. Books Endpoints (<code data-path-to-node="6" data-index-in-node="22" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">/api/books</code>)</h3>
Method | Endpoint | Description | Request Body / Query | Response
-- | -- | -- | -- | --
GET | /api/books | ទាញយកបញ្ជីសៀវភៅទាំងអស់ | ?category=...&search=... | 200 OK (Array of books)
GET | /api/books/:id | ទាញយកព័ត៌មានសៀវភៅតាម ID | None | 200 OK (Book object)
POST | /api/books | បញ្ចូលសៀវភៅថ្មី | { "title", "author", "category", "drive_link", "cover_image" } | 201 Created
PUT | /api/books/:id | កែប្រែព័ត៌មានសៀវភៅ | { "title", "author", ... } | 200 OK
DELETE | /api/books/:id | លុបសៀវភៅចេញពីប្រព័ន្ធ | None | 200 OK / 204 No Content
PATCH | /api/books/:id/view | បង្កើនចំនួន Views ពេលមានអ្នកអាន | None | 200 OK

</body></html><!--EndFragment-->
</body>
</html>
