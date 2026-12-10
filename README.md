# Ceylon Tours

A web app for browsing tour packages in Sri Lanka. Visitors can look through tours by region and see the full details of each one. Staff use a separate admin panel to add, edit and publish tours.

The repo has three parts:

- **Frontend**: a React app in the root folder
- **Backend**: an Express and MongoDB API in `backend/`
- **Agent**: a Python trip planner in `agent/` (in progress, command line only)

---

## Features

### Public site

- Home page that shows up to 4 popular tours
- Tour list at `/tours` (also at `/packages`), with a filter for four regions: Cultural Triangle, Coastal & Beaches, Hill Country, and Wildlife & Nature
- Tour detail page at `/tour/:id` with a day-by-day itinerary and a date range picker
- Only tours marked **published** are shown to visitors

### Admin panel (`/admin`)

- Login with email and password (uses a JWT token)
- Dashboard with tour counts (total, published, draft, popular, per region) and the 5 most recent tours
- Packages: list, search, create, edit, preview, delete and duplicate tours
- Switch a tour between draft and published, and mark it as popular
- Image upload for tours (JPEG, PNG or WebP, up to 5 MB)
- Audit log that records who created, updated, published, deleted or duplicated what, and admin logins
- Admin management (super admins only): add, deactivate and delete admin accounts
- Profile page: change your name, email and password

There are two roles: `super_admin` and `admin`.

---

## Tech stack

| Part | Tools |
| --- | --- |
| Frontend | React 18 (Create React App), React Router 6, Material UI (incl. date pickers), Bootstrap 5, Font Awesome, Day.js |
| Backend | Node.js, Express 5, MongoDB with Mongoose, JSON Web Tokens, bcryptjs, Multer (file uploads), CORS, dotenv, nodemon |
| Agent | Python, Google Gemini (`google-genai`), `requests`, `python-dotenv` |

---

## Project structure

```
my-react-app/
├── src/              React frontend (public site + src/Admin for the admin panel)
├── public/           Static files and images for the frontend
├── package.json      Frontend scripts and dependencies
├── backend/
│   ├── server.js     Starts the server
│   ├── app.js        Sets up middleware and routes
│   ├── config/       MongoDB connection
│   ├── middleware/   Auth, super admin check, image upload
│   ├── models/       Mongoose models
│   ├── routes/       API routes (routes/admin for admin routes)
│   └── utils/        Audit log helper
└── agent/            Python trip-planning agent
```

---

## Getting started

### What you need

- Node.js and npm
- A MongoDB database (local or hosted)
- Python 3 (only if you want to run the agent)

### 1. Backend

```bash
cd backend
npm install
```

Create a file called `backend/.env`:

```env
MONGO_URI=your-mongodb-connection-string
JWT_SECRET=any-long-random-string
JWT_EXPIRES_IN=7d
PORT=4000
```

- `JWT_EXPIRES_IN` is optional. It defaults to `7d`.
- `PORT` is optional. It defaults to `4000`. Keep it at 4000, because the frontend expects the API at `http://localhost:4000`.

Create the folder for uploaded images. Git doesn't track it, and uploads fail without it:

```bash
mkdir -p public/images
```

Start the server:

```bash
npm run dev     # restarts on file changes (nodemon)
# or
npm start       # plain node
```

Open `http://localhost:4000/` to check that it's running. You should see "Ceylon Tours API is running."

**Create the first admin.** The first time only, send an empty POST request to the seed route:

```bash
curl -X POST http://localhost:4000/api/admin/auth/seed
```

This creates one super admin account. The default email and password are in `backend/routes/admin/auth.js`. Log in and change the password right away on the Profile page. The route refuses to run again once a super admin exists.

### 2. Frontend

From the root folder (`my-react-app/`):

```bash
npm install
npm start
```

- Public site: `http://localhost:3000`
- Admin panel: `http://localhost:3000/admin`

The frontend has no `.env` file. The API address (`http://localhost:4000`) is written directly in the components.

Other scripts: `npm run build` (production build) and `npm test` (test runner).

---

## API endpoints

The base URL is `http://localhost:4000`.

### Public

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/` | Health check |
| GET | `/api/tours` | Published tours, newest first. Optional `?category=` with one of `cultural-triangle`, `coast-beaches`, `hill-country`, `wildlife-nature` |
| GET | `/api/tours/popular` | Up to 4 published popular tours, sorted by rating |
| GET | `/api/tours/:id` | One tour |
| GET | `/images/:file` | Uploaded images |

### Admin

Every admin route except `login` and `seed` needs this header:
`Authorization: Bearer <token>`

**Auth: `/api/admin/auth`**

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/login` | Log in with `email` and `password`. Returns a token and admin details |
| POST | `/seed` | One-time setup: creates the first super admin |

**Packages (tours): `/api/admin/packages`**

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/` | All tours, including drafts. Optional `?category=`, `?status=`, `?search=` (by name) |
| GET | `/:id` | One tour |
| POST | `/` | Create a tour |
| PUT | `/:id` | Update a tour |
| DELETE | `/:id` | Delete a tour |
| PATCH | `/:id/status` | Set `status` to `draft` or `published` |
| PATCH | `/:id/popular` | Set `isPopular` to true or false |
| POST | `/:id/duplicate` | Copy a tour as a new draft |

**Dashboard: `/api/admin/dashboard`**

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/stats` | Tour counts: total, published, draft, popular, per category |
| GET | `/recent` | The 5 newest tours |

**Audit log: `/api/admin/audit-log`**

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/` | Recent log entries. Optional `?action=` and `?limit=` (default 100) |

**Admins: `/api/admin/admins`** (super admin only)

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/` | List all admins |
| POST | `/` | Add an admin with `name`, `email`, `password` |
| PATCH | `/:id/deactivate` | Deactivate an admin |
| DELETE | `/:id` | Delete an admin (you can't delete yourself) |

**Profile: `/api/admin/profile`**

| Method | Path | What it does |
| --- | --- | --- |
| PATCH | `/` | Update your `name` and `email` |
| PATCH | `/password` | Change password with `currentPassword` and `newPassword` (at least 8 characters) |

**Upload: `/api/admin/upload`**

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/` | Upload one image as form field `image`. Returns its URL |

---

## Trip-planning agent (in progress, command line only)

> This part is still being built. It runs only in the terminal and is not connected to the website yet.

You describe a trip in plain English (for example, "7 days in February, I like beaches and wildlife"). The agent uses Google Gemini to pick tours from the real tour data and suggests a plan.

How it works:

- It asks the backend for tours (`GET /api/tours`), so it only sees **published** tours. It can filter by month using each tour's available months.
- It must choose tours from that list. It can't make up tours.
- The code, not the model, looks up each chosen tour and adds up the nights. It then prints the plan with the trip length next to the total nights of the tours.
- It stops after 8 steps per question so it can't loop forever.
- You can ask follow-up questions, because it remembers the conversation until you quit.

### Setup

The backend must be running first (see above).

```bash
cd agent
python3 -m venv .venv
source .venv/bin/activate
pip install google-genai requests python-dotenv
```

Create a file called `agent/.env`:

```env
GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=a-gemini-model-name
TOURS_API_URL=http://localhost:4000
```

- `TOURS_API_URL` is optional. It defaults to `http://localhost:4000`.
- Not sure which model name to use? Run `python hello.py`. It checks your API key and lists the Flash models you can use. Once `GEMINI_MODEL` is set, it also sends one test question.

### Run it

```bash
python agent.py
```

Type your request at the `You:` prompt. Type `quit` or `exit` to stop.

To check the tour data the agent will see (names, durations, nights and months), run:

```bash
python check_data.py
```

---

## Not built yet

These things look like features in the code but don't work yet:

- **Bookings**: the tour page has a "Book now" form, but it doesn't send data anywhere. `backend/routes/bookings.js` is unfinished and not connected to the app.
- **Testimonials**: the home page comments are placeholder text in `src/App.js`. They don't come from the database.
- **API address**: the frontend has `http://localhost:4000` written directly in its code, so it only works locally for now.
