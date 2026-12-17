# ColdVault – Cold Storage Management System

ColdVault is a full-stack cold-storage management application that helps admins manage chambers, customers, bookings, and generate PDF reports through an interactive dashboard.

## Tech Stack

- **Frontend:** React 18, Vite, Tailwind CSS, Axios
- **Backend:** Java 21, Spring Boot 3.3.5, Spring Data JPA
- **Database:** MySQL 8
- **Tools:** Maven, jsPDF

## Features

- Admin signup and login
- Chamber management (CRUD)
- Customer management (CRUD)
- Booking creation and management
- Duplicate-name validation
- Dashboard with charts and analytics
- PDF export and printable reports

## Project Structure

```text
ColdVault/
├── backend/             # Spring Boot REST API
└── coldvault-updated/   # React + Vite frontend
```

## Getting Started

### 1. Backend Setup

```bash
cd backend
```

Create a MySQL database:

```sql
CREATE DATABASE coldvault_db;
```

Configure `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/coldvault_db
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
```

Run the backend (Windows):

```bash
mvnw.cmd spring-boot:run
```

Backend URL: `http://localhost:8080/api`

### 2. Frontend Setup

```bash
cd coldvault-updated
npm install
```

Configure `.env`:

```env
VITE_API_BASE_URL=http://localhost:8080/api
```

Start frontend:

```bash
npm run dev
```

Frontend URL: `http://localhost:5173`

## Build

Backend:

```bash
mvnw.cmd clean package
```

Frontend:

```bash
npm run build
```

## Future Improvements

- JWT authentication and password hashing
- Enhanced security and validation
- Improved error handling

## License

MIT (if applicable)