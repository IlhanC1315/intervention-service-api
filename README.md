# Intervio (API)

Backend of a SaaS I'm building for small building companies and craftsmen. The idea is simple: the boss creates interventions, a planner schedules them and assigns technicians, the technicians do the job and write a report, and the customer can follow his intervention online.

Stack: NestJS, Prisma, PostgreSQL, Docker.

This is a work in progress. I wrote the full spec first (in French, see [SPEC.md](./SPEC.md)), then the database schema, and now I'm coding the modules one by one.

## What works for now

- Register: when a company owner signs up, the user, the company and the GDPR consent are created in one Prisma transaction, so there are no half-created accounts in the database
- Login with JWT, passwords hashed with bcrypt
- Roles (owner, planner, technician, customer) with a custom `@Roles()` decorator and a guard
- Consent log (type, version, IP, date) and last login tracking
- Helmet, CORS, compression and a global ValidationPipe that rejects unknown fields
- Swagger docs on `/docs`

## What's next

- [ ] Company and team management, invitations by email
- [ ] Customers
- [ ] Interventions with the status workflow
- [ ] Reports, comments, attachments
- [ ] History of every action on an intervention
- [ ] Tests
- [ ] Angular front

## The workflow

An intervention goes through these statuses:

```
DRAFT -> SCHEDULED -> IN_PROGRESS -> COMPLETED
```

Only the owner or a planner can schedule it, only an assigned technician can start and finish it, and only the owner can cancel it. Once it's completed or canceled you can't edit it anymore. Each company only sees its own data.

## Database

11 tables: Company, User, Customer, Intervention, InterventionTechnician, InterventionEvent, Report, Comment, Attachment, Invitation, ConsentLog. Everything is in `api/prisma/schema.prisma`.

## Run it locally

You need Node.js and Docker.

```bash
docker compose up -d          # starts PostgreSQL

cd api
npm install
cp .env.example .env          # then set DATABASE_URL and JWT_SECRET
npx prisma migrate dev
npm run start:dev
```

The API runs on http://localhost:3000/api and Swagger on http://localhost:3000/docs.
