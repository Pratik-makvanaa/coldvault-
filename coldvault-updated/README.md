# ColdVault

ColdVault is a React and Vite dashboard for cold-storage chamber, customer, inventory, booking, and billing management.

## Features

- Admin signup and login
- Chamber monitoring and capacity tracking
- Customer and inventory management
- Booking checkout and delete operations
- Dashboard alerts and temperature reporting
- PDF report generation

## Tech Stack

- React 18
- Vite
- Tailwind CSS
- Axios
- jsPDF
- REST API backend

## Setup

### Requirements

- Node.js
- npm
- Backend API running on port `8080`

### Frontend

```bash
npm install
cp env.example .env
npm run dev
```

The development server runs with Vite and proxies `/api` requests to `http://localhost:8080`.

### Environment Variables

Create `.env` from `env.example`:

```env
VITE_API_BASE_URL=http://localhost:8080/api
```

## Scripts

```bash
npm run dev
npm run build
npm run preview
```
