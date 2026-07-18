# InterviewAI

InterviewAI is a full-stack interview preparation app that helps a candidate prepare for a specific role. A user uploads a PDF resume, adds a short self-description, pastes a job description, and the app uses Gemini to generate a personalized interview report.

The generated report includes a role match score, technical questions, behavioral questions, skill gaps, and a day-by-day preparation roadmap. From the report page, the user can also generate and download a tailored resume PDF.

## Features

- User registration, login, logout, and protected routes
- Cookie-based JWT authentication with token blacklist support
- PDF resume upload and parsing
- AI-generated interview report using `gemini-2.5-flash`
- Technical and behavioral interview questions with answer guidance
- Match score and skill gap analysis
- Preparation roadmap for the target job
- Saved interview reports per user
- AI-generated tailored resume PDF download
- React frontend with Vite, SCSS, React Router, and Axios

## Project Structure

```text
interview_ai/
+-- Backend/
|   +-- server.js
|   +-- package.json
|   +-- src/
|       +-- app.js
|       +-- config/
|       +-- controllers/
|       +-- middlewares/
|       +-- models/
|       +-- routes/
|       +-- services/
+-- Frontend/
|   +-- package.json
|   +-- vite.config.js
|   +-- src/
|       +-- app.route.jsx
|       +-- features/
|       +-- components/
+-- DEPLOYMENT_CHECKLIST.md
+-- README.md
```

## Tech Stack

### Backend

- Node.js
- Express 5
- MongoDB with Mongoose
- JWT and bcryptjs
- Cookie parser and CORS
- Multer for resume uploads
- pdf-parse for PDF text extraction
- Google GenAI SDK
- Puppeteer for PDF generation

### Frontend

- React 19
- Vite
- React Router
- Axios
- SCSS
- React Hot Toast

## How It Works

1. The user registers or logs in.
2. The frontend stores authentication through an HTTP-only cookie set by the backend.
3. The user submits a job description, self-description, and PDF resume.
4. The backend extracts text from the PDF resume.
5. Gemini generates a structured interview report.
6. The report is saved in MongoDB and displayed in the app.
7. The user can reopen previous reports or download a tailored resume PDF.

## API Routes

### Auth

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/login` | Log in an existing user |
| `GET` | `/api/auth/logout` | Log out and blacklist the current token |
| `GET` | `/api/auth/get-me` | Get the currently authenticated user |

### Interview

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/interview` | Generate a new interview report |
| `GET` | `/api/interview` | Get all reports for the logged-in user |
| `GET` | `/api/interview/report/:interviewId` | Get one report by ID |
| `POST` | `/api/interview/resume/pdf/:interviewReportId` | Generate and download a tailored resume PDF |

## Environment Variables

### Backend

Create `Backend/.env`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_GENAI_API_KEY=your_google_genai_api_key
```

The backend currently runs on port `3000`.

### Frontend

Create `Frontend/.env`:

```env
VITE_API_URL=http://localhost:3000
```

For production, set this to your deployed backend URL.

## Local Development

### 1. Install Backend Dependencies

```bash
cd Backend
npm install
```

### 2. Start Backend

```bash
npm run dev
```

The backend starts at:

```text
http://localhost:3000
```

### 3. Install Frontend Dependencies

Open a second terminal:

```bash
cd Frontend
npm install
```

### 4. Start Frontend

```bash
npm run dev
```

The frontend starts at:

```text
http://localhost:5173
```

## Deployment

The project is set up for a common split deployment:

- Backend on Render
- Frontend on Vercel
- MongoDB on MongoDB Atlas

Use `DEPLOYMENT_CHECKLIST.md` for deployment-specific cookie, CORS, and environment variable checks.

Important production notes:

- `VITE_API_URL` must point to the deployed backend.
- The backend CORS origin must allow the deployed frontend URL.
- Cookies require HTTPS in production when using `secure: true`.
- The frontend and backend must both use credentials for cookie auth.

## Scripts

### Backend

```bash
npm run dev
npm start
```

### Frontend

```bash
npm run dev
npm run build
npm run lint
npm run preview
```

## Current Limitations

- The backend test script is still a placeholder.
- Resume uploads are limited to `3MB`.
- Uploaded resumes must be PDF files from the frontend.
- The backend port is hardcoded to `3000` in `Backend/server.js`.

## License

ISC
