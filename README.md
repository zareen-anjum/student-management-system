# Student Management System (MERN Stack)

A complete, production-ready Student Management System built with MongoDB, Express.js, React.js, and Node.js (MERN). Includes secure JWT authentication, a live dashboard, and full CRUD for student records.

## ⚡ Quick Start (Easy Setup)

### Prerequisites
- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **MongoDB** - Choose ONE option:
  - **Local MongoDB** - [Install](https://www.mongodb.com/docs/manual/installation/) and run locally
  - **MongoDB Atlas** (Cloud) - Free tier [here](https://www.mongodb.com/cloud/atlas) (Recommended - no installation needed)

### 🚀 Run Everything in 3 Steps

```bash
# 1️⃣ Install all dependencies (run once)
npm run install-all

# 2️⃣ Setup environment files
# Copy the example files and update with your MongoDB connection
cp server/.env.example server/.env
cp client/.env.example client/.env

# 3️⃣ Start the entire app (Frontend + Backend together)
npm run dev
```

That's it! The app will automatically start:
- **Frontend**: http://localhost:3000 (React App)
- **Backend**: http://localhost:5000 (API Server)

---

## Features

- **Authentication**: Register, login, logout, JWT-based sessions, bcrypt password hashing, protected routes (client & server).
- **Dashboard**: Total students, total departments, recently added students, department breakdown, quick actions.
- **Student CRUD**: Add, view, edit, update, delete students, with a confirmation dialog before deletion.
- **Search & Filter**: Search by name, student ID, department, or email; filter by department; paginated results.
- **Modern UI**: Responsive Bootstrap 5 interface, loading spinners, toast notifications, client-side form validation.

## Tech Stack

| Layer          | Technology                                   |
|----------------|-----------------------------------------------|
| Frontend       | React.js, React Router DOM, Axios, Bootstrap 5 |
| Backend        | Node.js, Express.js                            |
| Database       | MongoDB + Mongoose                             |
| Authentication | JWT + bcrypt.js                                |

## Project Structure

```
student-management-system/
│
├── client/                     # React frontend
│   ├── public/
│   │   ├── index.html
│   │   └── manifest.json
│   └── src/
│       ├── components/         # Reusable UI components
│       ├── pages/               # Route-level pages
│       ├── context/             # AuthContext (global auth state)
│       ├── services/            # Axios API service modules
│       ├── hooks/                # Custom hooks (useAuth)
│       ├── App.js               # Route definitions
│       ├── index.js             # React entry point
│       └── index.css            # Global styles
│
├── server/                     # Express backend
│   ├── config/db.js             # MongoDB connection
│   ├── controllers/             # Route handler logic
│   ├── middleware/              # Auth, error, validation middleware
│   ├── models/                  # Mongoose schemas (User, Student)
│   ├── routes/                  # Express routers
│   ├── utils/                    # Helpers (JWT generator, ApiError)
│   └── server.js                 # App entry point
│
├── .env.example                 # Reference of both env files
└── README.md
```

## Prerequisites

- **Node.js** v18 or higher
- **npm** v9 or higher
- **MongoDB** — either a free [MongoDB Atlas](https://mongodb.com/cloud/atlas) cloud cluster (recommended, no install needed) or a local MongoDB instance

## Setup Instructions

### 1. Clone / Extract the project

```bash
cd student-management-system
```

### 2. Set up MongoDB Atlas (cloud database)

1. Sign up / log in at [mongodb.com/cloud/atlas](https://mongodb.com/cloud/atlas).
2. Click **Build a Database** → choose the **Free (M0)** tier → pick a region → **Create**.
3. Under **Database Access**, create a database user with a username and password (save the password — avoid `@ / : #` characters, or URL-encode them later).
4. Under **Network Access**, click **Add IP Address** → choose **Allow Access from Anywhere** (`0.0.0.0/0`) for development.
5. Go to **Database** → **Connect** → **Drivers** → Node.js, and copy the connection string. It looks like:
   ```
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

*(Prefer a local database instead? Install MongoDB Community Server and use `mongodb://127.0.0.1:27017/student_management_system` — the `.env.example` file has this option commented out.)*

### 3. Backend Setup

```bash
cd server
npm install
cp .env.example .env
```

Edit `server/.env` and paste in your Atlas connection string, adding your database name before the `?`:

```
MONGO_URI=mongodb+srv://myuser:mypassword@cluster0.xxxxx.mongodb.net/student_management_system?retryWrites=true&w=majority
PORT=5000
JWT_SECRET=your_long_random_secret_key
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:3000
```

Tip: generate a strong `JWT_SECRET` with:
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

Start the backend:

```bash
npm run dev     # with nodemon (auto-restart on changes)
# or
npm start       # plain node
```

The API will run at `http://localhost:5000/api`. Verify it's running by visiting `http://localhost:5000/api/health`.

### 4. Frontend Setup

Open a new terminal:

```bash
cd client
npm install
cp .env.example .env
```

Edit `client/.env` if your backend runs on a different URL:

```
REACT_APP_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm start
```

The app will open at `http://localhost:3000`.

### 5. Using the App

1. Go to `http://localhost:3000` and click **Register** to create an account.
2. After registering, you're automatically logged in and redirected to the **Dashboard**.
3. Use **Add Student** to create student records, **Students** to view/search/edit/delete them.
4. Visit **My Profile** to update your name or change your password.

## API Overview

| Method | Endpoint                       | Description                    | Auth |
|--------|---------------------------------|---------------------------------|------|
| POST   | /api/auth/register              | Register a new user             | No   |
| POST   | /api/auth/login                 | Login and receive a JWT         | No   |
| POST   | /api/auth/logout                | Logout                          | Yes  |
| GET    | /api/auth/me                    | Get current user profile        | Yes  |
| PUT    | /api/auth/me                    | Update profile                  | Yes  |
| PUT    | /api/auth/change-password       | Change password                 | Yes  |
| GET    | /api/dashboard/stats             | Dashboard statistics            | Yes  |
| GET    | /api/students                    | List/search/filter students     | Yes  |
| POST   | /api/students                    | Create a student                | Yes  |
| GET    | /api/students/:id                | Get a single student             | Yes  |
| PUT    | /api/students/:id                | Update a student                 | Yes  |
| DELETE | /api/students/:id                | Delete a student                 | Yes  |

All protected routes require an `Authorization: Bearer <token>` header, which the frontend attaches automatically via an Axios interceptor once you're logged in.

## Notes

- Profile photos are stored as base64 data URLs directly on the student document for simplicity (no external file storage needed). For production use with larger images, consider integrating a cloud storage service (e.g. AWS S3, Cloudinary) instead.
- Passwords are hashed with bcrypt before being saved and are never returned by the API.
- The global Express error handler normalizes Mongoose validation errors, duplicate key errors, and invalid ObjectId errors into consistent JSON responses.

## Pushing to Git / GitHub

This project already includes a root `.gitignore` that excludes `node_modules/`, `.env` files, and build output, so it's safe to push as-is — your secrets won't be committed.

```bash
cd student-management-system
git init
git add .
git commit -m "Initial commit: MERN Student Management System"

# Create an empty repo on GitHub first, then:
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

Remember: `.env` files are gitignored on purpose. Anyone cloning the repo needs to run `cp .env.example .env` in both `client/` and `server/` and fill in their own MongoDB Atlas credentials and JWT secret.

## Troubleshooting

- **"MongoDB Connection Error"**: Make sure MongoDB is running locally, or that your `MONGO_URI` Atlas string is correct and your IP is whitelisted.
- **CORS errors in the browser**: Confirm `CLIENT_URL` in `server/.env` matches the URL your React app runs on.
- **401 Unauthorized after login**: Check that `JWT_SECRET` is set in `server/.env` and that the client's `REACT_APP_API_URL` points to the correct backend URL.
#   s t u d e n t - m a n a g e m e n t - s y s t e m  
 