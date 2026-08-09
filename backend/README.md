# Hotel Booking App - Backend API

Backend RESTful service for searching, managing, and booking hotel rooms, built with Node.js, TypeScript, Express, Prisma ORM, and SQLite, featuring interactive Swagger UI documentation.

---

## Features to Implement

- Search hotels / get hotels
- Book hotels
- Add to favorites
- Add hotel as an Admin
- Remove hotel as an Admin

---

## Tech Stack

- **Runtime & Language**: Node.js (v18+) with TypeScript (`tsconfig.json` strict mode)
- **Web Framework**: Express.js (`express`, `@types/express`, `cors`)
- **ORM & Data Layer**: Prisma ORM (`@prisma/client`, `prisma`)
- **Database Engine**: SQLite (`file:./dev.db`) for zero-config local development
- **Schema Validation**: Zod (`zod`) for request params, body, and query payload validation
- **API Documentation**: Swagger UI (`swagger-ui-express` & `swagger-jsdoc`) hosted at `/api/v1/docs`
- **Development Tooling**: `tsx` & `nodemon` for instant live-reloading

---

## API Design

```text
/api/v1

/docs
  GET    /docs                # Interactive Swagger UI Documentation
  GET    /docs/swagger.json   # OpenAPI 3.0 Specification JSON

/hotels
  GET    /hotels
  GET    /hotels/:hotelId
  POST   /hotels              # admin
  PATCH  /hotels/:hotelId     # admin
  DELETE /hotels/:hotelId     # admin

/hotels/:hotelId/rooms
  GET    /hotels/:hotelId/rooms
  POST   /hotels/:hotelId/rooms
  PATCH  /hotels/:hotelId/rooms/:roomId
  DELETE /hotels/:hotelId/rooms/:roomId

/search
  GET    /search/hotels
  GET    /search/availability

/bookings
  POST   /bookings
  GET    /bookings
  GET    /bookings/:bookingId
  POST   /bookings/:bookingId/cancel

/favorites
  GET    /favorites
  POST   /favorites/:hotelId
  DELETE /favorites/:hotelId
```

---

## Database Design

### Entity Relationship (ER) Diagram

```mermaid
erDiagram
    HOTEL ||--o{ ROOM : contains
    HOTEL ||--o{ BOOKING : receives
    ROOM ||--o{ BOOKING : reserved_in
    HOTEL ||--o{ FAVORITE : favorited_in

    HOTEL {
        string id PK
        string name
        string description
        string address
        string city
        string country
        decimal rating
        json amenities
        json image_urls
        datetime created_at
        datetime updated_at
    }

    ROOM {
        string id PK
        string hotel_id FK
        string room_number
        string type
        decimal price_per_night
        int capacity
        json amenities
        datetime created_at
        datetime updated_at
    }

    BOOKING {
        string id PK
        string hotel_id FK
        string room_id FK
        string guest_name
        string guest_email
        string guest_phone
        date check_in_date
        date check_out_date
        int total_guests
        decimal total_price
        enum status "CONFIRMED | CANCELLED"
        datetime created_at
        datetime updated_at
    }

    FAVORITE {
        string id PK
        string user_id "Guest/User identifier"
        string hotel_id FK
        datetime created_at
    }
```

### Table Schemas

#### 1. `hotels` Table
| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `VARCHAR(36)` / `UUID` | `PRIMARY KEY` | Unique hotel identifier |
| `name` | `VARCHAR(255)` | `NOT NULL` | Hotel name |
| `description` | `TEXT` | | Overview & description |
| `address` | `VARCHAR(255)` | `NOT NULL` | Street address |
| `city` | `VARCHAR(100)` | `NOT NULL`, `INDEX` | City location for search |
| `country` | `VARCHAR(100)` | `NOT NULL` | Country location |
| `rating` | `DECIMAL(3, 2)` | `DEFAULT 0.0` | Rating score (e.g. 4.50) |
| `amenities` | `JSON` | | Array of amenities (WiFi, Pool, Gym, etc.) |
| `image_urls` | `JSON` | | Array of image asset URLs |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Creation record timestamp |
| `updated_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Last update timestamp |

#### 2. `rooms` Table
| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `VARCHAR(36)` / `UUID` | `PRIMARY KEY` | Unique room identifier |
| `hotel_id` | `VARCHAR(36)` | `FOREIGN KEY -> hotels(id) ON DELETE CASCADE`, `INDEX` | Associated hotel |
| `room_number` | `VARCHAR(50)` | `NOT NULL` | Room number or designation (e.g. "101", "Deluxe Suite 3") |
| `type` | `VARCHAR(50)` | `NOT NULL` | Room type (`Single`, `Double`, `Deluxe`, `Suite`) |
| `price_per_night` | `DECIMAL(10, 2)` | `NOT NULL` | Nightly rate |
| `capacity` | `INT` | `NOT NULL`, `DEFAULT 1` | Maximum guest capacity |
| `amenities` | `JSON` | | Room-specific amenities |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Creation timestamp |
| `updated_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Last update timestamp |

#### 3. `bookings` Table
| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `VARCHAR(36)` / `UUID` | `PRIMARY KEY` | Unique booking identifier |
| `hotel_id` | `VARCHAR(36)` | `FOREIGN KEY -> hotels(id)`, `INDEX` | Booked hotel |
| `room_id` | `VARCHAR(36)` | `FOREIGN KEY -> rooms(id)`, `INDEX` | Booked room |
| `guest_name` | `VARCHAR(255)` | `NOT NULL` | Guest full name |
| `guest_email` | `VARCHAR(255)` | `NOT NULL` | Guest contact email |
| `guest_phone` | `VARCHAR(50)` | | Guest contact phone |
| `check_in_date` | `DATE` | `NOT NULL`, `INDEX` | Reservation check-in date |
| `check_out_date` | `DATE` | `NOT NULL`, `INDEX` | Reservation check-out date |
| `total_guests` | `INT` | `NOT NULL` | Number of guests |
| `total_price` | `DECIMAL(10, 2)` | `NOT NULL` | Total cost of stay |
| `status` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'CONFIRMED'` | `CONFIRMED` or `CANCELLED` |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Booking timestamp |
| `updated_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Last update timestamp |

#### 4. `favorites` Table
| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `VARCHAR(36)` / `UUID` | `PRIMARY KEY` | Unique favorite entry ID |
| `user_id` | `VARCHAR(255)` | `NOT NULL`, `INDEX` | Guest or session user identifier |
| `hotel_id` | `VARCHAR(36)` | `FOREIGN KEY -> hotels(id) ON DELETE CASCADE` | Favorited hotel |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Creation timestamp |

> **Unique Constraint**: `UNIQUE(user_id, hotel_id)` prevents duplicate favorites per user.

### API to Database Mapping

- **`GET /api/v1/search/availability`**: Queries `rooms` joined with `bookings` where `check_in_date < target_checkout AND check_out_date > target_checkin AND status = 'CONFIRMED'` to find overlaps and filter for available rooms.
- **`GET /api/v1/search/hotels`**: Filters `hotels` by `city`, price range (via `rooms.price_per_night`), rating, and capacity.
- **`GET /api/v1/favorites` & `POST /api/v1/favorites/:hotelId`**: Reads/writes records in `favorites` filtered by `user_id` (passed via header e.g. `x-user-id` or query parameter).