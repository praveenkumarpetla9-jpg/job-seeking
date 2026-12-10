# Find Job – AI-Powered Recruitment Platform

Stack: React+TS (Cloudflare Pages) · Express+TS API with Better Auth (Fly.io) · FastAPI AI service (Fly.io) · Supabase Postgres/pgvector · Google Analytics.

## Run locally
1. Create a Supabase project. Run `supabase/migrations/0001_init.sql` in the SQL editor.
2. `cp .env.example .env`; fill in `DATABASE_URL` (Supabase pooler/connection string), `BETTER_AUTH_SECRET` (`openssl rand -base64 32`), `AI_SERVICE_TOKEN` (any long random string, same for both services).
3. Create Better Auth tables: `cd api && npm install && npm run migrate-auth`.
4. API: `cd api && npm run dev` (http://localhost:8080). AI: `cd ai-service && pip install -r requirements.txt && uvicorn app.main:app --port 8000`.
5. Web: `cd frontend && npm install && npm run dev` (http://localhost:5173). Set `VITE_API_URL` in `frontend/.env`.
6. Make an admin: after signing up, `insert into app_users(user_id,role) values('<better-auth user id>','admin');`
7. AI tests: `cd ai-service && pytest`.

## Deploy
- API/AI: `fly launch` in each folder (api has fly.toml); set secrets with `fly secrets set KEY=value`.
- Frontend: Cloudflare Pages, build `npm run build`, output `dist`, env `VITE_API_URL`, `VITE_GA_MEASUREMENT_ID`.

## Try the UI without a backend (demo mode)
`cd frontend && npm install && npm run dev:demo` uses an in-browser mock (`src/mock.ts`) that follows the same API contract. Demo logins: candidate@demo.com / recruiter@demo.com / admin@demo.com, password `password123`. `npm run build:demo` produces one self-contained HTML file.

## Frontend screen -> backend endpoint
| Screen / component | Endpoint(s) |
|---|---|
| Sign in / Sign up | Better Auth `/api/auth/sign-in/email`, `/sign-up/email`, `/sign-out`, `/get-session`; `POST /me/role` |
| Role picker, nav tabs | `GET /me` |
| Find jobs (search, paging) | `GET /jobs?q=&page=` |
| Save / unsave (bookmark icon), Saved tab | `POST/DELETE /jobs/:id/save`, `GET /saved-jobs` |
| Apply (cover letter) | `POST /jobs/:id/apply` |
| My applications | `GET /applications/mine` |
| Candidate profile (skills, experience, education) | `GET/PUT /candidate/profile` |
| Company (recruiter) | `POST /companies`, `GET /recruiter/jobs` |
| Post a job | `POST /jobs` |
| My jobs, Close job | `GET /recruiter/jobs`, `PATCH /jobs/:id/close` |
| Applicants (AI ranked) + status buttons | `GET /jobs/:id/applications` (calls AI `/match`), `PATCH /applications/:id/status` |
| Recruiter dashboard (stat cards, trend chart) | `GET /recruiter/stats` |
| Companies page | `GET /companies` |
| Admin dashboard (stats, analytics chart, uptime) | `GET /admin/stats` |
| Admin users (suspend / activate) | `GET /admin/users`, `PATCH /admin/users/:id/status` |

## API (`/api/v1`)
GET /jobs · GET /me · GET/PUT /candidate/profile · GET /saved-jobs · POST/DELETE /jobs/:id/save · GET /recruiter/jobs · POST /me/role · PUT /candidate/profile · POST /companies · POST /jobs · PATCH /jobs/:id/close · POST /jobs/:id/apply · GET /applications/mine · GET /jobs/:id/applications (AI-ranked) · PATCH /applications/:id/status · GET /admin/stats. AI service: POST /match, POST /parse.

## Implemented
Auth (Better Auth email+password), role-based access, candidate profile/skills/experience/education, companies, jobs with full-text search, applications with duplicate prevention and status workflow + history, AI match scoring (0.40 skill/0.25 experience/0.15 education/0.20 semantic, alias normalisation, matched/missing explanations), PDF/DOCX parsing.

## Not implemented yet (honest limitations)
Resume upload to Supabase Storage and signed URLs; pgvector embeddings and hybrid search (semantic score currently uses TF-IDF, not Sentence Transformers); email verification/password reset UI; resume upload UI and the AI `/parse` route is not exposed through the API; interviews, notifications, saved jobs, recommendations, admin UI; Playwright/API integration tests; GitHub Actions; AI evaluation (P@K, NDCG). Backend modules share one database rather than one per service. Only the AI-service tests were written; nothing has been run end to end.

## Top 30 India companies
`frontend/src/companies30.ts` lists 30 companies (name, industry, city, sample role, skills). Demo mode shows them on Companies and Jobs. For a real database run `supabase/migrations/0002_seed_top30_india.sql` after 0001. The resume analysis returns the 10 best-matching of them (skill fit plus roles posted in the last 30 days).

## Application tracking and interviews
`frontend/src/Tracker.tsx` is the tracking dashboard for both roles (`GET /tracker`): status cards (new, qualified, scheduled, interviewed, joined), jobs overview or my applications, application trend, hiring funnel, recently submitted, and upcoming interviews. Recruiters schedule an interview (date, mode, link) when moving an applicant to "interview scheduled": `PATCH /applications/:id/status` with `interview: {scheduled_at, mode, location_or_link}`. After a resume upload, Jobs shows the top 10 matching jobs with one-click Apply.
