# SVG Studio

Production-ready SaaS starter for converting PNG, JPG, JPEG, WebP, BMP and GIF images into editable SVG files.

## Architecture

This project is split into two parts:
- **Frontend**: Next.js 15 App Router with React 19 and TypeScript
- **Backend**: Node.js/Express API with TypeScript and MongoDB

## Frontend Stack

- Next.js 15 App Router, React 19, TypeScript
- Tailwind CSS v4, Shadcn-compatible component structure, Framer Motion
- React hooks and server actions for data fetching

## Backend Stack

- Node.js with Express.js and TypeScript
- MongoDB with Mongoose ORM
- JWT authentication
- Sharp preprocessing, Potrace monochrome tracing, ImageTracerJS color tracing, SVGO optimization
- Groq AI SVG cleanup and component generation
- Stripe-ready pricing structure

## Installation

### Backend Setup

```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your MongoDB URI and API keys
npm run dev
```

The backend will run on `http://localhost:3001`

### Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env
# Set NEXT_PUBLIC_API_URL=http://localhost:3001 in .env
npm run dev
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login and get JWT token

### File Operations
- `POST /api/upload` - Upload a file (requires auth)
- `GET /api/history` - Get user's file history (requires auth)
- `PATCH /api/files/:id/rename` - Rename a file (requires auth)
- `DELETE /api/files/:id` - Delete a file (requires auth)
- `PATCH /api/files/:id/favorite` - Toggle favorite (requires auth)
- `POST /api/files/:id/duplicate` - Duplicate a file (requires auth)

### SVG Operations
- `POST /api/convert` - Convert image to SVG (requires auth)
- `POST /api/optimize` - Optimize SVG
- `POST /api/export` - Export SVG in various formats

## Notes

This is a production scaffold with a split architecture. The backend handles all heavy processing (image conversion, SVG optimization, database operations) while the frontend provides the UI. For real deployment, connect the backend to S3/R2 storage, add Stripe checkout/webhooks, and harden background removal with a dedicated ML/rembg service.

See [backend/README.md](backend/README.md) for detailed backend documentation.
