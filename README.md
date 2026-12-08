# LearnForge — Full-Stack MERN Learning Management System (LMS)

A complete, production-ready Learning Management System built with **MongoDB, Express.js, React (Vite), Tailwind CSS, Socket.IO, and Node.js**.

## Key Features

### Public Website
- **Home Page**: Hero with instant search, featured categories, popular courses, platform value pillars, 4-step workflow, featured trainers, verified student testimonials, live platform statistics, interactive FAQ, and CTA.
- **Course Catalog**: Full-text search, category, difficulty, price (free/paid), minimum rating filters, sorting (popular, latest, highest rated, price), pagination, and wishlist toggles.
- **Course Details**: Expandable curriculum with free preview badges, learning objectives, prerequisites, requirements, instructor bio, verified student reviews (create/edit/delete for enrolled learners), instant free enrollment, and **Razorpay Test-Mode Checkout** with server-side HMAC-SHA256 signature verification.
- **Certificate Verification**: Public verification portal (`/verify-certificate/:certificateId`) confirming authenticity without exposing private student contact data.
- **About, Contact, Privacy Policy, Terms & 404 Pages**.

### Role-Based Dashboards & Permissions
- **Student Portal (`/student`)**:
  - Analytics overview with live enrolled/completed counts, learning hours, Recharts progress chart, upcoming assignments, recent activity, and recommended courses.
  - **Course Learning Interface (`/learn/:courseId`)**: Responsive HD video player (MP4, YouTube, Vimeo) + text/PDF lessons, collapsible curriculum sidebar, Previous/Next navigation, Mark as Completed progress syncing in MongoDB, downloadable resources, and resume from last lesson.
  - **Timed Quiz Engine**: Countdown timer, question navigator, MCQ / True-False / Multi-Select support, strict backend grading (answer keys never leaked before submission), attempt limits, and detailed result breakdown.
  - **Assignments**: Download briefs, submit text & file attachments before deadlines, view marks & trainer feedback.
  - **Certificates**: Automatic eligibility verification (100% lessons + required quizzes passed), downloadable PDF generation (`pdfkit`), and shareable public verification URLs.
- **Trainer Studio (`/trainer`)**:
  - Analytics overview, performance charts, and recent enrollments.
  - **Course Creator & Curriculum Builder**: Create/edit/delete drafts, upload thumbnails, add/edit/delete/reorder sections and video/text/PDF/resource lessons, attach downloadable files, submit for admin approval, and publish live after approval.
  - **Quiz Builder & Results Viewer**, **Assignment Creator & Submission Grader**, **Enrolled Student Progress Tracker**, **Reviews**, and **Earnings Analytics**.
- **Admin Console (`/admin`)**:
  - Platform KPIs, 6-month growth & category distribution charts, recent registrations & enrollments.
  - Full User CRUD, role management, suspend/activate accounts, and **Trainer Application Review Queue**.
  - **Course Approval Queue** (Approve & Publish, or Reject with mandatory feedback visible to the trainer).
  - **Categories CRUD**, **Enrollments**, **Payments**, **Review Moderation**, **Platform & Quiz Reports**, **Real-Time Socket.IO Broadcast Notifications**, and **Global Platform Settings**.

## Security Architecture
- Passwords hashed with `bcryptjs` (12 salt rounds) and never returned in API payloads.
- Short-lived JWT Access Tokens + HTTP-only Refresh Token Cookies with automatic Axios interceptor refresh.
- Strict Express authentication (`protect`) and Role-Based Access Control (`authorize`) + object ownership checks on every course, lesson, quiz, assignment, and certificate.
- Helmet security headers, strict CORS allowlist, Zod payload validation, MongoDB operator injection sanitization (`$` / `.` stripping), auth & API rate limiting, Multer file type/size validation, and server-side HMAC payment verification.

## Tech Stack
- **Frontend**: React 18, Vite 6, Tailwind CSS 3, React Router DOM 6, Axios, React Hook Form, Zod, Lucide React, Recharts, React Hot Toast, Socket.IO Client.
- **Backend**: Node.js, Express 4, MongoDB & Mongoose 8, JWT, bcryptjs, Multer, Cloudinary (with local disk dev fallback), Nodemailer, Razorpay SDK, PDFKit, Socket.IO.

## Local Installation & Setup

### 1. Install Dependencies
```bash
npm run install:all
```

### 2. Configure Environment Variables
Copy the example files and update credentials:
```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```
- Point `MONGODB_URI` in `server/.env` to your MongoDB Atlas cluster or local MongoDB instance (or set `USE_MEMORY_DB=true` for zero-setup offline evaluation).
- Optional integrations (`CLOUDINARY_*`, `SMTP_*`, `RAZORPAY_*`) gracefully fall back to local disk uploads, console mailer, and HMAC-verified Razorpay test sandbox when left empty in development.

### 3. Seed Sample Data (Optional — auto-seeds if database is empty)
```bash
npm run seed
```
**Demo Accounts** (Password: `Password123`):
- **Admin**: `admin@learnforge.edu`
- **Trainer**: `trainer@learnforge.edu`
- **Student**: `student@learnforge.edu`
- **Sample Verified Certificate ID**: `LF-2026-DEMO001`

### 4. Run Development Servers
In two separate terminals:
```bash
npm run dev:server   # Runs API + Socket.IO on http://localhost:5000
npm run dev:client   # Runs Vite frontend on http://localhost:5173
```

### 5. Run Automated Backend Integration Tests
```bash
npm run test:server
```

## REST API Overview
| Module | Endpoints |
| --- | --- |
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout`, `POST /api/auth/verify-email`, `POST /api/auth/forgot-password`, `POST /api/auth/reset-password`, `GET /api/auth/me`, `PUT /api/auth/profile`, `PUT /api/auth/change-password` |
| Courses | `GET /api/courses`, `GET /api/courses/:id`, `POST /api/courses`, `PUT /api/courses/:id`, `DELETE /api/courses/:id`, `POST /api/courses/:id/thumbnail`, `POST /api/courses/:id/submit-approval`, `POST /api/courses/:id/publish`, `POST /api/courses/:id/submit-review` |
| Curriculum | `GET/POST /api/sections/course/:courseId`, `PUT/DELETE /api/sections/:id`, `POST /api/lessons/section/:sectionId`, `GET/PUT/DELETE /api/lessons/:id`, `POST /api/lessons/:id/complete`, `PUT/GET /api/lessons/:id/progress` |
| Enrollments & Payments | `POST /api/enrollments/:courseId`, `GET /api/enrollments/my-courses`, `GET /api/enrollments/:courseId`, `POST /api/payments/create-order`, `POST /api/payments/verify` |
| Quizzes | `GET/POST /api/quizzes`, `GET/PUT/DELETE /api/quizzes/:id`, `POST /api/quizzes/:id/submit`, `GET /api/quizzes/:id/results` |
| Assignments | `GET/POST /api/assignments`, `PUT/DELETE /api/assignments/:id`, `POST /api/assignments/:id/submit`, `GET /api/assignments/:id/submissions`, `PUT /api/assignments/:id/evaluate` |
| Certificates | `GET /api/certificates/my`, `POST /api/certificates/course/:courseId`, `GET /api/certificates/:certificateId/download`, `GET /api/certificates/verify/:certificateId` |
| Dashboards | `GET /api/student/dashboard`, `GET /api/trainer/dashboard`, `GET /api/admin/dashboard`, `GET/POST/PUT/DELETE /api/admin/users`, `PUT /api/admin/courses/:id/approve`, `PUT /api/admin/courses/:id/reject` |

## Production Deployment
- **Frontend (Vercel / Netlify)**: Set root directory to `client`, build command `npm run build`, output directory `dist`. Configure `VITE_API_URL` and `VITE_SOCKET_URL` to point to your deployed Render backend URL. SPA rewrite configs (`vercel.json` and `netlify.toml`) are already included.
- **Backend (Render)**: Deploy directly via `render.yaml` with `MONGODB_URI` (MongoDB Atlas), `CLIENT_URL`, strong JWT secrets, Cloudinary, SMTP, and Razorpay environment variables.

