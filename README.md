# Train-Ticket-booking-webapp
📌 About the Project  The Train Ticket Booking Web App is a complete end-to-end solution that allows users to search trains, book tickets, manage bookings, and view travel history — all from a clean, intuitive interface
# 🚂 Train Booking System

A modern, full-stack train ticketing web application with real-time seat selection, JWT authentication, and responsive design.

## Features

- ✅ User authentication (signup/login with JWT)
- ✅ Train search by source, destination, and date
- ✅ Real-time seat map visualization
- ✅ Seat hold mechanism (5-minute reservation)
- ✅ Responsive mobile-first design
- ✅ RESTful API with Spring Boot
- ✅ React frontend with modern UI

## Tech Stack

**Backend:**
- Java 17 + Spring Boot 3.2
- Spring Security + JWT
- Spring Data JPA
- PostgreSQL
- Redis (for caching & seat locks)

**Frontend:**
- React 18
- React Router
- Axios
- Vite

## Prerequisites

- Java 17+
- Maven 3.6+
- Node.js 18+
- PostgreSQL 14+
- Redis 7+ (optional for MVP)

## Quick Start

### 1. Database Setup

```bash
# Create PostgreSQL database
psql -U postgres
CREATE DATABASE trainbooking;
\q
```

### 2. Backend Setup

```bash
cd backend

# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

Backend will start on `http://localhost:8080`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

Frontend will start on `http://localhost:5173`

## Configuration

### Backend (application.yml)

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/trainbooking
    username: postgres
    password: your_password
  
jwt:
  secret: your-secret-key-min-256-bits
  expiration: 86400000
```

### Frontend (vite.config.js)

API proxy is configured to forward `/api` requests to `http://localhost:8080`

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Create new account
- `POST /api/auth/login` - Login

### Trains
- `GET /api/trains?source=X&dest=Y&date=YYYY-MM-DD` - Search trains
- `GET /api/trains/{id}` - Get train details
- `GET /api/schedules/{id}` - Get schedule details

### Bookings
- `POST /api/bookings/hold` - Hold seats temporarily
- `GET /api/bookings/schedules/{scheduleId}/seats` - Get seat map

## Project Structure

```
train-booking-app/
├── backend/
│   ├── src/main/java/com/trainbooking/
│   │   ├── model/          # Domain entities
│   │   ├── repository/     # Data access layer
│   │   ├── controller/     # REST controllers
│   │   ├── security/       # JWT & security config
│   │   └── TrainBookingApplication.java
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── pages/          # React pages
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## Usage

1. **Sign Up**: Create a new account
2. **Search Trains**: Enter source, destination, and date
3. **View Seats**: Click "View Seats" on any train
4. **Select Seats**: Click on available seats (green)
5. **Book**: Click "Book" to hold seats for 5 minutes

## Seat Status Legend

- 🟢 **Green** - Available
- 🔵 **Blue** - Selected by you
- 🔴 **Red** - Already booked
- 🟡 **Yellow** - Temporarily held

## Development

### Add Sample Data

You can add sample trains and schedules through the database or create an admin API endpoint.

```sql
INSERT INTO trains (train_no, name, stations, rows, cols, fare_base, coach_type)
VALUES ('12345', 'Express Train', 'Mumbai,Pune,Delhi', 10, 4, 500.0, 'AC');

INSERT INTO schedules (train_id, date, departure_time, arrival_time, source, destination)
VALUES (1, '2025-12-01', '08:00:00', '20:00:00', 'Mumbai', 'Delhi');
```

## Deployment

### Docker (Coming Soon)

```bash
docker-compose up
```

### Production Checklist

- [ ] Change JWT secret in production
- [ ] Enable HTTPS
- [ ] Configure CORS properly
- [ ] Set up Redis for production
- [ ] Enable database connection pooling
- [ ] Add rate limiting
- [ ] Set up monitoring (Prometheus/Grafana)

## Future Enhancements

- WebSocket for real-time seat updates
- Payment integration (Stripe/PayPal)
- Dynamic pricing
- Group booking & split payments
- Email notifications
- QR code tickets
- Admin dashboard
- Multi-modal routing
- Mobile app

## License

MIT

## Support

For issues and questions, please open an issue on GitHub.
