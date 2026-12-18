# Chronicle — Blog Management System

**A simple, secure full-stack blogging platform for writing, organizing, and managing technical articles.**

[![Node.js](https://img.shields.io/badge/Node.js-v18%2B-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18.3.1-blue.svg)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-4.21.2-lightgrey.svg)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%208.9.5-brightgreen.svg)](https://www.mongodb.com/)
[![Vite](https://img.shields.io/badge/Vite-6.0.1-purple.svg)](https://vitejs.dev/)

> **Project Context:** Built as **Task 4** for the **Cognetix Technology Full Stack Developer Internship**.

---

## Table of Contents

1. [Project Title](#1-project-title)
2. [About the Project](#2-about-the-project)
3. [Key Features](#3-key-features)
4. [Technology Stack](#4-technology-stack)
5. [System Architecture](#5-system-architecture)
6. [Project Folder Structure](#6-project-folder-structure)
7. [How the Website Works](#7-how-the-website-works)
8. [Installation and Setup](#8-installation-and-setup)
9. [Environment Variables](#9-environment-variables)
10. [Scalability](#10-scalability)
11. [Feasibility Analysis](#11-feasibility-analysis)
12. [Security](#12-security)
13. [Future Scope](#13-future-scope)
14. [Challenges and Solutions](#14-challenges-and-solutions)
15. [Screenshots](#15-screenshots)
16. [Deployment](#16-deployment)
17. [Contribution Guidelines](#17-contribution-guidelines)
18. [License](#18-license)

---

## 1. Project Title

**Chronicle — Blog Management System**

*Tagline:* Write, publish, search, and manage articles with secure user accounts and clean ownership controls.

---

## 2. About the Project

### What the Website Does
**Chronicle** is a full-stack web application where people can read published blog articles, search for topics, register an author account, and publish, edit, or delete their own articles.

### Main Purpose
The main purpose of this project is to provide a complete, working **MERN-stack** (MongoDB, Express, React, Node.js) publishing platform that demonstrates user authentication, database persistence, REST API design, and responsive web design.

### Real-World Problem It Solves
Many beginners and small developer teams struggle to share tutorials, notes, and project write-ups in one organized place without complex setup or losing control over who can edit or delete posts. Chronicle solves this by giving readers a clean, searchable feed while ensuring that only logged-in authors can publish posts and only the original author can edit or delete their own work.

### Target Users
- **Readers & Learners:** Visitors who want to browse, filter by category, and search for articles without needing to create an account.
- **Authors & Developers:** Registered users who want to write articles with a live preview, track their writing statistics, and manage their published posts.

---

## 3. Key Features

### Core Features (Implemented)
- **Public Blog Feed & Pagination:** Displays published articles in a responsive grid (9 posts per page) with author name, publish date, category badge, excerpt, and estimated reading time.
- **Keyword Search & Category Filtering:** Users can search across article titles, excerpts, and content bodies and filter by category chips (`All`, `Technology`, `Web Development`, `Artificial Intelligence`, `Software Engineering`, `Design & UI/UX`, `Career & Tips`), with state synced in the URL.
- **User Registration & Login:** New authors can register with name, email, and password (minimum 6 characters), and existing authors can sign in using JWT (JSON Web Token) authentication.
- **Create & Publish Articles:** Logged-in users can write new posts with title, excerpt, body content, preset or custom categories, character/word counters, and validation.
- **Live Article Preview:** Both the Create and Edit pages include a **Write / Live Preview** toggle so authors can check how their title, category, summary, and paragraphs look before saving.
- **Edit & Delete Own Posts:** Authors can update their existing articles or permanently delete them through a confirmation modal (`DeleteModal`), with ownership strictly checked on the backend server.
- **Author Dashboard (`My Posts`):** Protected dashboard displaying live metrics—**Published Articles**, **Total Words Written**, and **Topics Covered**—along with personal search and category filtering.

### Additional Features (Implemented)
- **Protected Routes & Redirect Memory:** Unauthenticated users visiting `/create`, `/edit/:id`, or `/my-posts` are redirected to `/login` and returned to their intended page after signing in.
- **One-Click Share Link:** Single-article pages include a Share button that copies the article URL to the user's clipboard with visual confirmation.
- **Responsive Mobile Navigation:** Includes a collapsible mobile menu drawer and glassmorphic dark UI built with custom CSS variables.
- **Database Seeding & Automated API Tests:** Includes an idempotent seed script (`server/utils/seed.js`) with 4 sample articles and a 21-test backend API test suite (`server/tests/api.test.js`).

### Planned / Upcoming Features (Not Yet Implemented)
- **Formatted Markdown & Code Highlighting:** Currently, article bodies are displayed as plain text paragraphs split by blank lines (`\n\n`). Rich Markdown rendering is planned for a future update.
- **Drafts & Scheduled Publishing:** Saving unpublished drafts before going live.
- **Comments, Likes, and Bookmarks:** Reader engagement features on articles.
- **Cover Image Uploads & Author Profiles:** Uploading article thumbnails and customizing author bios.

---

## 4. Technology Stack

| Category | Technology / Tool | Version (from `package.json`) | Why It Is Used |
| :--- | :--- | :--- | :--- |
| **Programming Languages** | JavaScript (ES Modules in client, CommonJS in server), HTML5, CSS3 | — | Single language across frontend and backend makes development simple and consistent. |
| **Frontend Library** | React | `18.3.1` | Builds interactive, reusable UI components and manages page state cleanly. |
| **Frontend Routing** | React Router DOM | `6.28.0` | Handles client-side navigation (`/`, `/posts/:id`, `/create`, `/edit/:id`, `/my-posts`, `/login`, `/register`) without full page reloads. |
| **Build Tool & Dev Server** | Vite & `@vitejs/plugin-react` | `6.0.1` / `4.3.4` | Provides fast local hot-reloading, production bundling (`dist/`), and an `/api` proxy to the backend. |
| **Icons & Typography** | Lucide React & Google Fonts (`Outfit`, `Plus Jakarta Sans`, `Fira Code`) | `0.468.0` | Clean vector icons and readable typography loaded in `client/index.html`. |
| **Styling** | Vanilla CSS3 (`client/src/index.css`) | — | Custom dark-theme design tokens, glassmorphism, and responsive grid layouts with zero extra CSS framework overhead. |
| **Backend Runtime** | Node.js | `v18+` (tested on `v22.19.0`) | Runs JavaScript on the server efficiently with non-blocking I/O. |
| **Backend Framework** | Express.js | `4.21.2` | Handles REST API routing, JSON parsing, CORS, and centralized error handling. |
| **Database** | MongoDB | Local (`8.0`) or MongoDB Atlas | Stores users and blog posts as flexible JSON-like documents. |
| **ODM (Database Driver)** | Mongoose | `8.9.5` | Defines schemas, field validations, indexes, and pre-save hooks for MongoDB. |
| **Authentication & Security** | `jsonwebtoken`, `bcryptjs`, `cors`, `dotenv` | `9.0.2`, `3.0.2`, `2.8.5`, `16.4.7` | Issues signed login tokens, hashes passwords securely, controls cross-origin requests, and loads environment settings. |
| **APIs & AI/ML Models** | Internal RESTful JSON API (`/api/auth`, `/api/posts`, `/api/health`) | — | **No AI/ML models are used** in this project. All functionality runs on deterministic REST endpoints. |
| **Deployment & Hosting** | Local Dev (`localhost:5173` & `5000`); Cloud-ready for Vercel/Netlify + Render/Railway + MongoDB Atlas | — | Currently run locally; `client/dist` production build and environment variables are ready for cloud hosting. |

---

## 5. System Architecture

Chronicle follows a **three-tier client-server architecture**:

1. **Frontend (React + Vite):** Renders pages in the browser, stores the user's JWT token in `localStorage`, and sends HTTP requests through `client/src/services/api.js`. During local development, Vite proxies all `/api/*` requests to `http://127.0.0.1:5000`.
2. **Backend (Node.js + Express):** Receives REST API requests, checks JWT tokens in the `protect` middleware (`server/middleware/auth.js`), runs business logic and ownership checks in controllers, and formats errors through `errorHandler.js`.
3. **Database (MongoDB + Mongoose):** Persists `User` and `Post` documents with schema validation, password hashing hooks, and indexes for faster lookups.

```mermaid
flowchart LR
    User["User Browser (React 18 + Vite)"] -->|"/api/* requests (JWT Bearer Header)"| Proxy["Vite Dev Proxy / Production URL"]
    Proxy -->|"HTTP / JSON"| Express["Express Server (server.js)"]
    Express -->|"Public & Auth Routes"| AuthMW["JWT Auth Middleware (protect)"]
    Express -->|"CRUD & Search Logic"| Controllers["Auth & Post Controllers"]
    AuthMW -->|"Verifies Token & Loads User"| Controllers
    Controllers -->|"Mongoose ODM Queries"| MongoDB[("MongoDB Database (users & posts)")]
    Express -->|"Errors"| ErrorHandler["Centralized Error Handler"]
    ErrorHandler -->|"Consistent JSON Response"| User
```

### Simple Data Flow
1. **Reading Posts:** Browser requests `GET /api/posts` → Express `postController.getPosts` queries MongoDB with search/category filters and pagination → MongoDB returns matching posts with author `name` and `email` → React renders `PostCard` items.
2. **Logging In / Registering:** Browser sends credentials to `POST /api/auth/login` or `POST /api/auth/register` → `User` model hashes or compares the password with `bcryptjs` → Backend signs a JWT and sends `{ token, user }` → React saves them in `AuthContext` and `localStorage`.
3. **Writing / Editing / Deleting Posts:** Browser sends the request with `Authorization: Bearer <token>` → `protect` middleware verifies the token and attaches `req.user` → For `PUT` and `DELETE`, `postController` checks `post.author.toString() === req.user._id.toString()` → MongoDB updates or deletes the document.

### REST API Endpoints Overview

| Method | Endpoint | Access | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | Returns server health status and uptime. |
| `POST` | `/api/auth/register` | Public | Creates a new user account and returns a JWT. |
| `POST` | `/api/auth/login` | Public | Verifies credentials and returns a JWT. |
| `GET` | `/api/auth/me` | Private | Returns the currently logged-in user's profile. |
| `GET` | `/api/posts` | Public | Lists posts with `?page`, `?limit`, `?category`, and `?search`. |
| `GET` | `/api/posts/categories` | Public | Returns preset + database-distinct category names. |
| `GET` | `/api/posts/mine` | Private | Returns posts authored by the logged-in user. |
| `GET` | `/api/posts/:id` | Public | Returns a single post by MongoDB ObjectId. |
| `POST` | `/api/posts` | Private | Creates a new post linked to `req.user._id`. |
| `PUT` | `/api/posts/:id` | Private (Owner) | Updates a post if owned by the requester. |
| `DELETE` | `/api/posts/:id` | Private (Owner) | Deletes a post if owned by the requester. |

---

## 6. Project Folder Structure

```text
Cognetix_BlogManagementSystem/
├── .gitignore                        # Excludes node_modules, dist, logs, and .env files from Git
├── package.json                      # Root helper scripts (install:all, server, client, seed, test:api, build:client)
├── README.md                         # Project documentation (this file)
│
├── client/                           # Frontend React + Vite application
│   ├── .env.example                  # Template for frontend environment variables (VITE_API_URL)
│   ├── index.html                    # HTML entry shell, Google Fonts, and page metadata
│   ├── package.json                  # Frontend dependencies and Vite scripts
│   ├── vite.config.js                # Vite config (port 5173 + /api proxy to 127.0.0.1:5000)
│   └── src/
│       ├── main.jsx                  # Mounts React App into #root
│       ├── App.jsx                   # Configures BrowserRouter, Layout, and public/protected routes
│       ├── index.css                 # Complete dark-theme CSS design system and responsive styles
│       ├── context/
│       │   └── AuthContext.jsx       # Manages login, register, logout, and startup token check (/auth/me)
│       ├── services/
│       │   └── api.js                # Fetch wrapper that attaches Bearer token and handles errors
│       ├── components/
│       │   ├── Alert.jsx             # Dismissible error, success, and info alert banners
│       │   ├── DeleteModal.jsx       # Accessible confirmation popup before deleting a post
│       │   ├── Footer.jsx            # Site footer with quick links and tech stack tags
│       │   ├── Navbar.jsx            # Top navigation bar and responsive mobile menu drawer
│       │   ├── PostCard.jsx          # Blog card showing category, read time, excerpt, and owner actions
│       │   └── ProtectedRoute.jsx    # Redirects unauthenticated users to /login
│       └── pages/
│           ├── Home.jsx              # Public article feed with URL-synced search, category chips, and pagination
│           ├── PostDetail.jsx        # Full article reader view with share link and owner edit/delete controls
│           ├── CreatePost.jsx        # Article creation form with Write/Live Preview tabs
│           ├── EditPost.jsx          # Article editor with ownership check and Live Preview
│           ├── MyPosts.jsx           # Author dashboard with article count, word count, and topic stats
│           ├── Login.jsx             # Sign-in form with show/hide password toggle
│           ├── Register.jsx          # Registration form with client-side validation
│           └── NotFound.jsx          # 404 fallback page for unknown URLs
│
└── server/                           # Backend Node.js + Express REST API
    ├── .env.example                  # Template for backend environment variables
    ├── package.json                  # Backend dependencies and scripts (start, dev, seed, test)
    ├── server.js                     # Express app setup, CORS, routes, 404 handler, and server startup
    ├── config/
    │   └── db.js                     # Connects Mongoose to MongoDB
    ├── models/
    │   ├── User.js                   # User schema (name, unique email, bcrypt-hashed password)
    │   └── Post.js                   # Post schema (title, excerpt, content, category, author ref, indexes)
    ├── middleware/
    │   ├── auth.js                   # JWT verification middleware (protect)
    │   └── errorHandler.js           # Maps CastError, duplicate key 11000, ValidationError, and 500s to JSON
    ├── routes/
    │   ├── authRoutes.js             # Routes for /api/auth/register, /login, /me
    │   └── postRoutes.js             # Routes for /api/posts (feed, categories, mine, CRUD by ID)
    ├── controllers/
    │   ├── authController.js         # Register, login, and getMe handlers
    │   └── postController.js         # Pagination, search/category filters, ownership checks, CRUD
    ├── utils/
    │   └── seed.js                   # Seeds demo author (author@cognetix.com) and 4 sample posts
    └── tests/
        └── api.test.js               # 21 automated end-to-end API tests using Node fetch
```

---

## 7. How the Website Works

### Step-by-Step User Journey
1. **Browse & Discover (`/`):** A visitor opens the website and sees the hero section, search bar, category chips, and up to 9 article cards per page. Typing a search term or clicking a category updates the URL query string and requests filtered posts from `GET /api/posts`.
2. **Read an Article (`/posts/:id`):** Clicking any article opens `PostDetail`, which fetches `GET /api/posts/:id`, calculates read time (~180 words per minute), and lets the user copy the article link with **Share**.
3. **Register or Log In (`/register`, `/login`):** To write articles, a user creates an account or logs in. The backend hashes new passwords with `bcryptjs` (10 salt rounds), verifies passwords during login, and returns a signed JWT valid for `7d` (default). The frontend saves the token and user info in `localStorage`.
4. **Stay Logged In:** Whenever the app reloads, `AuthContext` sends the saved token to `GET /api/auth/me`. If the token is invalid or expired, the user is cleanly logged out.
5. **Write an Article (`/create`):** Protected by `ProtectedRoute`. The author fills in Title, Category (or custom category), Excerpt, and Body, checks the **Live Preview** tab, and clicks **Publish Article**. The backend validates lengths and saves the post with `author: req.user._id`.
6. **Manage Personal Posts (`/my-posts`):** The author opens **My Posts**, which calls `GET /api/posts/mine` and displays live totals for published articles, total words written, and distinct topics covered.
7. **Edit or Delete (`/edit/:id` & `DeleteModal`):** Only the author who created a post sees the **Edit** and **Delete** buttons. Even if someone calls the API directly, the server checks `post.author.toString() === req.user._id.toString()` and returns `403 Forbidden` if they are not the owner.

### How Data Is Stored and Retrieved
- **`users` collection:** Stores `name`, `email` (lowercased and unique), `password` (bcrypt hash, hidden from normal queries with `select: false`), `createdAt`, and `updatedAt`.
- **`posts` collection:** Stores `title`, `excerpt`, `content`, `category`, `author` (MongoDB `ObjectId` referencing `User`), `createdAt`, and `updatedAt`. When posts are fetched, Mongoose `.populate('author', 'name email')` attaches the author's name and email automatically.

---

## 8. Installation and Setup

### Prerequisites & Required Software
1. **Node.js:** `v18.0.0` or higher (tested with `v22.19.0`)
2. **npm:** `v9.0.0` or higher (tested with `v10.9.3`)
3. **MongoDB:** Either a local **MongoDB Community Server** running on `127.0.0.1:27017` **or** a free cloud database on [MongoDB Atlas](https://www.mongodb.com/atlas)
4. **Git:** For cloning the repository

### Step 1: Clone the Repository
```bash
git clone https://github.com/Tejaswini-2006/Cognetix_BlogManagementSystem.git
cd Cognetix_BlogManagementSystem
```

### Step 2: Install Dependencies
Install packages for both `server/` and `client/` using the root helper script:
```bash
npm run install:all
```
*(Or manually: `npm --prefix server install && npm --prefix client install`)*

### Step 3: Configure Environment Variables
Create `.env` files from the provided `.env.example` templates.

**Windows (PowerShell):**
```powershell
Copy-Item server\.env.example server\.env
Copy-Item client\.env.example client\.env
```

**macOS / Linux:**
```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```
Open `server/.env` and update `MONGODB_URI` (if using MongoDB Atlas) and `JWT_SECRET` (use a strong random string).

### Step 4: Set Up and Seed the Database
Make sure MongoDB is running locally on port `27017` (or your Atlas URI is set in `server/.env`), then optionally populate sample data:
```bash
npm run seed
```
This creates a demo author account (only if not already present) and 4 sample posts (only if the `posts` collection is empty):
- **Demo Email:** `author@cognetix.com`
- **Demo Password:** `password123`

### Step 5: Start Backend and Frontend Locally
Open **two terminal windows** in the project root:

**Terminal 1 — Start Backend API (`http://localhost:5000`):**
```bash
npm run server
```
*(For auto-reload during development, use `npm run server:dev`)*

**Terminal 2 — Start Frontend Client (`http://localhost:5173`):**
```bash
npm run client
```

Now open **[http://localhost:5173](http://localhost:5173)** in your browser!

### Step 6: Run Tests & Production Build (Optional)
- **Run the 21-point backend API test suite** (requires MongoDB running):
  ```bash
  npm run test:api
  ```
- **Build the frontend for production** (outputs to `client/dist`):
  ```bash
  npm run build:client
  ```

---

## 9. Environment Variables

Safe templates are already provided in `server/.env.example` and `client/.env.example`. Never commit actual `.env` files or secrets to Git (they are listed in `.gitignore`).

### Backend (`server/.env`)

| Variable | Example / Default | Required | Purpose |
| :--- | :--- | :--- | :--- |
| `PORT` | `5000` | No (defaults to `5000`) | Port number on which the Express API server listens. |
| `NODE_ENV` | `development` | No | Controls logging, error stack traces, and exit behavior on DB errors (`development` or `production`). |
| `MONGODB_URI` | `mongodb://127.0.0.1:27017/cognetix_blog` | Yes | Connection string for local MongoDB or MongoDB Atlas. |
| `JWT_SECRET` | `your_jwt_secret_key_change_in_production` | Yes | Secret key used to sign and verify JWT login tokens. Always use a strong secret in production. |
| `JWT_EXPIRE` | `7d` | No (defaults to `7d`) | How long a user's login token remains valid (e.g., `7d`, `24h`). |
| `CLIENT_URL` | `http://localhost:5173` | Recommended | Allowed frontend origin for CORS requests. |

### Frontend (`client/.env`)

| Variable | Example / Default | Required | Purpose |
| :--- | :--- | :--- | :--- |
| `VITE_API_URL` | `/api` | No (defaults to `/api`) | Base URL for backend API calls. Keep `/api` locally to use the Vite proxy, or set to your deployed backend URL (e.g., `https://your-api.onrender.com/api`) in production. |

---

## 10. Scalability

### Existing Scalability Support (Built Into the Current Code)
- **Server-Side Pagination:** `GET /api/posts` returns 9 posts per page using `.skip()` and `.limit()`, so loading the home feed stays fast instead of sending all posts at once.
- **Database Indexes:** `server/models/Post.js` defines indexes on `{ category: 1, createdAt: -1 }`, `{ author: 1, createdAt: -1 }`, and a text index on `{ title: 'text', excerpt: 'text', content: 'text' }` to speed up common queries.
- **Stateless Authentication:** JWT tokens let any backend instance verify requests without sharing in-memory session stores.
- **Decoupled Frontend & Backend:** The React client builds into static files (`client/dist`) and communicates strictly over JSON REST APIs, allowing frontend and backend to scale independently.

### Future Scalability Improvements (Not Yet Implemented)
- **Switch Regex Search to MongoDB `$text` or Atlas Search:** `getPosts` currently uses `$regex` for partial keyword matching, which scans documents on large datasets. Using `$text` search or MongoDB Atlas Search will scale much better as posts grow.
- **Cursor-Based Pagination:** Replacing `.skip()` pagination with cursor (`_id` / `createdAt`) pagination prevents slowdowns on very deep pages.
- **API Caching (Redis):** Caching popular public endpoints like `GET /api/posts` and `GET /api/posts/categories` in Redis will reduce database load during traffic spikes.
- **Horizontal Scaling & Load Balancing:** Running multiple Node.js instances behind a load balancer or container orchestrator, paired with MongoDB Atlas replica sets and a CDN for frontend static assets.

---

## 11. Feasibility Analysis

- **Technical Feasibility:** High. The system uses mature, widely supported open-source technologies (React, Express, Node.js, MongoDB) with simple dependencies and clear separation between UI, routes, controllers, and database models.
- **Economic Feasibility:** Very high. All tools and frameworks are free and open-source. Local development has zero cost, and small-scale cloud hosting can start on free tiers (Vercel/Netlify for frontend, Render/Railway for backend, MongoDB Atlas M0 free cluster).
- **Operational Feasibility:** High. Readers need zero training to browse and search articles, and authors have an intuitive editor with live preview, character counters, and a confirmation dialog before deleting posts.
- **Implementation Feasibility:** Proven and complete for the current scope. Core authentication, CRUD operations, search/filtering, author dashboard, and 21 automated backend API tests are already implemented in the repository.
- **Future Development Possibilities:** Because the REST API and Mongoose schemas are modular, new features like Markdown rendering, comments, image uploads, or user roles can be added incrementally without rewriting existing pages.

---

## 12. Security

### Security Features Currently Implemented
- **Password Hashing:** `User.js` hashes passwords automatically before saving using `bcryptjs` with `10` salt rounds (`bcrypt.genSalt(10)`). Plain-text passwords are never stored.
- **Sensitive Field Exclusion:** `User.js` marks `password` with `select: false` and removes `password` and `__v` in its `toJSON` transform so password hashes are never returned in API responses.
- **JWT Authentication:** Protected endpoints verify the `Authorization: Bearer <token>` header in `server/middleware/auth.js` and return `401 Unauthorized` for missing, invalid, or expired tokens.
- **Server-Side Ownership Enforcement (BOLA/IDOR Prevention):** `updatePost` and `deletePost` in `postController.js` verify `post.author.toString() === req.user._id.toString()` on the server and return `403 Forbidden` if another user tries to modify or delete a post.
- **Input & ObjectId Validation:** Both frontend forms and backend controllers validate field lengths and formats, and `mongoose.Types.ObjectId.isValid(id)` prevents malformed ID crashes (`400 Bad Request`).
- **XSS-Safe Rendering:** React escapes text rendered inside JSX paragraphs in `PostDetail.jsx` and preview panes (no `dangerouslySetInnerHTML` is used).

### Recommended Security Improvements for Production
- **Tighten CORS Configuration:** `server/server.js` currently includes a permissive fallback (`return callback(null, true)`) for development convenience. In production, reject unlisted origins with an error.
- **Require `JWT_SECRET` Without Fallback:** Remove the hardcoded fallback `'cognetix_default_jwt_secret_key'` in `auth.js` and `authController.js` so production startup fails loudly if `JWT_SECRET` is missing.
- **Add Rate Limiting & Security Headers:** Add packages like `express-rate-limit` (especially on `/api/auth/login` and `/api/auth/register`) and `helmet`, plus a JSON payload limit (e.g., `express.json({ limit: '10kb' })`).
- **HttpOnly Cookies & HTTPS:** Move JWT storage from `localStorage` to `HttpOnly`, `Secure`, `SameSite` cookies over HTTPS to reduce exposure to XSS token theft.

---

## 13. Future Scope

Realistic enhancements that can be added next:
1. **Rich Markdown & Syntax Highlighting:** Render headings, lists, links, and code blocks cleanly using libraries like `react-markdown` with XSS sanitization (`rehype-sanitize`).
2. **Draft vs. Published Status:** Add a `status` field (`draft` / `published`) to `Post.js` so authors can save work-in-progress articles privately.
3. **Cover Images & Media Uploads:** Allow authors to attach cover images using cloud storage (e.g., Cloudinary or S3).
4. **Reader Engagement:** Add comments, likes/reactions, and bookmarks per article.
5. **User Profile & Password Reset:** Let authors update their display name, bio, or password, and add email-based password recovery.
6. **Admin / Moderation Roles:** Support `role` fields (`author`, `admin`) for content moderation if the platform opens to public registration.

---

## 14. Challenges and Solutions

These technical challenges were encountered in the codebase and handled directly:

1. **Broken Object-Level Authorization (BOLA) on Edit/Delete**
   - *Challenge:* Hiding Edit/Delete buttons in the React UI alone does not stop someone from sending `PUT` or `DELETE` requests directly to `/api/posts/:id`.
   - *Solution:* `postController.js` compares `post.author.toString()` against `req.user._id.toString()` on the server (returning `403 Forbidden` on mismatch), while `EditPost.jsx` also displays an immediate Access Denied screen in the UI.
2. **Express Dynamic Route Collision (`/api/posts/mine` vs `/api/posts/:id`)**
   - *Challenge:* In Express, if `/:id` is registered before `/mine` or `/categories`, requests to `/api/posts/mine` are mistakenly treated as a post ID and fail validation.
   - *Solution:* In `server/routes/postRoutes.js`, `/categories` and `/mine` are explicitly registered before `/:id`, and `getPostById` validates IDs with `mongoose.Types.ObjectId.isValid(id)`.
3. **Local Development CORS & Proxy Friction**
   - *Challenge:* Running Vite on `localhost:5173` and Express on `localhost:5000` causes cross-origin requests during development.
   - *Solution:* `client/vite.config.js` proxies `/api` directly to `http://127.0.0.1:5000`, and `server/server.js` configures `cors` with `CLIENT_URL` and local origins.
4. **Preserving Search, Category, and Page State**
   - *Challenge:* Storing filters only in React component state loses the user's filter selection on refresh or when navigating back from an article.
   - *Solution:* `Home.jsx` syncs `search`, `category`, and `page` with URL query parameters via `useSearchParams()`.
5. **Consistent Database Error Formatting**
   - *Challenge:* Raw Mongoose errors (`CastError`, duplicate email `11000`, `ValidationError`) expose messy server details and inconsistent status codes.
   - *Solution:* `server/middleware/errorHandler.js` intercepts these errors and converts them into clean JSON responses (`404`, `409`, `400`).

---

## 15. Screenshots

> **Status:** No screenshot image files are currently stored in this repository.

To add screenshots later, save PNG/JPG captures into a `docs/screenshots/` folder and link them below:

| View | Planned File Path | What It Shows |
| :--- | :--- | :--- |
| **Home Feed** | `docs/screenshots/home-feed.png` | Hero banner, live search bar, category chips, post cards, and pagination. |
| **Article Detail** | `docs/screenshots/post-detail.png` | Full article view, read time, Share button, and owner Edit/Delete controls. |
| **Create / Live Preview** | `docs/screenshots/create-post.png` | Article editor with Write / Live Preview tabs and character counters. |
| **My Posts Dashboard** | `docs/screenshots/my-posts.png` | Author stats cards (articles, words, topics) and personal post management grid. |
| **Delete Modal** | `docs/screenshots/delete-modal.png` | Confirmation dialog preventing accidental permanent deletion. |

---

## 16. Deployment

### Current Status
The project is **currently configured for local development** (`http://localhost:5173` and `http://localhost:5000`) and has **not yet been deployed** to a public cloud URL. The frontend builds cleanly into `client/dist` via Vite.

### How to Deploy to Production
1. **Database — MongoDB Atlas:**
   - Create a cluster on [MongoDB Atlas](https://www.mongodb.com/atlas), create a database user, allow network access from your backend host, and copy the connection string.
2. **Backend — Render / Railway / Cloud Node Host:**
   - Deploy the `server/` directory.
   - Build command: `npm install`
   - Start command: `node server.js`
   - Set environment variables: `NODE_ENV=production`, `MONGODB_URI`, a strong `JWT_SECRET`, `JWT_EXPIRE=7d`, and `CLIENT_URL` set to your deployed frontend URL.
   - Update `server/server.js` CORS handling so unauthorized origins are rejected in production.
3. **Frontend — Vercel / Netlify:**
   - Deploy the `client/` directory with build command `npm run build` and output directory `dist`.
   - Set `VITE_API_URL` to your deployed backend API URL (for example, `https://your-api.onrender.com/api`).
   - Add an SPA fallback rewrite rule (`/*` → `/index.html`) so direct visits to routes like `/posts/:id` or `/my-posts` work properly.

---

## 17. Contribution Guidelines

Contributions are welcome! To contribute to this project:

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally and create a new feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Install dependencies** (`npm run install:all`) and configure your local `.env` files.
4. **Make your changes** cleanly and keep code formatting consistent.
5. **Verify your changes:**
   - Run backend API tests: `npm run test:api` (with MongoDB running)
   - Build the frontend: `npm run build:client`
6. **Commit** with a clear message (e.g., `feat: add markdown preview support`) and **push** to your fork.
7. Open a **Pull Request** describing what you changed and why.

---

## 18. License

The root `package.json` and `server/package.json` declare the **ISC** license (`"license": "ISC"`). However, there is currently **no standalone `LICENSE` file** in the repository.
