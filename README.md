# InterviewAI

> AI-powered interview preparation. Upload your resume, paste a job description, and get a personalised interview plan in seconds.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-2.5_Flash-4285F4?logo=google&logoColor=white)

<!-- Add after deployment (only if the link works):
**Live demo:** https://YOUR-FRONTEND.vercel.app
-->

## What it does

1. You upload a **PDF resume**, write a short **self-description**, and paste the **job description**.
2. The backend extracts the resume text and sends everything to **Gemini 2.5 Flash**.
3. Gemini returns a structured report, which is saved to MongoDB and shown in the app:
   - **Match score** (0-100) for the role
   - **Technical questions** with the interviewer's intention and a model answer
   - **Behavioral questions** with the same breakdown
   - **Skill gaps** rated low / medium / high
   - **Day-wise preparation roadmap**
4. From any report you can **download a resume PDF tailored to that job description**.

<!-- Add screenshots to docs/screenshots/ and uncomment:
## Screenshots
| Create plan | Interview report |
| --- | --- |
| ![Home](docs/screenshots/home.png) | ![Report](docs/screenshots/report.png) |
-->

## Features

- Register, login, logout and protected routes
- Cookie-based JWT authentication with a token blacklist on logout
- PDF upload (Multer, 3 MB limit) and text extraction (pdf-parse)
- Structured JSON output from Gemini, with retry when the model returns a 503
- Saved reports per user, reopened from "My Recent Interview Plans"
- Tailored resume PDF generated from HTML with Puppeteer

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, React Router 7, Axios, SCSS, React Hot Toast |
| Backend | Node.js, Express 5, Mongoose, JWT, bcryptjs, cookie-parser, CORS |
| AI and files | Google GenAI SDK (`gemini-2.5-flash`), Multer, pdf-parse, Puppeteer, Zod |
| Database | MongoDB (Atlas) |
| Deployment | Vercel (frontend), Render (backend) |

## Architecture

```mermaid
flowchart LR
  U[User] --> FE[React + Vite]
  FE -- "Axios + HTTP-only cookie" --> API[Express API]
  API --> DB[(MongoDB)]
  API -- "extract text" --> PP[pdf-parse]
  API -- "prompt + JSON output" --> G[Gemini 2.5 Flash]
  API -- "HTML to PDF" --> PU[Puppeteer]
```

### Design decisions

- **Cookie auth instead of localStorage.** The JWT lives in an `httpOnly` cookie (`secure`, `sameSite: None` for the Vercel and Render split), so frontend JavaScript cannot read it.
- **Token blacklist.** Logout stores the token in MongoDB and the auth middleware rejects it afterwards, so a stolen token stops working after logout.
- **Structured AI output.** The prompt fixes the JSON shape and the request uses `responseMimeType: "application/json"`, so the response can be saved straight into the Mongoose schema.
- **Retry on 503.** Gemini sometimes returns "model busy". The service retries up to 3 times with increasing delay before failing.

## API

### Auth

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Create an account and set the auth cookie |
| `POST` | `/api/auth/login` | Log in and set the auth cookie |
| `GET` | `/api/auth/logout` | Blacklist the token and clear the cookie |
| `GET` | `/api/auth/get-me` | Return the logged-in user (protected) |

### Interview (all protected)

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/interview` | Upload resume (multipart) + job description, generate a report |
| `GET` | `/api/interview` | List the user's reports |
| `GET` | `/api/interview/report/:interviewId` | Get one report |
| `POST` | `/api/interview/resume/pdf/:interviewReportId` | Generate and download a tailored resume PDF |

## Project structure

```text
InterviewAI/
├── Backend/
│   ├── server.js
│   └── src/
│       ├── app.js
│       ├── config/          # MongoDB connection
│       ├── controllers/     # auth + interview logic
│       ├── middlewares/     # JWT auth, file upload
│       ├── models/          # user, interviewReport, blacklist
│       ├── routes/
│       └── services/        # Gemini + Puppeteer
└── Frontend/
    └── src/
        ├── app.route.jsx
        ├── components/
        └── features/
            ├── auth/        # pages, context, hooks, API
            └── interview/   # pages, context, hooks, API
```

## Run locally

**Requirements:** Node.js 18+, a MongoDB connection string, and a [Google AI Studio](https://aistudio.google.com/) API key.

```bash
git clone https://github.com/Pulkit7668/InterviewAI.git
cd InterviewAI
```

**Backend**

```bash
cd Backend
npm install
```

Create `Backend/.env`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_string
GOOGLE_GENAI_API_KEY=your_google_genai_api_key
FRONTEND_URL=http://localhost:5173
# PORT=3000   (optional, defaults to 3000)
```

```bash
npm run dev
```

**Frontend** (new terminal)

```bash
cd Frontend
npm install
```

Create `Frontend/.env`:

```env
VITE_API_URL=http://localhost:3000
```

```bash
npm run dev
```

Open http://localhost:5173.

## Deployment

- **Backend on Render:** set `MONGO_URI`, `JWT_SECRET`, `GOOGLE_GENAI_API_KEY` and `FRONTEND_URL` (your Vercel URL).
- **Frontend on Vercel:** set `VITE_API_URL` to the Render URL. `vercel.json` rewrites all routes to `index.html` for React Router.
- Cookies are `secure`, so both sites must use HTTPS. See `DEPLOYMENT_CHECKLIST.md` for the cross-domain cookie and CORS checks.

## Known limitations

- Backend tests are not written yet (the `test` script is a placeholder).
- Only PDF resumes up to 3 MB are supported.
- The Gemini response is parsed as JSON without schema validation, so a malformed response returns an error.

## Roadmap

- [ ] Unit and integration tests for the auth and interview routes
- [ ] Validate the Gemini response with Zod before saving
- [ ] Rate limiting on the report-generation route
- [ ] DOCX resume support

## Author

**Pulkit Gautam** · [GitHub](https://github.com/Pulkit7668) · [LinkedIn](https://www.linkedin.com/in/pulkit-gautam-ab81a8267/) · pulkitpandit12345@gmail.com
