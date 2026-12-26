# Academy

Learning management system built with Laravel 13. Students browse courses, watch session
content and track progress; administrators manage courses, sessions, users, settings and
licenses for the bundled Maxtree Tool desktop plugin.

## Architecture

<p align="center"><img src="docs/diagrams/academy_architecture.png" alt="Academy architecture" width="832"></p>

## Data model

<p align="center"><img src="docs/diagrams/academy_data_model.png" alt="Academy data model" width="795"></p>

## Features

- Authentication: register, login, logout and Google OAuth (Laravel Socialite), rate limited.
- Course management: create, edit and delete courses and their sessions; reorder sessions.
- Student area: dashboard with progress percentage, active courses, session completion tracking.
- User management: enable or disable users, assign courses, adjust Maxtree licenses.
- Project showcase: landing page projects with images; customizable settings and links.
- Maxtree Tool: public installer download route plus license and auth API for the desktop plugin.
- Security: CSP and security headers middleware, admin route guard, request throttling.

## Stack

- PHP `^8.3`, Laravel `^13.8`, Laravel Sanctum, Laravel Socialite, L5-Swagger
- Vite 8, Tailwind CSS 4, Alpine.js
- MySQL (see `.env.example`), Docker Compose for local development
- PHPUnit 12, Larastan, Pint

## Project structure

```
app/
  Http/Controllers/
    Admin/           Admin dashboard, courses, sessions, users
    Authentication/  Register, login, Google OAuth
    Users/           Student dashboard and course views
  Http/Middleware/   AdminMiddleware, SecurityHeadersMiddleware
  Models/            User, Course, Session, Project, Setting
  Services/          UserLifeCycleService, UserService, ProjectService, SettingService
database/migrations/ Schema for users, courses, sessions, pivots, projects, settings
resources/views/     Landing, admin and student pages
routes/web.php       Public, admin and student routes
Maxtree_Tool/        Desktop plugin sources and packaging assets
docker/              Docker configuration files
```

## Routes overview

| Area | Routes |
|---|---|
| Public | `GET /`, `/login`, `/register`, `POST /logout`, `GET /maxtree/download` |
| Student | `/user/*` dashboard, courses and session progress (authenticated) |
| Admin | `/admin/*` dashboard, settings, projects, courses, sessions, users, Maxtree licenses |

## Data model summary

- `users` with role and status fields
- `courses` with sessions in `course_sessions`
- `course_user` enrollment pivot with status
- `session_user` progress pivot with completion flag
- `projects` and `settings` for site content

## Local setup

```bash
cp .env.example .env
composer install
npm install
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

Docker configuration is provided in `docker/` and `docker-compose.yml`.

## Security notes

- Never commit `.env`, credentials or generated keys.
- Admin routes require authentication plus `AdminMiddleware`.
- Authentication endpoints are rate limited (`throttle:auth`).
