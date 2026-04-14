# Mapbox GPS Fleet Dashboard

A Next.js dashboard for visualizing a simulated Dubai fleet on Mapbox, tracking live-style GPS activity, and managing ROI/fleet settings through an admin panel.

## Features

- Live animated fleet map built with Mapbox GL and `react-map-gl`
- Dynamic vehicle movement across predefined Dubai routes
- Fleet KPI widgets (active cars, trips, passengers, revenue, utilization)
- ROI calculator and tier/package configuration tools
- Admin panel for:
  - ROI tier and USD package management
  - Fleet metrics configuration
  - Fleet video URL configuration
  - Config export/import and reset
- API-driven data refresh for dashboard and admin workflows

## Tech Stack

- Next.js 14
- TypeScript
- Tailwind CSS
- Shadcn UI + Radix UI
- Mapbox GL / react-map-gl

## Getting Started

### 1) Install dependencies

```bash
yarn install
```

### 2) Configure environment variables

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Set the following variables:

```env
ADMIN_PASSWORD=your_secure_password
NEXT_PUBLIC_MAPBOX_TOKEN=your_mapbox_public_token
```

> Get a Mapbox token from [https://account.mapbox.com](https://account.mapbox.com).

### 3) Run the app

```bash
yarn dev
```

Open [http://localhost:3000](http://localhost:3000).

## App Routes

- `/` - ROI calculator view
- `/fleet` - Fleet dashboard with live map and metrics
- `/admin` - Password-protected admin configuration panel

## Available Scripts

- `yarn dev` - Start development server
- `yarn build` - Build for production
- `yarn start` - Start production server
- `yarn lint` - Run linting

## API Endpoints

- `GET /api/fleet/data` - Fetch fleet stats
- `POST /api/fleet/data` - Save fleet stats
- `GET /api/fleet/video` - Fetch fleet video configuration
- `POST /api/fleet/video` - Save fleet video configuration
- `POST /api/admin/verify` - Verify admin password
- `GET/POST /api/admin/config` - Read/update ROI config
- `POST /api/admin/reset` - Reset configuration defaults

## Security Notes

- Change `ADMIN_PASSWORD` before deployment.
- Keep `.env` out of version control.
- Use a restricted Mapbox public token for your domain in production.
