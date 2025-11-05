# Cursor Demo Backend

NestJS backend project with TypeORM and PostgreSQL.

## Prerequisites

- Node.js (v18 or higher)
- PostgreSQL (running locally or remotely)
- npm or yarn

## Installation

1. Install dependencies:
```bash
npm install
```

2. Copy the environment example file:
```bash
cp .env.example .env
```

3. Update the `.env` file with your database credentials:
```
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASS=postgres
DB_NAME=project_mgmt
```

## Running the application

```bash
# development
npm run start:dev

# production mode
npm run start:prod
```

## Project Structure

```
src/
├── app.module.ts          # Main application module
├── app.controller.ts      # Health check controller
├── main.ts                # Application entry point
├── config/
│   └── typeorm.config.ts  # TypeORM configuration
├── modules/               # Feature modules (empty for now)
└── common/                # Shared utilities, decorators, guards, interceptors (empty for now)
```

## Health Check

The application includes a health check endpoint:

```bash
GET /health
```

Returns: `{ status: 'ok' }`

## Features

- ✅ NestJS with TypeScript
- ✅ TypeORM with PostgreSQL
- ✅ Environment configuration with @nestjs/config
- ✅ Global validation pipe (class-validator, class-transformer)
- ✅ Passport and JWT packages installed (ready for auth implementation)
- ✅ TypeORM auto-loading entities
- ✅ Development mode synchronization enabled

## Next Steps

- Add authentication modules
- Add project management modules
- Add task management modules
