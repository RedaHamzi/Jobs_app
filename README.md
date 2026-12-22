# Jobs App

A job-board single-page application built with Vue 3 and Vite, with full add, view, edit, and delete flows backed by a local `json-server` API.

## Overview

Jobs App is a front-end CRUD project: a Vue Router interface for browsing job listings and managing them through forms. Requests go through Vite's `/api` proxy to a `json-server` instance that watches `src/jobs.json`, so changes made in the UI are written back to that local JSON file.

## Features

- **Home page:** hero section, call-to-action cards, and a preview of the first three jobs from the API.
- **Jobs listing:** fetches all jobs from `/api/jobs`, shows a loading spinner while waiting, and renders each job card.
- **Job details:** detail page for a single listing with company information, salary, location, and description.
- **Add a job:** form with required title, type, description, location, salary, company details, contact email, and phone; posts to the API and redirects to the new job.
- **Edit a job:** loads the existing record, submits changes with `PUT`, and returns to the listing.
- **Delete a job:** removes a listing through the API and returns to the jobs page.
- **Feedback and fallbacks:** toast notifications for success and error states plus a catch-all not-found route.
- **Responsive styling:** custom CSS, Sass variables, Font Awesome icons, and bundled web fonts.

## Tech stack

- Vue 3 (`<script setup>`), Vite 5, Vue Router 4
- Axios and native `fetch`
- `json-server` 1.0.0 beta as the mock REST backend
- `vue-toastification`, `vue-spinner`, Font Awesome, Sass

## Project structure

```text
Jobs_app/
|-- src/
|   |-- views/          HomeView, JobsView, JobView, AddJob, EditJob, NotFoundView
|   |-- components/     Navbar, Hero, Homecard, JobListings, JobListing, BackButton
|   |-- router/         Vue Router route table
|   |-- assets/         CSS, Sass partials, fonts, logo
|   |-- jobs.json       json-server data source with sample jobs
|   `-- main.js         Vue app entry
|-- vite.config.js      Port 3000 and /api -> localhost:8000 proxy
`-- package.json
```

## Getting started

Prerequisites: Node.js and npm.

Install dependencies once:

```bash
npm install
```

Start the mock API in one terminal:

```bash
npm run server
```

This runs `json-server --watch src/jobs.json --port 8000`. The API is available at `http://localhost:8000/jobs`.

Start the Vue frontend in a second terminal:

```bash
npm run dev
```

Vite serves the app at `http://localhost:3000` and proxies `/api/*` to `http://localhost:8000/*`.

Other scripts:

```bash
npm run build     # production build in dist/
npm run preview   # preview the production build
```

> The frontend has no authentication or persistent database. It is designed to run together with `json-server`; add/update/delete operations modify `src/jobs.json` locally.

## License

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use requires a separate license from the copyright holder. Third-party dependencies remain under their respective licenses.
