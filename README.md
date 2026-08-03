<div align="center">

# Blink

### Real-time one-to-one messaging with live presence and media sharing

A full-stack MERN chat application that combines persistent conversations, Socket.IO events, cookie-based authentication, Cloudinary media uploads, and a customizable React interface.

<p>
  <a href="https://blink-chat-api.onrender.com"><strong>Hosted Demo</strong></a>
  ·
  <a href="https://github.com/akash4550/Blink-Chat-App/issues">Report an Issue</a>
  ·
  <a href="#getting-started">Run Locally</a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 18" />
  <img src="https://img.shields.io/badge/Express-4-20232A?style=flat-square&logo=express&logoColor=white" alt="Express 4" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-20232A?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB with Mongoose" />
  <img src="https://img.shields.io/badge/Socket.IO-4-20232A?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO 4" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-20232A?style=flat-square" alt="MIT License" />
  </a>
</p>

</div>

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/cdc85643-a4ac-43be-a817-f33a03efa580"
    alt="Blink real-time messaging workspace"
    width="920"
  />
</p>

> **Project status:** Blink is a functional portfolio application and hosted demonstration. Review the [current limitations](#current-limitations) before adapting it for production use.

---

## Overview

Blink provides a browser-based space for registered users to discover other accounts, view live presence, exchange text messages, and share image or video attachments.

The application uses a React and Vite client, an Express API, MongoDB for persistent user and message data, Socket.IO for live delivery and presence, and Cloudinary for uploaded media.

## Product Preview

<table>
  <tr>
    <td width="50%">
      <img
        src="https://github.com/user-attachments/assets/cdc85643-a4ac-43be-a817-f33a03efa580"
        alt="Blink messaging interface"
      />
      <p align="center"><strong>Messaging Workspace</strong></p>
    </td>
    <td width="50%">
      <img
        src="https://github.com/user-attachments/assets/703f29da-25fa-4bde-a82f-f4a621415590"
        alt="Blink application interface"
      />
      <p align="center"><strong>Application Experience</strong></p>
    </td>
  </tr>
</table>

## What Blink Demonstrates

- A complete React-to-Express authentication and messaging flow
- Persistent one-to-one conversations stored in MongoDB
- Targeted real-time message delivery using Socket.IO
- Live online-user presence with client-side filtering
- Image and video uploads through Cloudinary
- HTTP-only cookie handling for JWT sessions
- Separate Zustand stores for authentication, socket state, and chat state
- Same-origin production deployment, with Express serving the Vite build

## Features

### Messaging

- Send and receive one-to-one text messages
- Receive new messages without refreshing the page
- Load previous conversations from MongoDB
- Automatically scroll to the latest message
- Preview image and video attachments before sending
- Open shared media in a separate browser tab

### Presence and Contacts

- Display all registered users except the signed-in account
- Track connected users through Socket.IO
- Show online and offline indicators
- Filter the contact list to online users only

### Authentication and Profiles

- Create an account with name, email, and password
- Sign in and sign out using JWT-based sessions
- Store the session token in an HTTP-only cookie
- Protect message and profile API routes
- Upload and update a profile picture

### Interface

- Responsive React single-page application
- Protected navigation for chat and profile routes
- Loading skeletons and toast feedback
- Multiple DaisyUI themes with local persistence
- Theme preview before selection

## Engineering Highlights

### Targeted Socket.IO Delivery

The server keeps an in-memory map between user IDs and active socket IDs. After a message is persisted, the server emits `newMessage` only to the connected receiver instead of broadcasting the message to every client.

### Persistent Conversations

Messages store sender and receiver references, text, optional media URLs, and timestamps. Conversation history is retrieved using both directions of the sender–receiver relationship.

### Cookie-Based Authentication

The API signs a seven-day JWT and stores it in an HTTP-only cookie. Protected REST routes verify the cookie, load the user without the password field, and attach that user to the request.

### Same-Origin Production Build

The repository root builds the Vite frontend and starts the Express server. In production, Express serves the compiled frontend and the browser uses relative `/api` and Socket.IO URLs.

### Focused Client State

Zustand separates authentication and socket state from chat state. This keeps login, presence, selected contacts, messages, and subscriptions in focused stores rather than one large global state object.

## Technology Stack

| Layer | Technologies | Purpose |
|---|---|---|
| Frontend | React 18, Vite, React Router | Single-page interface and navigation |
| State | Zustand | Authentication, socket, theme, and chat state |
| Styling | Tailwind CSS, DaisyUI | Responsive components and themes |
| API | Node.js, Express | Authentication, profiles, users, and messages |
| Real time | Socket.IO | Presence updates and live message delivery |
| Database | MongoDB, Mongoose | Persistent users and messages |
| Authentication | JSON Web Token, bcryptjs, cookies | Sessions and password hashing |
| Media | Cloudinary | Profile pictures, images, and videos |
| Client requests | Axios | Credential-aware REST requests |
| Deployment model | Express static hosting, Render | Single-origin production application |

## Architecture

```mermaid
flowchart LR
    U[Browser User] --> UI[React + Vite Client]
    UI -->|REST with credentials| API[Express API]
    UI <-->|Socket.IO| RT[Socket.IO Server]

    API --> AUTH[JWT Cookie Middleware]
    AUTH --> USERS[(MongoDB Users)]
    API --> MSG[(MongoDB Messages)]
    API --> MEDIA[Cloudinary]

    RT --> PRESENCE[In-Memory User–Socket Map]
    API -->|Emit to receiver socket| RT
```

### Request Flow

1. A user signs up or logs in through the Express API.
2. The server hashes or verifies the password and writes a JWT to an HTTP-only cookie.
3. The React client checks the session and opens a Socket.IO connection.
4. The client loads available users and the selected conversation through protected REST routes.
5. A sent message is optionally uploaded to Cloudinary, saved in MongoDB, and emitted to the receiver when connected.
6. The receiver’s Zustand store appends the incoming message to the active conversation.

## Repository Structure

```text
Blink-Chat-App/
├── backend/
│   ├── src/
│   │   ├── controllers/        # Authentication and message handlers
│   │   ├── lib/                # MongoDB, Cloudinary, JWT, and Socket.IO setup
│   │   ├── middleware/         # Protected-route authentication
│   │   ├── models/             # Mongoose user and message schemas
│   │   ├── routes/             # REST endpoint definitions
│   │   └── index.js            # Express and production static hosting
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/         # Chat, sidebar, navigation, and loading UI
│   │   ├── pages/              # Home, authentication, profile, and settings
│   │   ├── store/              # Zustand state stores
│   │   ├── lib/                # Axios and display utilities
│   │   └── App.jsx             # Routes and session initialization
│   └── package.json
├── LICENSE
├── package.json                # Production build and start scripts
└── README.md
```

## Data Model

### User

| Field | Purpose |
|---|---|
| `_id` | MongoDB user identifier |
| `fullName` | Display name |
| `email` | Unique login identifier |
| `password` | bcrypt password hash |
| `profilePic` | Optional Cloudinary URL |
| `createdAt`, `updatedAt` | Account timestamps |

### Message

| Field | Purpose |
|---|---|
| `_id` | MongoDB message identifier |
| `senderId` | Reference to the sender |
| `receiverId` | Reference to the receiver |
| `text` | Optional message text |
| `image` | Optional Cloudinary image URL |
| `video` | Optional Cloudinary video URL |
| `createdAt`, `updatedAt` | Message timestamps |

## API Overview

All protected routes require the JWT cookie created during sign-up or login.

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| `POST` | `/api/auth/signup` | Create an account and session | Public |
| `POST` | `/api/auth/login` | Authenticate and create a session | Public |
| `POST` | `/api/auth/logout` | Clear the session cookie | Public |
| `GET` | `/api/auth/check` | Return the authenticated user | Authenticated |
| `PUT` | `/api/auth/update-profile` | Upload a new profile picture | Authenticated |
| `GET` | `/api/messages/users` | List other registered users | Authenticated |
| `GET` | `/api/messages/:id` | Load a one-to-one conversation | Authenticated |
| `POST` | `/api/messages/send/:id` | Persist and deliver a message | Authenticated |

## Getting Started

### Prerequisites

- Node.js and npm
- A MongoDB connection
- A Cloudinary account for profile pictures and media uploads

### 1. Clone the Repository

```bash
git clone https://github.com/akash4550/Blink-Chat-App.git
cd Blink-Chat-App
```

### 2. Install Dependencies

```bash
npm install --prefix backend
npm install --prefix frontend
```

### 3. Configure the Backend

Create `backend/.env` using the provided example:

```bash
cp backend/.env.example backend/.env
```

```env
PORT=5001
NODE_ENV=development

MONGODB_URI=mongodb://127.0.0.1:27017/blink_chat
JWT_SECRET=replace_with_a_long_random_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Never commit real environment values.

### 4. Start the Backend

```bash
npm run dev --prefix backend
```

### 5. Start the Frontend

Open a second terminal:

```bash
npm run dev --prefix frontend
```

Open `http://localhost:5173`.

The development frontend expects the API and Socket.IO server at `http://localhost:5001`.

## Production Build

Build the frontend from the repository root:

```bash
npm run build
```

Start the Express application:

```bash
npm start
```

For production, configure `NODE_ENV=production`, a platform-provided `PORT`, MongoDB, JWT, and Cloudinary environment variables.

## Available Commands

| Location | Command | Purpose |
|---|---|---|
| Root | `npm run build` | Install app dependencies and build the Vite frontend |
| Root | `npm start` | Start the backend production process |
| Backend | `npm run dev --prefix backend` | Start Express with Nodemon |
| Backend | `npm start --prefix backend` | Start Express with Node.js |
| Frontend | `npm run dev --prefix frontend` | Start the Vite development server |
| Frontend | `npm run build --prefix frontend` | Create the frontend production build |
| Frontend | `npm run lint --prefix frontend` | Run ESLint |
| Frontend | `npm run preview --prefix frontend` | Preview the frontend build |

## Authentication and Security

Blink currently implements:

- bcrypt password hashing
- JWT verification for protected REST endpoints
- HTTP-only session cookies
- `SameSite=Strict` cookies
- secure cookies outside development
- password omission from authentication checks and user listings

These controls reduce common risks, but the application should not be described as end-to-end encrypted or production-hardened.

## Current Limitations

- Messages are **not end-to-end encrypted**.
- Socket.IO currently trusts a client-supplied user ID during connection and needs authenticated socket middleware before production use.
- The profile update response should explicitly remove the stored password hash.
- API input validation, rate limiting, security headers, and centralized error handling are not yet implemented.
- Media is converted to base64 in the browser and accepted through a large request body; stronger server-side type and size controls are needed.
- Message history has no pagination, explicit sorting, read receipts, reactions, typing indicators, or delivery acknowledgements.
- Online presence uses process memory and is not shared across multiple server instances.
- Automated backend, frontend, and end-to-end tests are not currently included.
- The hosted demo URL should be re-verified before presenting it as continuously available.

## Roadmap

- [x] One-to-one text messaging
- [x] Persistent MongoDB conversations
- [x] Live Socket.IO delivery
- [x] Online and offline presence
- [x] Image and video sharing
- [x] Cookie-based JWT authentication
- [x] Profile-picture uploads
- [x] Persistent theme selection
- [ ] Authenticate Socket.IO connections
- [ ] Add request validation and API rate limiting
- [ ] Add message sorting, indexes, and cursor pagination
- [ ] Add typing indicators and read receipts
- [ ] Add automated API and component tests
- [ ] Add GitHub Actions for lint, test, and build checks
- [ ] Add a short product demo video or GIF

## License

This repository includes an MIT license. Review the copyright and project-attribution details in [`LICENSE`](./LICENSE) before redistributing the project.

## Author

**Akshay Lakwal**

- GitHub: [@akash4550](https://github.com/akash4550)
- LinkedIn: [Akshay Lakwal](https://www.linkedin.com/in/akshay-lakwal)

---

<div align="center">

Built with React, Express, MongoDB, Socket.IO, Zustand, and Cloudinary.

</div>
