# Auth Service

Authentication and authorization microservice built with modern backend technologies.

## Features

- User registration
- User login
- JWT authentication
- Access & refresh tokens
- Password hashing
- Role-based authorization
- REST API
- Environment-based configuration
- Docker support
- PostgreSQL integration

---

## Tech Stack

- C++
- REST API
- PostgreSQL
- Docker
- JWT
- CMake

---

## Project Structure

```bash
auth-service/
├── src/                # Source files
├── include/            # Header files
├── database/           # Database logic
├── docker/             # Docker configuration
├── CMakeLists.txt
└── README.md
```

---

## Getting Started

### Clone repository

```bash
git clone https://github.com/PleskachSasha/auth-service.git
cd auth-service
```

### Build project

```bash
mkdir build
cd build
cmake ..
make
```

---

## Environment Variables

Create `.env` file:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=auth_db
DB_USER=postgres
DB_PASSWORD=password

JWT_SECRET=your_secret_key
```

---

## Run with Docker

```bash
docker-compose up --build
```

---

## API Endpoints

### Authentication

| Method | Endpoint           | Description         |
|--------|-------------------|---------------------|
| POST   | `/auth/register`  | Register new user   |
| POST   | `/auth/login`     | Login user          |
| POST   | `/auth/refresh`   | Refresh JWT token   |

### Users

| Method | Endpoint     | Description        |
|--------|--------------|--------------------|
| GET    | `/users/me`  | Get current user   |

---

## Future Improvements

- OAuth2 support
- Email verification
- Password reset
- Rate limiting
- Redis session storage
- Unit & integration tests

---

## License

This project is licensed under the MIT License.

---

## Author

GitHub: https://github.com/PleskachSasha
