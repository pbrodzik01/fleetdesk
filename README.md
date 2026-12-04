# FleetDesk

A full-stack portfolio demo for managing a small vehicle fleet and its maintenance schedule. This is an independent demo inspired by operational software used by transport and workshop teams; it is not affiliated with CAB CAR or Hypris.

> This project was prepared with AI coding assistance. Review and understand the implementation before presenting or extending it, and adapt it to your own development decisions.

## What it demonstrates

- Responsive React and TypeScript dashboard with search, status filters, vehicle details, and service reminders
- TypeScript REST API built with Express
- PostgreSQL relational modelling, constraints, indexes, aggregate queries, and parameterized filtering
- Input validation with Zod and consistent HTTP error responses
- CRUD workflows for vehicles and maintenance records
- Docker Compose local environment with seeded demo data
- GitHub Actions workflow for building both workspaces

## Tech stack

React, TypeScript, Vite, Node.js, Express, PostgreSQL, `pg`, Zod, Docker Compose.

## Source code and setup

Download and extract [`FleetDesk-source.zip`](FleetDesk-source.zip). The archive contains the complete project, including the frontend, backend, database schema and seed data, Docker configuration, and CI workflow.

Requirements: Node.js 20+, npm 10+, and Docker with the Compose plugin.

1. Copy `.env.example` to `.env`.
2. Install dependencies with `npm install`.
3. Run `docker compose up --build` from the extracted project directory.
4. Open <http://localhost:8080>. The API health check is at <http://localhost:4000/api/health>.

All vehicle registrations and records are fictional demo data.
