<div align="center">

<img src="https://www.goalpaddy.com/goal-paddy-logo.svg" alt="GoalPaddy Logo" width="200" height="200">

# GoalPaddy Backend

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)

**AI-Powered Goal Tracking and Collaboration Platform**

[Features](#-features) • [Quick Start](#-quick-start) • [API Documentation](#-api-documentation) • [Architecture](#-architecture) • [Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)
- [Project Structure](#-project-structure)
- [Development](#-development)
- [Testing](#-testing)
- [Database Migrations](#-database-migrations)
- [Deployment](#-deployment)
- [Environment Variables](#-environment-variables)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

GoalPaddy is an intelligent goal-tracking platform that transforms user goals into structured, coach-guided action plans. The backend leverages AI (OpenAI) to refine goals using proven coaching frameworks (WOOP, GROW, SMART) and provides features for goal management, group collaboration, accountability partnerships, and task automation.

### Key Capabilities

- **AI Goal Coaching**: Intelligent goal refinement using multiple coaching frameworks
- **Smart Goal Breakdown**: Automatic milestone and task generation
- **Group Collaboration**: Shared goals with team members
- **Accountability Partners**: "Paddy" system for one-on-one goal support
- **Task Management**: Automated todo generation with scheduling
- **Push Notifications**: Real-time updates via Expo push notifications
- **Subscription Management**: RevenueCat integration for premium features

---

## ✨ Features

### Core Features

- 🤖 **AI-Powered Goal Refinement**
  - WOOP (Wish, Outcome, Obstacle, Plan) framework integration
  - GROW coaching model for attribute extraction
  - SMART goal validation and structuring
  - Multi-step goal clarification and refinement

- 📊 **Goal Management**
  - Goal creation with AI-assisted refinement
  - Milestone tracking and progress monitoring
  - Automatic task generation from milestones
  - Goal activity tracking and history

- 👥 **Collaboration**
  - Group goal creation and management
  - Member invitations and role management
  - Group activity feeds
  - Nudge system for accountability

- 🤝 **Accountability Partners (Paddy)**
  - One-on-one goal partnerships
  - Paddy invitations and acceptance flow
  - Shared goal visibility

- 📱 **Notifications**
  - Push notifications via Expo
  - Email notifications
  - In-app notification system

- 🔄 **Automation**
  - Scheduled cron jobs for goal tracking
  - Automatic reminder generation
  - Calendar integration support

### Additional Features

- User authentication (JWT, Google Sign-In, Apple Sign-In)
- Avatar management
- Interest categories
- Contact form handling
- App configuration management
- RevenueCat subscription integration

---

## 🛠 Tech Stack

### Core Framework
- **NestJS** (v11) - Progressive Node.js framework
- **TypeScript** (v5.7) - Type-safe development
- **MongoDB** (v8.18) with Mongoose - Database
- **Express** - HTTP server

### AI & Machine Learning
- **OpenAI SDK** (v2.0) - AI model integration
- **Google Generative AI** - Alternative AI provider
- **Genkit** - AI orchestration
- **Zod** - Schema validation

### Authentication & Security
- **Passport.js** - Authentication middleware
- **JWT** - Token-based authentication
- **bcryptjs** - Password hashing
- **Firebase Admin** - Apple/Google sign-in

### Background Jobs & Scheduling
- **Bull** (v4.16) - Redis-based job queue
- **@nestjs/schedule** - Cron job scheduling

### API Documentation
- **Swagger/OpenAPI** - API documentation and testing

### Additional Libraries
- **class-validator** & **class-transformer** - DTO validation
- **Joi** - Environment variable validation
- **dayjs** - Date manipulation
- **nodemailer** - Email services
- **expo-server-sdk** - Push notifications

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher)
- **npm** (v9 or higher) or **yarn**
- **MongoDB** (v6 or higher) - Local or cloud instance (MongoDB Atlas)
- **Redis** (v6 or higher) - For Bull queue (optional for development)
- **OpenAI API Key** - For AI features
- **Google OAuth Credentials** - For Google Sign-In (optional)
- **Apple Sign-In Credentials** - For Apple Sign-In (optional)
- **SMTP Credentials** - For email services
- **RevenueCat API Key** - For subscription management (optional)

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd goalpaddy-backend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Environment Variables

Create a `.env` file in the root directory (see [Environment Variables](#-environment-variables) section):

```bash
cp .env.example .env  # If you have an example file
# Or create .env manually
```

### 4. Seed Initial Data (Optional)

```bash
# Seed avatars
npm run seed:avatars

# Seed interests
npm run seed:interests
```

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file with the following variables:

```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/goalpaddy
# Or for MongoDB Atlas:
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/goalpaddy

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRES=1d
REFRESH_TOKEN_SECRET=your-super-secret-refresh-token-key
REFRESH_EXPIRES=7d

# AI Configuration
OPENAI_MODEL=gpt-4o-mini
OPENAI_API_KEY=your-openai-api-key
MAX_OUTPUT_TOKENS=2048
GEMINI_API_KEY=your-gemini-api-key  # Optional, for Google AI

# Email Configuration (SMTP)
SMTP_HOST=smtp.zoho.com
SMTP_PORT=465
SMTP_EMAIL=your-email@domain.com
SMTP_PASSWORD=your-email-password

# RevenueCat (Optional)
REVENUECAT_AUTH_TOKEN=your-revenuecat-auth-token

# Firebase (Optional, for Apple/Google Sign-In)
FIREBASE_PROJECT_ID=your-firebase-project-id
FIREBASE_PRIVATE_KEY=your-firebase-private-key
FIREBASE_CLIENT_EMAIL=your-firebase-client-email
```

### Validation

Environment variables are validated on startup using Joi. The application will fail to start if required variables are missing or invalid.

---

## 🏃 Running the Application

### Development Mode

```bash
# Start in watch mode (auto-reload on changes)
npm run dev

# Or using NestJS CLI directly
npm run start:dev
```

The application will be available at:
- **API**: `http://localhost:3000/api/v2/`
- **Swagger UI**: `http://localhost:3000/api/v2/docs`

### Production Mode

```bash
# Build the application
npm run build

# Start production server
npm run start:prod
```

### Debug Mode

```bash
npm run start:debug
```

### Kill Port 3000 (if needed)

```bash
npm run kill3000
```

---

## 📚 API Documentation

### Swagger UI

Once the application is running, access the interactive API documentation at:

```
http://localhost:3000/api/v2/docs
```

### API Endpoints

The API is versioned under `/api/v2/`. Main endpoints include:

- **Authentication**: `/api/v2/auth/*`
- **Users**: `/api/v2/users/*`
- **Goals**: `/api/v2/goals/*`
- **Groups**: `/api/v2/groups/*`
- **Todos**: `/api/v2/todos/*`
- **Notifications**: `/api/v2/notifications/*`
- **Paddy**: `/api/v2/paddy/*`

### Authentication

Most endpoints require JWT authentication. Include the token in the Authorization header:

```
Authorization: Bearer <your-jwt-token>
```

---

## 📁 Project Structure

```
goalpaddy-backend/
├── src/
│   ├── app-config/          # Application configuration management
│   ├── auth/                # Authentication & authorization
│   │   ├── dto/             # Data transfer objects
│   │   ├── guards/          # Auth guards (JWT, Firebase, Admin)
│   │   └── services/        # Auth services (Google, Apple, JWT)
│   ├── avatars/             # Avatar management
│   ├── contact/             # Contact form handling
│   ├── cron/                # Scheduled jobs
│   │   └── jobs/            # Individual cron job implementations
│   ├── goals/               # Goal management
│   │   ├── dto/             # Goal DTOs
│   │   └── services/        # Goal services (start, refine, clarify, todos)
│   ├── groups/              # Group collaboration
│   │   ├── dto/             # Group DTOs
│   │   └── listeners/       # Event listeners for group activities
│   ├── invitations/         # Invitation management
│   ├── interests/           # User interests
│   ├── mail/                # Email services
│   ├── migrations/          # Database migrations
│   ├── notifications/       # Push & in-app notifications
│   ├── paddy/               # Accountability partner system
│   ├── revenue-cat/         # Subscription management
│   ├── seed/                # Database seeding scripts
│   ├── todos/                # Task management
│   ├── users/               # User management
│   ├── utils/               # Utility functions & AI prompts
│   │   ├── clearGoalCheckerPrompt.ts
│   │   ├── attributeExtractionPrompt.ts
│   │   ├── milestoneGenerationPrompt.ts
│   │   ├── todoGenerationPrompt.ts
│   │   └── v2systemPrompts.ts
│   ├── app.module.ts        # Root application module
│   ├── app.controller.ts    # Root controller
│   └── main.ts              # Application entry point
├── test/                    # E2E tests
├── dist/                    # Compiled output (generated)
├── .gitignore
├── nest-cli.json            # NestJS CLI configuration
├── package.json
├── tsconfig.json            # TypeScript configuration
└── README.md
```

### Key Modules

- **GoalsModule**: Core goal management with AI integration
- **GroupsModule**: Group collaboration features
- **AuthModule**: Authentication and authorization
- **NotificationsModule**: Push and email notifications
- **PaddyModule**: Accountability partner system
- **TodosModule**: Task management
- **CronModule**: Scheduled background jobs

---

## 💻 Development

### Code Style

The project uses:
- **ESLint** for linting
- **Prettier** for code formatting

```bash
# Format code
npm run format

# Lint and fix
npm run lint
```

### TypeScript Path Aliases

The project uses path aliases for cleaner imports:

```typescript
import { GoalsService } from '@/goals/goals.service';
```

Configured in `tsconfig.json`:
```json
{
  "paths": {
    "@/*": ["src/*"]
  }
}
```

### Adding New Features

1. **Create a new module**:
   ```bash
   nest generate module <module-name>
   ```

2. **Create a service**:
   ```bash
   nest generate service <module-name>/<service-name>
   ```

3. **Create a controller**:
   ```bash
   nest generate controller <module-name>/<controller-name>
   ```

### Event-Driven Architecture

The application uses NestJS Event Emitter for decoupled communication:

```typescript
// Emit event
this.eventEmitter.emit('milestone.completed', new MilestoneCompletedEvent(...));

// Listen to event
@OnEvent('milestone.completed')
handleMilestoneCompleted(event: MilestoneCompletedEvent) { ... }
```

---

## 🧪 Testing

### Unit Tests

```bash
# Run unit tests
npm run test

# Watch mode
npm run test:watch

# Coverage report
npm run test:cov
```

### E2E Tests

```bash
# Run end-to-end tests
npm run test:e2e
```

### Debug Tests

```bash
npm run test:debug
```

---

## 🔄 Database Migrations

### Available Migrations

```bash
# Remove redundant step IDs
npm run migrate:remove-redundant-ids

# Update todo milestone IDs
npm run migrate:update-todo-milestone-ids
```

### Creating New Migrations

Create migration scripts in `src/migrations/` and add corresponding npm scripts in `package.json`.

---

## 🚢 Deployment

### Build for Production

```bash
npm run build
```

### Deployment Package (AWS Elastic Beanstalk)

```bash
npm run deploy
```

This creates a `deploy.zip` file with:
- Compiled `dist/` directory
- `.ebextensions/` configuration
- `.platform/` configuration
- `package.json` and `package-lock.json`

### Environment-Specific Configuration

Ensure production environment variables are set in your deployment platform:
- AWS Elastic Beanstalk: Environment variables
- Heroku: Config vars
- Docker: Environment file or secrets

### Health Checks

The application exposes health check endpoints (if configured) for monitoring.

---

## 🔐 Environment Variables

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port | `3000` |
| `NODE_ENV` | Environment | `development`, `production` |
| `MONGODB_URI` | MongoDB connection string | `mongodb://localhost:27017/goalpaddy` |
| `JWT_SECRET` | JWT signing secret | `your-secret-key` |
| `REFRESH_TOKEN_SECRET` | Refresh token secret | `your-refresh-secret` |
| `OPENAI_MODEL` | OpenAI model name | `gpt-4o-mini` |
| `OPENAI_API_KEY` | OpenAI API key | `sk-...` |
| `SMTP_EMAIL` | SMTP email address | `noreply@example.com` |
| `SMTP_PASSWORD` | SMTP password | `your-password` |
| `REVENUECAT_AUTH_TOKEN` | RevenueCat API token | `your-token` |

### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `JWT_EXPIRES` | JWT expiration | `1d` |
| `REFRESH_EXPIRES` | Refresh token expiration | `7d` |
| `SMTP_HOST` | SMTP host | `smtp.zoho.com` |
| `SMTP_PORT` | SMTP port | `465` |
| `MAX_OUTPUT_TOKENS` | Max AI output tokens | `2048` |
| `GEMINI_API_KEY` | Google Gemini API key | - |

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit your changes**: `git commit -m 'Add some amazing feature'`
4. **Push to the branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Development Guidelines

- Follow TypeScript best practices
- Write tests for new features
- Update documentation as needed
- Follow the existing code style
- Ensure all tests pass before submitting PR

### Code Review Process

- All PRs require at least one approval
- Ensure CI/CD checks pass
- Address review comments promptly

---

## 📄 License

This project is **UNLICENSED** - see the `package.json` file for details.

---

## 🆘 Support

For issues, questions, or contributions:

- Open an issue on GitHub
- Contact the development team
- Check the [Swagger documentation](http://localhost:3000/api/v2/docs) for API details

---

## 🙏 Acknowledgments

- **Solomon Adesanya** - Developer & Creator - [Portfolio](https://www.solomonadesanya.com/)
- **NestJS** - Progressive Node.js framework
- **OpenAI** - AI capabilities
- **MongoDB** - Database solution
- All contributors and open-source libraries used in this project

---

<div align="center">

**Built with ❤️ using NestJS**

**Developed by [Solomon Adesanya](https://www.solomonadesanya.com/)**

[⬆ Back to Top](#goalpaddy-backend)

</div>
