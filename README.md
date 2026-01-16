# Travel API TS

This is a RESTful API for managing travel-related information, including cities, tourist places, and user authentication. It is built with NestJS and TypeScript.

## Features

- Create a city
- Get a list of all cities
- Search for cities
- Delete a city
- Edit a city
- Add tourist places for a city
- Delete a tourist place
- Edit a tourist place
- User registration
- User login
- Authenticated routes

## Prerequisites

- Node.js (version X.X.X)
- npm (version X.X.X)
- PostgreSQL (version X.X.X)

## Installation

Clone the repository:

```shell
git clone https://github.com/BaseMax/TravelAPITS.git
```

Install the dependencies:

```shell
cd TravelAPITS
npm install
```

Configure the database:

- Create a PostgreSQL database.
- Update the database configuration in `src/config/database.ts`.

Run database migrations:

```shell
npm run migration:run
```

Start the server:

```shell
npm run start:dev
```

The API server will start running at http://localhost:3000.

## API Endpoints

### Cities

- `POST /cities` - Create a city
- `GET /cities` - Get a list of all cities
- `GET /cities/search?q={query}` - Search for cities (replace {query} with the search term)
- `GET /cities/{id}` - Get details of a specific city
- `PUT /cities/{id}` - Update a specific city
- `DELETE /cities/{id}` - Delete a specific city

### Tourist Places

- `POST /cities/{cityId}/tourist-places` - Add a tourist place for a city
- `GET /cities/{cityId}/tourist-places` - Get tourist places for a city
- `GET /cities/{cityId}/tourist-places/{id}` - Get details of a specific tourist place
- `PUT /cities/{cityId}/tourist-places/{id}` - Update a specific tourist place
- `DELETE /cities/{cityId}/tourist-places/{id}` - Delete a specific tourist place

### Authentication

- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `GET /auth/check` - Check authentication status

## Environment Variables

Make sure to set the following environment variables:

- `PORT` - The port on which the server will run (default: 3000)
- `DATABASE_HOST` - PostgreSQL database host
- `DATABASE_PORT` - PostgreSQL database port
- `DATABASE_USERNAME` - PostgreSQL database username
- `DATABASE_PASSWORD` - PostgreSQL database password
- `DATABASE_NAME` - PostgreSQL database name
- `JWT_SECRET` - Secret key for JSON Web Token generation

## Screenshots
<img width="1920" height="1080" alt="Screenshot 2026-01-16 115310" src="https://github.com/user-attachments/assets/6de752e1-5d9c-4d9c-8ee6-3f23759ff255" />
<img width="1917" height="999" alt="Screenshot 2026-01-16 115418" src="https://github.com/user-attachments/assets/6640e4f8-d37b-46d7-9317-6abbf021c388" />
<img width="1916" height="1011" alt="Screenshot 2026-01-16 115441" src="https://github.com/user-attachments/assets/89771d14-020e-4ee5-a112-f2d84591e53c" />
<img width="963" height="398" alt="Screenshot 2026-01-16 115502" src="https://github.com/user-attachments/assets/7c49535f-7221-43c6-8371-e31519638a49" />
<img width="1919" height="1019" alt="Screenshot 2026-01-16 115509" src="https://github.com/user-attachments/assets/43e37485-7dc9-4fb3-bcf8-efde1e6c1cc4" />
<img width="1915" height="1020" alt="Screenshot 2026-01-16 115520" src="https://github.com/user-attachments/assets/92709e36-0169-4c28-bb68-ca7608287de6" />
<img width="1919" height="994" alt="Screenshot 2026-01-16 115553" src="https://github.com/user-attachments/assets/3e7dbf2b-36b4-4998-9f6a-a995ab24e62f" />
<img width="1920" height="1080" alt="Screenshot 2026-01-16 115949" src="https://github.com/user-attachments/assets/9357a15d-1828-497f-9a5e-3816c96d1242" />
<img width="1920" height="1080" alt="Screenshot 2026-01-16 120147" src="https://github.com/user-attachments/assets/688759ec-980b-4b8f-9619-b79a3e7457c0" />

