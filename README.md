# RangpurEvent — Backend API

Express.js REST API for RangpurEvent, a community platform where users discover upcoming events, create events, join activities, and manage their event registrations.

## Related Applications

- **Live Client:** https://rangpur-event-frontend.vercel.app/
- **Client Repository:** https://github.com/Nafsun-baust/rangpur-event-client
- **Server Repository:** https://github.com/Nafsun-baust/rangpur-event

## API Features

- Create events for authenticated users.
- Retrieve upcoming and recent events.
- Retrieve event details and update or delete events.
- Allow users to join events and retrieve their joined events.
- Prevent duplicate event joins.
- Protect private routes using JWT verification with Better Auth JWKS.
- Restrict event updates and deletions to the event creator.

## Technology Stack

- Node.js
- Express.js
- MongoDB
- JSON Web Tokens (JWT) and jose
- CORS
- dotenv

## Run Locally

```bash
git clone https://github.com/Nafsun-baust/rangpur-event.git
cd rangpur-event
npm install
npm start
```

Before starting the server, configure these environment variables:

- `MONGODB_URI` — MongoDB connection string.
- `CLIENT_URL` — deployed or local client URL used for JWT verification.
- `PORT` — optional server port (defaults to 8000).

---
Backend for **RangpurEvent**, developed by **MD Nafsun Kabir**.
