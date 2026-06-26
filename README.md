# Chat App

A real-time chat backend built with Node.js, Express, MongoDB, and Socket.IO. Supports user authentication (with OTP-based password reset), profile management, one-to-one/group chats, conversations, and live messaging via WebSockets.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express
- **Database:** MongoDB (Mongoose)
- **Real-time:** Socket.IO
- **Auth:** JWT (access + refresh tokens), bcrypt
- **File uploads:** Multer
- **Email:** Nodemailer (OTP delivery)
- **Validation:** express-validator

## Project Structure

```
.
├── app.js                  # App entry point (Express + HTTP server + Socket.IO bootstrap)
├── common/                 # Shared error handling & validation helpers
├── controller/             # Route handlers (user, chat, conversation)
├── helper/                 # JWT, email sender, logger, data sanitizers
├── model/                  # Mongoose schemas (people, chat, conversation, notification)
├── multer/                 # File upload configuration
├── router/                 # Express routers (auth, user, chat, conversation)
├── services/               # Business logic + Socket.IO event handlers
├── uploads/                # Uploaded files (images, etc.)
└── vaildation/              # Request validation rules
```

## Getting Started

### Prerequisites

- Node.js (v16+ recommended)
- A running MongoDB instance

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root with the following keys:

| Variable | Description |
| --- | --- |
| `APP_NAME` | Application name |
| `APP_URL` | Base URL of the app |
| `API_SERVER_IP` | Server IP/host |
| `MONGODB_CONNECT_STRING` | MongoDB connection string |
| `JWT_TOKEN_SECRET` | Secret for signing access tokens |
| `JWT_REFRESH_TOKEN_SECRET` | Secret for signing refresh tokens |
| `OTP_EXPIRY_TIME` | OTP expiry duration (e.g. in minutes) |
| `SENDER_EMAIL` | Email address used to send OTPs |
| `SENDER_EMAI_APP_PASSWORD` | App password for the sender email account |

### Running the App

```bash
npm run dev
```

The server starts on **port 5000** by default (`http://localhost:5000`).

## API Endpoints

Base path for all routes: `/`

### Auth (`/auth`)

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/auth/sign-up` | Register a new user (supports profile image upload) |
| POST | `/auth/sign-in` | Sign in and receive auth tokens |
| PATCH | `/auth/change-password` | Change password (requires auth) |
| DELETE | `/auth/delete-account` | Delete account (requires auth) |
| POST | `/auth/send-otp` | Send OTP to email for password reset |
| POST | `/auth/verify-otp` | Verify the OTP |
| POST | `/auth/reset-password` | Reset password after OTP verification |

### User (`/user`)

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/user/profile` | Get the authenticated user's profile |
| GET | `/user/:id` | Get a single user by ID |
| PATCH | `/user/edit-profile` | Edit profile (requires auth, supports image upload) |
| GET | `/user/` | List users (requires auth) |

### Chat (`/chat`)

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/chat/` | Get chats for the authenticated user |
| DELETE | `/chat/:chatId` | Delete a chat |

### Conversation (`/conversation`)

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/conversation/:chatId` | Get conversation messages for a chat |
| DELETE | `/conversation/:chatId` | Delete a conversation |

All protected routes expect a JWT (via cookie or header, depending on `checkToken` middleware) issued from `/auth/sign-in`.

## Real-Time Events (Socket.IO)

| Event | Direction | Description |
| --- | --- | --- |
| `request-chat` | client → server | Creates a new chat between participants and notifies them |
| `send-message` | client → server | Sends a message, updates the chat's last message, and broadcasts it |
| `receive-message::<userId>` | server → client | Emitted to a participant when a new message arrives |
| `update-chatlist::<userId>` | server → client | Emitted to refresh a participant's chat list |
| `user-notification::<userId>` | server → client | Emitted when a user receives a new chat notification |

## License

ISC
