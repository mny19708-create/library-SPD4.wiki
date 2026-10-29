🏗 Architecture & Tech StackThis page defines the system architecture and technology stack used for developing the library and online PDF reading system.1. Technology StackOur system is divided into the following core components:Frontend:Framework: Vue.js (Vue 3 / Composition API)Styling: Tailwind CSS / Custom CSSState Management: PiniaBackend:Runtime / Framework: Node.js (Express.js)Database & Storage:Database: PostgreSQL (Hosted on Supabase) / MongoDBFile Storage (PDF Assets): Google Drive (Cloud Asset Hosting via Shared Link Conversion)[cite: 1, 2]DevOps & Tools:Version Control: Git & GitHub (Branching Strategy & Pull Requests)   Hosting / Deployment: Netlify (Frontend) / Render (Backend)   Containerization: Docker & Docker Compose (for Local Environment)2. System Architecture DiagramThe system architecture follows a Client-Server pattern integrated with various cloud services:Plaintext+-------------------------------------------------------+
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
|   & System Records)   |     |    (Embed & Download)   |
+-----------------------+     +-------------------------+
3. Architectural PrinciplesDecoupled Storage: Large PDF files are stored on Google Drive rather than directly on the server to save server storage space and bandwidth resources[cite: 1, 2].RESTful API Standard: Communication between the frontend and backend is handled via standard JSON RESTful API endpoints.Responsive & Modular UI: The frontend is structured into reusable, independent components (such as the PDF Viewer Component) for easier maintenance and scalability[cite: 1, 2].