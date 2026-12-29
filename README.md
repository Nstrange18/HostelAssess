# HostelAssess — student feedback and hostel management

A full-stack application by Allen Nwuba for collecting student hostel assessments, handling complaints and supporting institutional follow-up.

[Explore the public demo](https://hostel-assess.vercel.app/) · [Developer portfolio](https://strange-codes.pages.dev/)

[![HostelAssess student feedback interface](https://strange-codes.pages.dev/optimized/hostelassess-preview-1349.webp)](https://hostel-assess.vercel.app/)

## Product overview

| User | Workflow |
| --- | --- |
| Student | Submit a hostel assessment, lodge complaints and review submission history. |
| Administrator | Review institution-wide feedback, manage complaint status and oversee hostel and student records within authorized access. |

## Technical architecture

HTML, CSS and JavaScript frontend; Node.js, Express 5 and MongoDB/Mongoose backend, with JWT authentication, Zod, Helmet and rate limiting.

```mermaid
flowchart LR
  A[Student or administrator] --> B[Web interface]
  B --> C[Express API]
  C --> D[Authentication and authorization]
  D --> E[(MongoDB)]
```

### Engineering decisions

- The server determines the authenticated student, assigned hostel and current academic session.
- A compound unique database index enforces one assessment per student, hostel and academic session.
- Administrative workflows require protected access; the first administrator is provisioned with a controlled seed command.
- The backend provides structured errors and regression tests for business rules.

These design choices support consistent submissions and clear access boundaries. No claims about institutional adoption or production security certification are made.

## Developer documentation

## Requirements (Must Have)

- Node.js 20 or newer
- MongoDB locally or a MongoDB Atlas connection

## Local setup

1. Run `npm install`.
2. Copy `.env.example` to `.env` and replace the sample secrets.
3. Start MongoDB or set `MONGO_URI` to MongoDB Atlas.
4. Run `npm run seed:hostels`.
5. Set the four `ADMIN_*` variables and run `npm run seed:admin` to create the first institution administrator.
6. Run `npm run dev` for the API.
7. Serve `1-frontend` from a local static server on the origin specified by `CLIENT_URL`.

The frontend API URL is centralized in `1-frontend/assets/js/config.js`. Local development uses `http://localhost:5000/api`; deployed pages use `https://hostelassess.onrender.com/api`. A deployment can still define `window.HOSTEL_ASSESS_API_URL` before that file loads to override either value.

## Environment variables

- `PORT`: Express port.
- `MONGO_URI`: MongoDB connection string.
- `JWT_SECRET`: long random signing secret, at least 24 characters.
- `JWT_EXPIRES_IN`: JWT lifetime, such as `8h`.
- `CLIENT_URL`: comma-separated allowed frontend origins.
- `CURRENT_ACADEMIC_SESSION`: server-owned session in `YYYY/YYYY` format. The years must be consecutive.
- `NODE_ENV`: `development`, `test`, or `production`.

`ADMIN_FIRST_NAME`, `ADMIN_SURNAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` are read only by the administrator seed command. The command creates or promotes the matching email to the first institution administrator, so it can be rerun safely without creating a duplicate. There is no public administrator registration endpoint.

## Assessment frequency rule

The API assigns the authenticated student, their stored hostel, and `CURRENT_ACADEMIC_SESSION`. The request validator rejects those fields from browsers. MongoDB enforces a unique `{ student, hostel, academicSession }` index, and duplicate submissions return HTTP 409 with code `ASSESSMENT_ALREADY_SUBMITTED`.

## API overview

- `/api/auth`: registration, login, current account
- `/api/hostels`: active hostel list and protected admin management
- `/api/assessments`: student submission/history and protected admin history
- `/api/complaints`: student complaint flow and protected admin status management
- `/api/dashboard`: student and administrator dashboard summaries
- `/api/students`: protected administrator student listing and hostel assignment
- `/api/admins`: institution-admin invitations, hostel reassignment, access revocation, and restoration
- `/api/health`: deployment health check

Responses use `{ success, message, data }`; errors also include a stable `code`.

## Commands

- `npm start`: production API server
- `npm run dev`: API with automatic restart
- `npm run seed:hostels`: idempotently create the initial hostel records
- `npm run seed:admin`: securely create or update the initial administrator
- `npm test`: run backend rule and validation tests

## Deployment

Deploy the repository to Vercel using `vercel.json`, and deploy the same repository to Render with build command `npm install` and start command `npm start`. Configure all backend environment variables in Render and set `CLIENT_URL` to the exact Vercel origin. The static frontend requires no Vercel environment variables. Store `MONGO_URI` and `JWT_SECRET` only in Render environment settings.
