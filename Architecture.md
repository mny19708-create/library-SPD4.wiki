<html>
<body>
<!--StartFragment--><p dir="ltr">Ebook Learning Platform lets users browse ebooks by category, read them online, save favorites, and <strong>earn a certificate after reading a book for the required time</strong>.</p>

<blockquote dir="ltr">
<p dir="ltr">Items marked <strong>(to confirm)</strong> are inferred and should be checked against the code. Items marked <strong>(proposed)</strong> are not built yet. See also: Database and Certificates.</p>

</blockquote>

<hr>
<h2 dir="ltr">1. System overview</h2>

<div role="group" aria-label="Code" tabindex="0" dir="ltr" bis_skin_checked="1"><div bis_skin_checked="1"><div bis_skin_checked="1"></div></div><div bis_skin_checked="1"><pre style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;">+-------------------------------------------------------+
|                      Client                           |
|       (Vue.js Frontend / Browser / Mobile App)        |
+-------------------------------------------------------+
                           |
            (HTTP / RESTful API Requests)
                           v
+-------------------------------------------------------+
|                    Backend Server                     |
|                   (Node.js / Express)                 |
+-------------------------------------------------------+
             /                         \
            /                           \
           v                             v
+-----------------------+     +-------------------------+
|   Database (Supabase) |     |  External Cloud Storage |
|  (Book Metadata, Users|     |    (Google Drive PDF)   |
|   &amp; System Records)   |     |    (Embed &amp; Download)   |
+-----------------------+     +-------------------------+</code></pre></div></div>

<ul dir="ltr" style="">
<li><strong>Client:</strong> Vue 3 single-page app (browser). Talks to the backend with <code dir="ltr">axios</code>. A mobile app could use the same API later.</li>
<li><strong>Backend:</strong> Node.js + Express REST API under <code dir="ltr">/api</code>. Responses use <code dir="ltr">{ success, data }</code>.</li>
<li><strong>Database:</strong> Supabase (hosted PostgreSQL). Stores book metadata, users and system records (progress, favorites, certificates). Primary keys are UUIDs (<code dir="ltr">gen_random_uuid()</code>).</li>
<li><strong>File storage:</strong> ebook PDFs live on Google Drive, referenced by link in <code dir="ltr">ebooks.pdf_url</code>. The frontend embeds the PDF for reading and offers a download link. Covers use <code dir="ltr">image_url</code>.</li>
<li><strong>Request path:</strong> the client never talks to Supabase or Drive's API for private data. Data requests go through the Express backend. Only the PDF embed loads from Drive directly.</li>
</ul>

<h3 dir="ltr" style="">Supabase notes</h3>

<ul dir="ltr" style="">
<li>Connect from Express with the Postgres connection string (<code dir="ltr">pg</code>) or <code dir="ltr">@supabase/supabase-js</code>.</li>
<li>The <strong>service role key</strong> and the database password belong only in the backend <code dir="ltr">.env</code>. Never put them in the Vue app.</li>
<li>If the Vue app never calls Supabase directly, keep Row Level Security enabled on all tables with no public policies, so the tables cannot be read through Supabase's public API.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">2. Tech stack</h2>

<div dir="ltr" bis_skin_checked="1" style="">
Layer | Technology
-- | --
UI framework | Vue 3 (<script setup>, Composition API)
Routing | vue-router
HTTP client | axios
Styling | Scoped CSS, no UI library
Backend | Node.js + Express REST API
Database | Supabase (PostgreSQL), accessed from Node with pg or @supabase/supabase-js
File storage | Google Drive (PDF embed and download)
Auth state | localStorage key user

</div>

<p dir="ltr" style=""><strong>Recommendation:</strong> start with option A. Certificates depend on <strong>reading time</strong>, not pages, so not knowing the page is acceptable. Use option B later if you need <code dir="ltr">current_page</code> or want to hide the download button. Convert a normal share link to the <code dir="ltr">/preview</code> form when saving the book or in the reader.</p>

<p dir="ltr" style="">Reader page behavior:</p>

<ul dir="ltr" style="">
<li>Count seconds only while the tab is visible (<code dir="ltr">document.visibilityState === 'visible'</code>).</li>
<li>Send a heartbeat every 30 seconds, and once on <code dir="ltr">beforeunload</code> with <code dir="ltr">navigator.sendBeacon</code>.</li>
<li>Show a progress bar: <code dir="ltr">reading_seconds / (estimated_reading_time × 60)</code>.</li>
<li>When the heartbeat response says the certificate was earned, show a "Certificate unlocked" dialog with a download button.</li>
</ul>

<h3 dir="ltr" style="">Certificate PDF (proposed)</h3>

<ul dir="ltr" style="">
<li>Generated on the backend (for example with <code dir="ltr">pdfkit</code>) from the user's <code dir="ltr">username</code>, the ebook <code dir="ltr">title</code>, <code dir="ltr">certificate_issued_at</code> and a certificate id.</li>
<li>Certificate id: the <code dir="ltr">user_reading_progress.id</code> (UUID), so it can be verified later.</li>
<li>Optional: a public page <code dir="ltr">/verify/:certificateId</code> that confirms a certificate is real.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">7. Authentication</h2>

<ul dir="ltr" style="">
<li>After login, the user object is stored in <code dir="ltr">localStorage</code> under <code dir="ltr">user</code>.</li>
<li>Pages read <code dir="ltr">user.id || user.user_id</code> (a UUID) and send it in API calls.</li>
<li>The frontend currently trusts the stored ID. The backend should verify the user itself with a token or session <strong>(to confirm)</strong>, otherwise anyone can request another user's favorites or progress.</li>
<li>Passwords must be stored as hashes.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">8. Design system</h2>

<ul dir="ltr" style="">
<li><strong>Hero:</strong> gradient <code dir="ltr">#312e81 → #3730a3 → #1d4ed8 → #0e90c9</code>, subtle grid overlay, blurred blobs</li>
<li><strong>Accent gradient:</strong> indigo <code dir="ltr"><span style="background-color: rgb(99, 102, 241);"></span>#6366f1</code> → cyan <code dir="ltr"><span style="background-color: rgb(6, 182, 212);"></span>#06b6d4</code></li>
<li><strong>Panels and cards:</strong> white, large radius (20 to 28px), soft shadow, lift on hover</li>
<li><strong>Search bar:</strong> white pill with an icon</li>
<li><strong>Loading:</strong> shimmer skeletons. <strong>Empty state:</strong> icon plus short message</li>
<li><strong>Favorites page:</strong> dark glass variant (dark background, translucent cards)</li>
<li><strong>Responsive:</strong> single-column grid under 640px</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">9. Scaling notes</h2>

<ul dir="ltr" style="">
<li>Categories keep growing, so the catalog paginates client-side (8 per page). If the list reaches hundreds, move to server-side pagination (<code dir="ltr">?page=&amp;limit=</code>).</li>
<li>Card colors cycle through a fixed palette, so new categories need no extra styling.</li>
<li>Reading heartbeats add write load. Update one progress row per user per book (the unique constraint guarantees this) and keep the heartbeat interval at 30 seconds or more.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">10. Known issues</h2>

<ul dir="ltr" style="">
<li>Favorites page: the <strong>Read</strong> button uses <code dir="ltr">book.id</code>. If the API returns the favorite row's id there, it opens the wrong book. It should use <code dir="ltr">book.book_id</code>.</li>
<li>Favorites page reads <code dir="ltr">book.cover_image</code>, but the column is <code dir="ltr">ebooks.image_url</code>.</li>
<li><code dir="ltr">user_reading_progress</code> SQL was created twice and <code dir="ltr">certificate_issued_at</code> defaults to now. See the fixes in Database and Certificates.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">11. Open items</h2>

<ul dir="ltr" style="">
<li><input disabled="" type="checkbox"> Document the existing Express routes</li>
<li><input disabled="" type="checkbox"> Confirm Row Level Security is enabled on all Supabase tables</li>
<li><input disabled="" type="checkbox"> Add a route map from <code dir="ltr">router/index.js</code></li>
<li><input disabled="" type="checkbox"> Implement heartbeat and certificate endpoints</li>
<li><input disabled="" type="checkbox"> Certificate page with PDF download</li>
<li><input disabled="" type="checkbox"> Add authentication (token or session) on the API</li>
<li><input disabled="" type="checkbox"> Add a deployment section (hosting, environment variables)</li></ul><!--EndFragment-->
</body>
</html>