# StayBooking Backend

A Spring Boot backend for a short-term accommodation booking platform (Airbnb-style). Provides RESTful APIs for user authentication, stay listing management, geospatial search, and booking operations. Deployed on Google Cloud Run.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 21 |
| Framework | Spring Boot 3.4.5 |
| Security | Spring Security + JWT (jjwt 0.11.5) |
| ORM | Spring Data JPA + Hibernate Spatial |
| Database | PostgreSQL + PostGIS |
| Storage | Google Cloud Storage (images) |
| Geocoding | Google Maps Geocoding API |
| Build | Gradle |

## Features

- **Role-based Access** — Two user roles: `HOST` (manage listings) and `GUEST` (search & book). Enforced via Spring Security.
- **Listing Management** — Hosts create stays with name, address, description, guest capacity, and up to 5 images uploaded to Google Cloud Storage.
- **Geospatial Search** — Addresses are geocoded via Google Maps API and stored as PostGIS Points, enabling proximity-based search for nearby stays.
- **Booking System** — Guests search available stays by dates and guest count, book stays, and cancel reservations.
- **JWT Authentication** — Stateless token-based auth with Bearer tokens.

## API Endpoints

| Method | Path | Role | Description |
|--------|------|------|-------------|
| POST | `/auth/register` | Public | Register (host or guest) |
| POST | `/auth/login` | Public | Login, returns JWT |
| GET | `/listings` | HOST | Get host's own listings |
| POST | `/listings` | HOST | Create listing (multipart) |
| DELETE | `/listings/{id}` | HOST | Delete a listing |
| GET | `/listings/search` | GUEST | Search by location, dates, guests |
| GET | `/listings/{id}/bookings` | HOST | Bookings for a listing |
| GET | `/bookings` | GUEST | Guest's bookings |
| POST | `/bookings` | GUEST | Create a booking |
| DELETE | `/bookings/{id}` | GUEST | Cancel a booking |

## Project Structure

```
src/main/java/com/laioffer/staybooking/
├── StaybookingApplication.java
├── AppConfig.java                     # Security filter chain, GCS + Geocoding beans
├── GlobalControllerExceptionHandler.java
├── model/                             # Entities, DTOs, request/response records
├── repository/                        # JPA repositories (spatial queries)
├── authentication/                    # Register + login + JWT
├── listing/                           # Listing CRUD + search
├── booking/                           # Booking CRUD + validation
├── location/                          # Google Maps geocoding service
├── security/                          # JWT filter, CORS, UserDetailsService
└── storage/                           # Google Cloud Storage image upload
```

## Getting Started

### Prerequisites

- Java 21+
- Docker & Docker Compose
- Google Cloud credentials (for GCS and Geocoding API)

### Run

```bash
# Start PostGIS database
docker-compose up -d

# Run the application
./gradlew bootRun
```

The server starts on `http://localhost:8080`.

### Environment

Configure in `application.yml`:
- PostgreSQL connection
- Google Cloud Storage bucket name
- Google Maps API key
- JWT secret

## Frontend

Pair with the [staybooking_frontend](https://github.com/xiao4Ricardo/staybooking_frontend) React app.

## License

This project is for educational purposes.
