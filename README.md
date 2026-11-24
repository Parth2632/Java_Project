# MathVerse

Maths practice as superhero boss battles, with questions that adapt to how well
a student knows each topic and progress reports for parents and teachers.

Built for UCS503P Software Engineering (2026-27 ODD), Thapar Institute of
Engineering and Technology, Patiala.

This is the **Java version** of MathVerse. The backend is Java (Spring Boot).
The React frontend is unchanged from the original project, whose backend was
Python (FastAPI). The Java backend was ported to give the same API, so the
frontend cannot tell the two apart. How it was ported is in
[docs/JAVA_BACKEND.md](docs/JAVA_BACKEND.md); the Python code remains in the
git history.

## What it does

- **Students** fight six bosses, one per maths topic: linear equations, area and
  perimeter, sequences, percentages, exponents and roots, and ratios. Each boss
  is beaten with seven correct answers.
- **Questions adapt.** Each topic has easy, medium and hard questions. The next
  question's level depends on the student's mastery of that topic.
- **Hints on request.** Every question has a hint. If an AI key is configured,
  the hint is reworded in character; otherwise the built-in hint is shown.
- **Parents and teachers** link to a student with a code the student shares, and
  see accuracy, practice over time, mastery per topic, and earned badges. A
  parent can link several children; a teacher can link a class.
- **Optional attention estimate.** A student may switch on their webcam. The
  browser then estimates how often they were facing the screen. It is separate
  from everything academic and the game is identical without it.

## What the "AI" parts really are

| Part | What it is | What it is not |
|---|---|---|
| Mastery | Bayesian Knowledge Tracing: one probability per student per topic, updated from right and wrong answers only | Not a neural network; parameters are standard defaults, not fitted to data |
| Questions | Generated from random numbers with computed answers, checked by tests | Not written by a language model |
| Hints | A verified built-in hint, optionally reworded by a language model (Groq) | The model does not write the maths and the game does not depend on it |
| Attention estimate | MediaPipe face landmarks running in the browser: face present, head facing the screen, blink rate | Not eye tracking, not a medical or ADHD assessment, and never used for scoring |

More detail, including the mastery formulas and a worked example, is in
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). How data and the camera are handled
is in [docs/PRIVACY.md](docs/PRIVACY.md).

## Tech stack

| Area | Tools |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, MediaPipe Tasks Vision |
| Backend | Java 21, Spring Boot 4 (Spring MVC), Spring Data JPA (Hibernate), SQLite, bcrypt, JWT (jjwt); built with Maven |
| Tests | JUnit 5 and MockMvc (backend), Vitest and React Testing Library (frontend) |
| CI | GitHub Actions: backend tests and frontend checks on every push |

## How the backend is organised

A request passes through three layers, each in its own package under
`backend/src/main/java/com/mathverse/`:

1. **`security/`** — `AuthInterceptor` reads the bearer token before any
   controller runs. A method marked `@SignedIn(roles = ...)` is refused with 401
   or 403 unless the caller is signed in with an allowed role; the caller is
   then handed to the method as a `@CurrentUser` parameter. The full Spring
   Security filter chain is deliberately not used; only its bcrypt class is.
2. **`controller/`** — thin classes that map each URL to one service call.
3. **`service/`** — all the logic: question generation, mastery (BKT), scoring,
   hints, reports. The services read and write the database through the
   repositories in `model/`.

`config/ErrorHandler` turns every error into the body the frontend expects:
`{"detail": "message"}`, or for invalid input (422) a list of
`{type, loc, msg}`.

### API

| Method and path | Who may call it | What it does |
|---|---|---|
| `GET /health` | anyone | Server status and whether demo mode is on |
| `POST /auth/register` | anyone | Create an account (student, parent or teacher) |
| `POST /auth/login` | anyone | Sign in; returns a login token |
| `GET /auth/me` | signed in | The signed-in user |
| `POST /auth/demo/{role}` | anyone, only when `DEMO_MODE=true` | Sign in as a seeded demo account |
| `GET /students/me/progress` | student | Points, level, unlocked bosses, link code |
| `POST /sessions` | student | Start a mission; returns the first question |
| `GET /attempts/{id}/hint` | student | The hint for one of the student's own questions |
| `POST /attempts/{id}/answer` | student | Answer a question; the server judges it and awards points |
| `POST /guardians/links` | parent, teacher | Link to a student with their link code |
| `GET /guardians/students` | parent, teacher | The linked students |
| `GET /students/{id}/report` | the student, or a linked parent or teacher | The progress report |

## Run it locally

You need Java 21 or newer and Node.js 18 or newer. Maven is not needed: the
backend comes with the Maven wrapper (`mvnw`), which downloads it on first use.

### 1. Backend

Create `backend/.env` by copying `backend/.env.example`, and set
`JWT_SECRET_KEY` to a random string of at least 32 characters. In PowerShell
this prints one:

```powershell
$b = New-Object byte[] 48; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
```

Start the server (on macOS and Linux, use `./mvnw` instead of `mvnw`):

```bash
cd backend
mvnw spring-boot:run
```

The API is at `http://localhost:8001`. The database file
`backend/mathverse.db` is created on first start. The first run downloads
Maven and the libraries, so it takes a few minutes.

### 2. Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

### 3. Optional settings (`backend/.env`)

| Setting | Effect |
|---|---|
| `DEMO_MODE=true` | Shows one-click demo buttons on the sign-in dialog. Create the three demo accounts with sample data first (see below). Off by default. |
| `GROQ_API_KEY=...` | Lets a language model reword hints in character. Without it the built-in hints are used. |
| `CORS_ORIGINS=...` | Comma-separated frontend addresses allowed to call the API. |

### 4. Other backend commands

Run from `backend/`. Each one runs, prints its result and exits; none starts
the server.

| Command | What it does |
|---|---|
| `mvnw spring-boot:run -Dspring-boot.run.arguments=--demo` | Creates the three demo accounts (student, parent, teacher) with sample history |
| `mvnw spring-boot:run -Dspring-boot.run.arguments=--reset` | **Deletes all data** and recreates empty tables |
| `mvnw package` | Builds `target/mathverse-backend-1.0.0.jar` (needed by `npm run check:camera`). On Windows, stop a running server first: it keeps the jar open |
| `java -jar target/mathverse-backend-1.0.0.jar --verify-attempts "[...]"` | Checks stored answer rows: attention filled only where it was measured, NULL otherwise |

## Try it

1. Sign up as a student and start the first mission. Choose whether to use the
   camera; either choice gives the same game.
2. Answer a few questions. The level (easy, medium, hard) follows your answers.
3. Open your dashboard and copy your link code.
4. In another browser profile, sign up as a parent and enter that code to see
   the report.

## Tests

```bash
cd backend
mvnw test
```

```bash
cd frontend
npm run test
npm run typecheck
npm run lint
npm run build
```

The backend has 503 tests. Every one of the original project's 443 Python
tests has a Java counterpart; the rest are Java-only checks. They cover
sign-in and access control, the demo-login restrictions, the game rules, the
mastery model, the correctness of every question type at every level, hints,
reports checked against hand-computed values, and that every endpoint's JSON
and error bodies have the exact shape the frontend expects (`ContractTest`,
`ApiShapeTest`). The tests use an in-memory database and their own secret, so
they need no `.env`.

The frontend has 225 tests, covering the camera consent flow (declining,
denial, switching off mid-mission, and that no image is ever uploaded) and the
dashboards.

`npm run check:camera` (in `frontend/`, with both servers running and the
backend built with `mvnw package`) runs the real app in headless Chrome with a
pretend webcam and checks the stored rows afterwards. It passes 32 of 32
checks against the Java backend.

GitHub Actions (`.github/workflows/ci.yml`) runs the backend tests and the
frontend's test, typecheck, lint and build on every push and pull request.
`check:camera` is not part of it, because it needs both servers and a browser.

The table linking the project's required test cases (T1–T12) to the test
classes is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Project layout

```
backend/                         Java (Spring Boot), built with Maven: pom.xml, mvnw
  src/main/java/com/mathverse/
    MathVerseApplication.java    starts the server, or runs --demo / --reset / --verify-attempts
    config/          settings from environment / .env, JSON rules, CORS, error bodies
    model/           database tables and their queries
    dto/             request and response shapes
    security/        password hashing, login tokens, who is calling and what they may see
    controller/      auth, sessions (gameplay), guardians, reports, health
    service/         questions, mastery, hints, attention, game rules, report builder, demo data
  src/test/java/com/mathverse/   tests
frontend/src/
  lib/api.ts         the one client for the backend
  lib/attention/     in-browser camera tracking and its summary
  context/           sign-in state and game progress
  components/        screens; dashboard/ holds the report and charts
docs/
  ARCHITECTURE.md    how it works and how to explain it
  PRIVACY.md         what is collected and what is not
  JAVA_BACKEND.md    how the Java backend was ported, phase by phase
  WEBCAM_TEST_PLAN.md  the real-webcam checklist and its results
  AUDIT_AND_PLAN.md  the audit the original version was built from
.github/workflows/ci.yml         automatic tests on GitHub
journals/, project-proposal/, project-report-prototype-stage/, srs/   coursework
```

## Differences from the Python version

The Java backend gives the same answers to the same requests: the same 81
requests sent to both backends returned the same status codes. The remaining
differences are small and deliberate, and none is visible in the app:

- Validation errors (422) list `type`, `loc` and `msg` for each problem but
  not Python's extra `input` and `ctx` fields. The frontend reads only `loc`
  and `msg`.
- The wording of the message for an invalid email address differs.
- The list of headers allowed in the browser's CORS pre-check differs.
- The demo accounts replay the same answers as before, so counts, wins and
  level match, but their random questions and camera numbers differ.

Details are in [docs/JAVA_BACKEND.md](docs/JAVA_BACKEND.md).

## Known limits

- The attention estimate has been checked on one real device only (one
  laptop webcam, Chrome, one person) and in a real browser with a pretend
  webcam (`npm run check:camera`). The measured run (2026-11-16) used the
  original Python backend; the camera code is the same frontend code, so its
  results stand for this version. Its "facing the screen" figures were taken
  with the old head-turn limit of 25 degrees; the limit is now 30. The camera
  was rechecked with the Java backend on 2026-11-18, without new
  measurements. Other cameras, browsers, lighting and devices are untested.
  Results and what is left are in `docs/WEBCAM_TEST_PLAN.md`.
- The "on screen" figure reflects head direction, not eye gaze. On the tested
  laptop it caught turning away and leaving, but not looking down at the
  keyboard or lap. Its thresholds have not been tuned.
- Mastery parameters are textbook defaults; with them, mastery moves quickly.
- Hints reworded by Groq have not been tried with the Java backend, only the
  built-in hints it falls back to.
- The camera choice is made by whoever is using the device. This is suitable
  for a course demo; see "Before real deployment" in
  [docs/PRIVACY.md](docs/PRIVACY.md).
- Fonts are loaded from Google Fonts.
- Spider-Man and related characters belong to Marvel. They are used here in a
  non-commercial course project; the project is not affiliated with or endorsed
  by Marvel and should not be deployed publicly as it stands.

## License

MIT; see [LICENSE](LICENSE).
