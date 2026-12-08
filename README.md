# JobFinder

A job portal built with the MERN stack (MongoDB, Express.js, React, Node.js).
Job seekers can browse open jobs and apply with a cover letter and resume;
employers can post jobs and review the applications submitted to their listings.
Authentication is role-based: every account registers as either a **Job Seeker**
or an **Employer**, and each role only sees the actions meant for it.

## Features

- **Role-based auth** — Register, log in, and log out as a Job Seeker or an
  Employer. Passwords are hashed with bcrypt and sessions use a JWT stored in
  an httpOnly cookie.
- **Browse jobs** — View all open (non-expired) job listings with title,
  category, country, city, location, and salary (fixed or range), plus a
  detail page for each job.
- **Post and manage jobs (Employers)** — Post a job, view your own postings,
  update them, or delete them. Expired jobs are hidden from the public
  listings.
- **Apply for jobs (Job Seekers)** — Submit an application with your name,
  email, phone, address, cover letter, and a resume file (PNG, JPEG, or
  WebP), which is uploaded to Cloudinary.
- **Application management** — Job seekers can view and delete their own
  applications; employers can view all applications submitted to their jobs.
- **Route protection** — Protected pages redirect unauthenticated visitors,
  and the API enforces the same role checks server-side.

## Tech Stack

- **Frontend:** React 18, Vite 5, React Router 6, Axios, react-hot-toast,
  react-icons, custom CSS (`App.css`)
- **Backend:** Node.js, Express 4, Mongoose 8 (MongoDB), JSON Web Tokens,
  bcrypt, cookie-parser, cors, express-fileupload, dotenv
- **File uploads:** Cloudinary (resume uploads)
- **Database:** MongoDB — database name `Job_Portal`

## Project Structure

```text
JobFinder/
├── backend/                  # Express API (ES modules)
│   ├── app.js                # Express app: CORS, cookies, file upload, routers
│   ├── server.js             # Entry point; listens on process.env.PORT
│   ├── config/
│   │   └── config.env.example  # Template for config.env (copy it; see below)
│   ├── controllers/          # userController, jobController, applicationsController
│   ├── database/
│   │   └── dbConnection.js   # Mongoose connection (DB_URL, dbName "Job_Portal")
│   ├── middlewares/          # JWT auth guard, async-error wrapper, error handler
│   ├── models/               # User, Job, Application schemas
│   ├── routes/               # userRoutes, jobRoutes, applicationRoutes
│   └── utils/
│       └── jwtToken.js       # Issues the JWT and sets the auth cookie
└── frontend/                 # React + Vite app
    ├── index.html
    ├── vite.config.js
    └── src/
        ├── main.jsx          # React root + auth Context provider
        ├── App.jsx           # Routes; restores the session on load
        ├── App.css           # All styling
        └── components/
            ├── Auth/         # Login, Register
            ├── Home/         # Home page
            ├── Job/          # Jobs list, JobDetails, PostJob, MyJobs
            ├── Application/  # Application form, MyApplications
            ├── Layout/       # Navbar, Footer
            └── NotFound/     # 404 page
```

## API Endpoints

Base path: `/api/v1` (all routes except job listings require authentication).

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| POST | `/user/register` | Register as a Job Seeker or Employer |
| POST | `/user/login` | Log in (email, password, role) |
| GET | `/user/logout` | Log out (clears the auth cookie) |
| GET | `/user/getuser` | Get the logged-in user's profile |
| GET | `/job/getall` | List all non-expired jobs |
| GET | `/job/:id` | Get a single job |
| POST | `/job/post` | Post a job (Employer only) |
| GET | `/job/getmyjobs` | List jobs posted by the logged-in employer |
| PUT | `/job/update/:id` | Update a job (Employer only) |
| DELETE | `/job/delete/:id` | Delete a job (Employer only) |
| POST | `/application/post` | Apply to a job, with resume upload (Job Seeker only) |
| GET | `/application/employer/getall` | Applications to the employer's jobs |
| GET | `/application/jobseeker/getall` | Applications submitted by the job seeker |
| DELETE | `/application/delete/:id` | Delete an application (Job Seeker only) |

## Getting Started

### Prerequisites

- Node.js
- MongoDB — a local server or a MongoDB Atlas cluster
- A Cloudinary account (for resume uploads)

### 1. Clone the repository

```bash
git clone https://github.com/VidithAgarwal/JobFinder.git
cd JobFinder
```

### 2. Install dependencies

```bash
cd backend
npm install
cd ../frontend
npm install
```

### 3. Configure the backend

Copy the example file and fill in your own values:

```bash
cp backend/config/config.env.example backend/config/config.env
```

`config.env` is git-ignored, so your credentials never get committed. You need:

```env
PORT=4000
DB_URL=<your MongoDB connection string>
FRONTEND_URL=http://localhost:5173
JWT_SECRET_KEY=<a long random string, e.g. from: openssl rand -hex 32>
JWT_EXPIRE=<e.g. 7d>
COOKIE_EXPIRE=<days, e.g. 7>
```

Set `PORT=4000`: the frontend calls the API at `http://localhost:4000`
(hardcoded in the frontend), so the backend must listen on that port.

Resume uploads go to Cloudinary (see `backend/controllers/applicationsController.js`).
The Cloudinary setup in `backend/server.js` is currently commented out —
uncomment and fill it in with your Cloudinary credentials before applying
with a resume, or uploads will fail.

### 4. Run the app

In one terminal, start the backend:

```bash
cd backend
npm run dev
```

In another terminal, start the frontend:

```bash
cd frontend
npm run dev
```

Open `http://localhost:5173` in your browser. (The backend `dev` script runs
plain `node server.js`, so restart it manually after backend changes.)

## Contributing

Contributions are welcome — open an issue or a pull request.
