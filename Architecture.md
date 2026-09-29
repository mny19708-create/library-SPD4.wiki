🏗 System Architecture & Database Schema Specification
Project: Library Room Booker & Learning Rewards System

Prepared by: Va Many (Project Manager)

1. System Architecture Diagram
ប្រព័ន្ធត្រូវទាក់ទងគ្នាជា ៤ ផ្នែកចម្បង៖
+-------------------------------------------------------------------+
|                     Client Layer (Frontend)                       |
|   - Mobile/Web Application (React / React Native)                 |
|   - Interactive Floor Plan UI & Dynamic QR Code Scanner           |
+-------------------------------------------------------------------+
                                │
                                │ REST API / HTTPS
                                ▼
+-------------------------------------------------------------------+
|                    Application Layer (Backend)                    |
|   - Node.js / Express API Gateway                                 |
|   - JWT Authentication & Authorization Middleware                 |
|   - Dynamic QR Verification Service                               |
|   - Gamification & Point Allocation Logic Engine                  |
+-------------------------------------------------------------------+
                │                                   │
                ▼                                   ▼
+-------------------------------+   +-------------------------------+
|         Data Layer            |   |    Background Automation      |
|  - Relational DB (PostgreSQL) |   |  - Cron Job Worker Engine     |
|  - Persistent Storage for     |   |  - Auto-Cancel 15m Unchecked  |
|    Users, Books, Bookings     |   |  - Expire 24h Book Holds      |
+-------------------------------+   +-------------------------------+
2. Entity-Relationship Breakdown (Core Entities)
១. Users: ផ្ទុកព័ត៌មានគណនីនិស្សិត បុគ្គលិក និង Admin

២. Rooms: ផ្ទុកព័ត៌មានបន្ទប់សិក្សា ទីតាំង និងស្ថានភាពបន្ទប់

៣. Bookings: ផ្ទុកទិន្នន័យការកក់បន្ទប់ កូដ QR Dynamic និងស្ថានភាព Check-in

៤. Books: ផ្ទុកបញ្ជីសៀវភៅ លេខ ISBN និងចំនួនស្តុក

៥. BookReservations: ផ្ទុកការ Hold សៀវភៅទុក ២៤ ម៉ោង

៦. BorrowLogs: ផ្ទុកប្រវត្តិខ្ចី-សងសៀវភៅ និងកាលបរិច្ឆេទ Due Date

៧. PointTransactions: ផ្ទុកប្រវត្តិការបូក/ដកពិន្ទុរបស់អ្នកប្រើប្រាស់

៨. Certificates: ផ្ទុកទិន្នន័យ e-Certificate ដែលនិស្សិតដោះដូរបាន

3. Detailed Database Schema Definition
3.1 Table: users
<html>
<body>
<!--StartFragment--><html><head></head><body>
Field Name | Data Type | Constraints | Description
-- | -- | -- | --
id | UUID | PRIMARY KEY, Default: gen_random_uuid() | អត្តសញ្ញាណអ្នកប្រើប្រាស់
full_name | VARCHAR(100) | NOT NULL | ឈ្មោះពេញ
email | VARCHAR(150) | UNIQUE, NOT NULL | អ៊ីមែលផ្លូវការ
password_hash | VARCHAR(255) | NOT NULL | លេខកូដសម្ងាត់ដែល Hash រួច
role | ENUM | NOT NULL ('STUDENT', 'LIBRARIAN', 'ADMIN') | តួនាទីក្នុងប្រព័ន្ធ
total_points | INTEGER | DEFAULT 0 | ពិន្ទុសរុបបច្ចុប្បន្ន
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | កាលបរិច្ឆេទបង្កើត

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="23" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.2 Table: <code data-path-to-node="23" data-index-in-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">rooms</code></h3>
Field Name | Data Type | Constraints | Description
-- | -- | -- | --
id | UUID | PRIMARY KEY | អត្តសញ្ញាណបន្ទប់
room_name | VARCHAR(50) | UNIQUE, NOT NULL | ឈ្មោះបន្ទប់
capacity | INTEGER | NOT NULL | ចំនួនមនុស្សអាចចុះ
status | ENUM | DEFAULT 'AVAILABLE' ('AVAILABLE', 'MAINTENANCE') | ស្ថានភាពបន្ទប់
coordinates | JSONB | NULLABLE | កូអរដោនេលើ Interactive Map

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="25" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.3 Table: <code data-path-to-node="25" data-index-in-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">bookings</code></h3>
Field Name | Data Type | Constraints | Description
-- | -- | -- | --
id | UUID | PRIMARY KEY | អត្តសញ្ញាណការកក់
user_id | UUID | FOREIGN KEY (users.id) | និស្សិតដែលកក់
room_id | UUID | FOREIGN KEY (rooms.id) | បន្ទប់ដែលត្រូវកក់
start_time | TIMESTAMP | NOT NULL | ម៉ោងចាប់ផ្តើម
end_time | TIMESTAMP | NOT NULL | ម៉ោងបញ្ចប់
qr_code_hash | VARCHAR(255) | NOT NULL | កូដ Dynamic QR សម្រាប់ Check-in
status | ENUM | DEFAULT 'PENDING' ('PENDING', 'CHECKED_IN', 'CANCELLED', 'EXPIRED')

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="27" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.4 Table: <code data-path-to-node="27" data-index-in-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">books</code></h3>
Field Name | Data Type | Constraints | Description
-- | -- | -- | --
id | UUID | PRIMARY KEY | អត្តសញ្ញាណសៀវភៅ
title | VARCHAR(255) | NOT NULL | ចំណងជើងសៀវភៅ
author | VARCHAR(150) | NOT NULL | ឈ្មោះអ្នកនិពន្ធ
isbn | VARCHAR(20) | UNIQUE, NOT NULL | លេខសម្គាល់ ISBN
total_copies | INTEGER | NOT NULL, DEFAULT 1 | ចំនួនស្តុកសរុប
available_copies | INTEGER | NOT NULL | ចំនួនស្តុកទំនេរ

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="29" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.5 Table: <code data-path-to-node="29" data-index-in-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">book_reservations</code></h3>
Field Name | Data Type | Constraints | Description
-- | -- | -- | --
id | UUID | PRIMARY KEY | អត្តសញ្ញាណការ Hold
user_id | UUID | FOREIGN KEY (users.id) | និស្សិតដែល Hold
book_id | UUID | FOREIGN KEY (books.id) | សៀវភៅដែលត្រូវ Hold
hold_until | TIMESTAMP | NOT NULL | ផុតកំណត់ ២៤ ម៉ោង
status | ENUM | DEFAULT 'HOLDING' ('HOLDING', 'FULFILLED', 'EXPIRED') | ស្ថានភាព Hold

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="31" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.6 Table: <code data-path-to-node="31" data-index-in-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">borrow_logs</code></h3>
Field Name | Data Type | Constraints | Description
-- | -- | -- | --
id | UUID | PRIMARY KEY | អត្តសញ្ញាណប្រវត្តិខ្ចី
user_id | UUID | FOREIGN KEY (users.id) | និស្សិតខ្ចី
book_id | UUID | FOREIGN KEY (books.id) | សៀវភៅដែលខ្ចី
borrowed_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | កាលបរិច្ឆេទខ្ចី
due_date | TIMESTAMP | NOT NULL | កាលបរិច្ឆេទត្រូវសង
returned_at | TIMESTAMP | NULLABLE | កាលបរិច្ឆេទសងជាក់ស្តែង

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="33" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.7 Table: <code data-path-to-node="33" data-index-in-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">point_transactions</code></h3>
Field Name | Data Type | Constraints | Description
-- | -- | -- | --
id | UUID | PRIMARY KEY | អត្តសញ្ញាណប្រតិបត្តិការពិន្ទុ
user_id | UUID | FOREIGN KEY (users.id) | និស្សិតទទួលបាន/បាត់បង់ពិន្ទុ
points | INTEGER | NOT NULL | ចំនួនពិន្ទុ (+10, -15, ...)
reason | VARCHAR(255) | NOT NULL | មូលហេតុ (ឧ. "Room Check-in", "Ghost Booking")
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | ម៉ោងប្រតិបត្តិការ

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="35" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.8 Table: <code data-path-to-node="35" data-index-in-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">certificates</code></h3>
Field Name | Data Type | Constraints | Description
-- | -- | -- | --
id | UUID | PRIMARY KEY | អត្តសញ្ញាណវិញ្ញាបនបត្រ
user_id | UUID | FOREIGN KEY (users.id) | និស្សិតដែលទទួលបាន
cert_type | VARCHAR(100) | NOT NULL | ប្រភេទ (ឧ. "Top Reader")
issued_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | កាលបរិច្ឆេទចេញ
cert_url | VARCHAR(255) | NOT NULL | Link ទាញយក PDF/Image

</body></html><!--EndFragment-->
</body>
</html>
4. System Data Flow & Integration Pipelines
4.1 Room Check-in & Auto-Cancellation Pipeline
Booking Trigger: និស្សិតកក់បន្ទប់ ➔ ប្រព័ន្ធបង្កើត Booking (status: PENDING) និងបង្កើត qr_code_hash។

Check-in Window: និស្សិតទៅដល់បន្ទប់ក្នុងរយ:ពេល ១៥ នាទី ➔ Scan QR Code ➔ API ផ្ទៀងផ្ទាត់កូដ ➔ ប្តូរ Status ទៅ CHECKED_IN ➔ Trigger បន្ថែម +10 Points ក្នុង point_transactions & users។

Cron Job Cancel Trigger: Cron Job ដើររៀងរាល់ ១ នាទី ➔ ស្វែងរក Booking ណាដែលហួស ១៥ នាទីហើយនៅតែ PENDING ➔ ប្តូរ Status ទៅ EXPIRED ➔ Release បន្ទប់ ➔ Trigger ដក -15 Points (Ghost Booking Penalty)។

4.2 24-Hour Book Hold Pipeline
Hold Trigger: និស្សិតចុច Reserve សៀវភៅ ➔ កាត់ស្តុក available_copies = available_copies - 1 ➔ បង្កើត book_reservations (status: HOLDING, hold_until = 24 ម៉ោងបន្ទាប់)។

Fulfillment: និស្សិតទៅយកសៀវភៅនៅបណ្ណាល័យ ➔ បណ្ណារក្ស Confirm ➔ ប្តូរ status ទៅ FULFILLED ➔ បង្កើតកំណត់ត្រាក្នុង borrow_logs។

Cron Job Expire Trigger: Cron Job ដើររៀងរាល់ ១ ម៉ោង ➔ បើហួស ២៤ ម៉ោង ហើយ status នៅតែ HOLDING ➔ ប្តូរទៅ EXPIRED ➔ បង្វិលស្តុក available_copies = available_copies + 1។