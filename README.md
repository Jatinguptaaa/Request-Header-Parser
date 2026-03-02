# Request Header Parser Microservice

A lightweight API that parses HTTP request headers and returns client information.

## Features

- Get client IP address
- Retrieve accept-language header
- Extract user-agent information
- CORS enabled for cross-origin requests

## API Endpoints

### GET `/api/whoami`

Returns client information based on request headers.

**Response:**
```json
{
  "ipaddress": "192.168.1.1",
  "language": "en-US,en;q=0.9",
  "software": "Mozilla/5.0..."
}
```

## Setup

1. Clone the repository
2. Install dependencies:
   ```
   npm install
   ```
3. Create `.env` file with `PORT` variable (defaults to 3000)
4. Start the server:
   ```
   npm start
   ```

## Usage

Open your browser or make a request to:
```
http://localhost:3000/api/whoami
```

## Technologies

- Node.js
- Express.js
- CORS
- dotenv
