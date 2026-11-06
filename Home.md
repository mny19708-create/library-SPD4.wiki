Welcome to the GitHub Wiki of the Ebook Learning Platform (SPD4) project! This page provides general information, the project structure, and the core objectives of the system.

📌 1. Project Overview

The Ebook Learning Platform is a digital library web app that allows students to browse ebooks by category, search for books, and read books online in PDF format. Additionally, the system features a Certificate function: users who read a book for the required number of minutes earn a certificate they can download.

🎯 2. Core Features & Goals
📚 PDF E-Book Library: Provides an online PDF reading experience directly via embedded cloud storage links from Google Drive.
🗂️ Categories & Search: Browse ebooks by category and search by title, with a growing list of categories.
❤️ Favorites: Save books you like and remove them later.
📊 Progress Tracking: Track the time each user spends reading each book.
🎓 Certificates: Earn a certificate when the reading time reaches the book's required minutes, and download it as a PDF.
🧰 3. Tech Stack
Frontend: Vue 3, vue-router, axios
Backend: Node.js + Express REST API (/api)
Database: Supabase (PostgreSQL)
Book files: Google Drive (embed and download)
Browse categories → Open a book → Read the PDF (time is tracked)
      → Required minutes reached → Certificate unlocked → Download
👥 4. Team Members & Roles
Many Va (Project Manager): project management, Git/Wiki workflow, architecture, and frontend deployment
Pov Rotha (Developer / Team Member): system feature development and database integration
Sot Mouchheng (Developer / Team Member): UI/UX component development and frontend logic
ស្រីលាក់ (Srey Leak) (Developer / Quality Assurance): testing, QA, and system documentation
Soy Long (Developer / Team Member): backend API development
📖 5. Wiki Pages
Overview: what the project is, features, getting started
Architecture: system diagram, frontend pages, API, certificate flow, security
Database and Certificates: tables, the certificate rule, SQL fixes
🚦 6. Current Status

Built

Ebook catalog with category search, icons and "Show more"
Home page with search by ebook title
Favorites page (view and remove)

Planned

Reader page with PDF embed, timer and progress bar
Reading progress and certificate endpoints
Certificates page with PDF download
JWT authentication
Row Level Security on all Supabase tables