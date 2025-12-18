# Autobotz Project Setup Guide

## Project Overview
This is a full-stack web application built with:
- **Frontend**: React 19, TypeScript, Tailwind CSS 4, Wouter (routing), Framer Motion
- **Backend**: Express.js, Node.js, TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Build Tools**: Vite, esbuild

## Prerequisites
- Node.js (v20 or higher)
- PostgreSQL database
- npm or yarn package manager

## Installation Steps

### 1. Install Dependencies
```bash
npm install
```

### 2. Environment Configuration
Create a `.env` file in the project root with the following variables:

```env
# Database Configuration (REQUIRED)
DATABASE_URL=postgresql://user:password@localhost:5432/autobotz

# Server Configuration
PORT=5000
NODE_ENV=development

# Session Secret (generate a secure random string for production)
SESSION_SECRET=your-secure-random-string-here

# Replit Configuration (optional, for deployment on Replit)
# REPLIT_INTERNAL_APP_DOMAIN=
# REPLIT_DEV_DOMAIN=
# REPL_ID=
```

### 3. Database Setup
Run database migrations:
```bash
npm run db:push
```

This will create the necessary database tables based on your schema.

## Development

### Start Development Server
```bash
npm run dev
```
This starts the Express server with hot reloading on port 5000 (or PORT from .env).

### Start Client Development Server (Alternative)
```bash
npm run dev:client
```
This starts only the Vite dev server on port 5000.

### Type Checking
```bash
npm run check
```
Runs TypeScript type checking without emitting files.

## Production Build

### Build for Production
```bash
npm run build
```
This will:
1. Build the client (Vite) to `dist/public/`
2. Bundle the server (esbuild) to `dist/index.cjs`

### Start Production Server
```bash
npm start
```
Runs the production build from `dist/index.cjs`.

## Project Structure
```
autobotz-project/
├── client/                 # Frontend application
│   ├── public/            # Static assets
│   ├── src/
│   │   ├── components/    # React components
│   │   │   └── ui/       # shadcn/ui components
│   │   ├── hooks/        # Custom React hooks
│   │   ├── lib/          # Utilities and configurations
│   │   ├── pages/        # Page components
│   │   ├── App.tsx       # Main App component
│   │   ├── main.tsx      # Entry point
│   │   └── index.css     # Global styles
│   └── index.html        # HTML template
├── server/               # Backend application
│   ├── index.ts         # Server entry point
│   ├── routes.ts        # API route definitions
│   ├── storage.ts       # Storage interface and implementation
│   ├── static.ts        # Static file serving
│   └── vite.ts          # Vite dev middleware
├── shared/              # Shared code between client and server
│   └── schema.ts        # Database schema definitions
├── script/              # Build scripts
│   └── build.ts         # Production build script
├── migrations/          # Database migrations (generated)
├── package.json
├── tsconfig.json
├── vite.config.ts
├── drizzle.config.ts
└── tailwind.config.ts
```

## Key Features

### Authentication
The project includes a basic user authentication setup with:
- User schema in `shared/schema.ts`
- Storage interface for CRUD operations
- Session management ready (express-session, passport)

### UI Components
The project uses shadcn/ui components with:
- Tailwind CSS 4 with custom theme
- Framer Motion for animations
- Lucide React for icons
- Full component library in `client/src/components/ui/`

### API Routes
API routes should be defined in `server/routes.ts` and prefixed with `/api`.

## Troubleshooting

### Database Connection Issues
- Ensure PostgreSQL is running
- Verify `DATABASE_URL` in `.env` is correct
- Check database credentials and permissions

### Port Already in Use
- Change `PORT` in `.env` to an available port
- Check for other processes using port 5000: `lsof -i :5000`

### Type Errors
- Run `npm run check` to see all TypeScript errors
- Ensure all dependencies are installed: `npm install`

## Security Notes

### Before Production Deployment:
1. Generate a strong `SESSION_SECRET`
2. Set `NODE_ENV=production`
3. Use environment-specific database credentials
4. Review and address npm audit warnings
5. Enable HTTPS/SSL for production
6. Set up proper CORS policies
7. Implement rate limiting for API endpoints

### NPM Security Audit
The project has some npm security warnings. To review:
```bash
npm audit
```

To fix non-breaking issues:
```bash
npm audit fix
```

## Additional Resources
- [React Documentation](https://react.dev/)
- [Express.js](https://expressjs.com/)
- [Drizzle ORM](https://orm.drizzle.team/)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)

