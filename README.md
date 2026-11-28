# ServiceOnboard: service center onboarding with maps

A full-stack app for signing up service centers. A center fills in a multi-step form (basic details, categories, location on a map, photos). Admins see every center on a clustered Google Map and in a paginated dashboard.

## Features

- **Onboarding form** split into sections: basic details, category selector, location, image uploader (`useServiceForm` hook)
- **Location picker** with Google Maps and coordinates saved as latitude/longitude
- **Image uploads**: Multer → Cloudinary, with local temp files cleaned up after upload
- **Admin dashboard**: login, paginated list, detail modal, and a map with marker clustering (`@googlemaps/markerclusterer`)
- **PostgreSQL** with native string arrays for categories and image URLs

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | React 19, Vite, TypeScript, Tailwind CSS v4, `@react-google-maps/api` |
| Backend | Node.js, Express 5, TypeScript, Multer |
| Data | PostgreSQL, Prisma 7 (`@prisma/adapter-pg`) |
| Storage | Cloudinary |

## Getting started

```bash
npm install            # also runs prisma generate + build
npx prisma migrate dev
npm run dev            # API

cd client && npm install && npm run dev
```

Backend `.env`:

```env
DATABASE_URL=postgresql://...
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
PORT=5000
```

Client `.env`:

```env
VITE_API_URL=http://localhost:5000
VITE_GOOGLE_MAPS_API_KEY=...
VITE_ADMIN_EMAIL=...
VITE_ADMIN_PASSWORD=...
```
