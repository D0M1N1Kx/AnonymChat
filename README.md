<div align="center">
  <img src="apps-ui/mobile-app/anonym_chat/assets/logo.png" alt="AnonymChat Logo" width="140" />
  <h1>AnonymChat</h1>
  <p><strong>Create a private room, share the code, and chat anonymously — no accounts required.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Backend-NestJS%2011-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS 11" />
    <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/ORM-TypeORM-FE0803?style=flat-square" alt="TypeORM" />
    <img src="https://img.shields.io/badge/Mobile-Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
    <img src="https://img.shields.io/badge/Language-TypeScript%20%7C%20Dart-3178C6?style=flat-square" alt="TypeScript & Dart" />
  </p>
</div>

---

## Overview

**AnonymChat** is a full-stack anonymous chat application consisting of a **NestJS + PostgreSQL backend API** and a **Flutter mobile client**.

There are no sign-ups, emails, or user profiles. Anyone can:

1. **Create a room** with a display name, room name, and password (minimum 6 characters).
2. **Copy the room code** (a generated UUID) with a single tap from the chat screen's top bar.
3. **Share the code & password** with others so they can join the room.
4. **Chat anonymously** with automatic message updates (polling every 3 seconds).

> **Note:** The current mobile UI uses Hungarian labels (`Főoldal`, `Létrehozás`, `Csatlakozás`) with an English welcome header (`Welcome — Secure Anonymous Chat`).

---

## UI Preview

<div align="center">
  <img src="apps-ui/mobile-app/anonym_chat/lib/design/full_app.png" alt="AnonymChat UI Design" width="85%" />
</div>

The mobile app uses a dark slate theme (`AppColors` in [`app_colors.dart`](apps-ui/mobile-app/anonym_chat/lib/theme/app_colors.dart)):

| Token | Color | Usage |
| :--- | :--- | :--- |
| `appBar` | `#1a1f2e` | App bar & status bar |
| `background` | `#232c3e` | Screen background |
| `blueBtn` / `title` | `#00d4ff` | Create button, titles, input focus, send icon |
| `greenBtn` | `#2ecc71` | Join button & join screen accent |
| `messageSelf` | `rgba(0, 213, 255, 0.59)` | Own message bubbles (right-aligned) |
| `messageOther` | `#3a4558` | Other participants' bubbles (left-aligned) |

---

## Project Structure

```text
AnonymChat/
├── api/                                # NestJS 11 REST API + TypeORM + PostgreSQL
│   ├── src/
│   │   ├── main.ts                     # App bootstrap, CORS, global ValidationPipe, port 3002
│   │   ├── app.module.ts               # TypeORM PostgreSQL config & ChatModule registration
│   │   ├── entities/
│   │   │   ├── chat.entity.ts          # `chats` table entity (UUID PK, hashed password)
│   │   │   └── message.entity.ts       # `messages` table entity (FK -> chats, CASCADE)
│   │   └── chat/
│   │       ├── chat.module.ts          # Feature module
│   │       ├── chat.controller.ts      # /chats endpoints
│   │       ├── chat.service.ts         # Business logic & bcrypt hashing/comparison
│   │       └── dto/
│   │           ├── createChat.dto.ts
│   │           ├── joinChat.dto.ts
│   │           ├── sendMessage.dto.ts
│   │           └── getMessages.dto.ts
│   ├── test/                           # Jest E2E test setup
│   └── package.json
└── apps-ui/
    ├── mobile-app/
    │   └── anonym_chat/                # Flutter mobile app (Dart ^3.9.2)
    │       ├── assets/logo.png         # App icon & branding
    │       ├── lib/
    │       │   ├── main.dart           # Entry point & system UI overlay styling
    │       │   ├── models/             # Chat & Message data models
    │       │   ├── pages/              # HomePage, HostPage, JoinPage, ChatPage
    │       │   ├── services/           # ChatService (HTTP client)
    │       │   ├── theme/              # AppColors palette
    │       │   ├── widgets/            # MessageItem bubble widget
    │       │   └── design/             # UI design mockups
    │       └── pubspec.yaml
    └── web-app/                        # Placeholder (not yet implemented)
```

---

## Architecture

```mermaid
flowchart LR
    A["Flutter Mobile App<br/>(anonym_chat)"] -->|"HTTPS REST JSON<br/>(POST /chats/*)"| B["NestJS API<br/>(api, port 3002)"]
    B -->|"TypeORM"| C[("PostgreSQL<br/>(anonymchat DB)")]
    B -->|"bcrypt (cost 10)"| B
    A -.->|"Every 3s polling<br/>POST /chats/messages"| B
```

---

## Technical Documentation

### Backend API (`api/`)

- **Framework:** NestJS `^11.0.1` with Express (`@nestjs/platform-express`)
- **Database:** PostgreSQL (`pg ^8.20.0`) via TypeORM `^0.3.28` (`@nestjs/typeorm ^11.0.0`)
- **Validation:** Global `ValidationPipe` using `class-validator` and `class-transformer`
- **Password Hashing:** `bcrypt ^6.0.0` (salt rounds: `10`)
- **Server Port:** `process.env.PORT ?? 3002`
- **CORS:** Enabled with `origin: '*'` (development setting)

#### Database Schema

Defined in [`chat.entity.ts`](api/src/entities/chat.entity.ts) and [`message.entity.ts`](api/src/entities/message.entity.ts). Deleting a chat cascades to all of its messages (`onDelete: 'CASCADE'`).

```mermaid
erDiagram
    CHATS ||--o{ MESSAGES : contains
    CHATS {
        uuid id PK "PrimaryGeneratedColumn('uuid')"
        string name
        string password "bcrypt hash"
        string ownerName
        timestamp createdAt
    }
    MESSAGES {
        int id PK "PrimaryGeneratedColumn('increment')"
        string content
        string senderName
        timestamp createdAt
        uuid chatId FK "CASCADE delete"
    }
```

#### REST Endpoints

Base path: `/chats` (controller: [`chat.controller.ts`](api/src/chat/chat.controller.ts))

All endpoints use `POST` and return HTTP `201 Created` on success. Request bodies are validated against their DTOs by the global `ValidationPipe`.

##### 1. Create a Room — `POST /chats`

Creates a new chat room, hashes the password with `bcrypt`, and returns the generated UUID room code.

- **DTO:** `CreateChatDto` — `name` (non-empty string), `password` (string, min length 6), `ownerName` (non-empty string)

```json
// Request
{
  "name": "Secret Room",
  "password": "mypassword",
  "ownerName": "Alex"
}

// Response (201)
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Secret Room",
  "ownerName": "Alex"
}
```

##### 2. Join / Verify a Room — `POST /chats/join`

Checks whether the room exists and the supplied password matches the stored hash.

- **DTO:** `JoinChatDto` — `code` (UUID), `password` (string, min length 6)

```json
// Request
{
  "code": "550e8400-e29b-41d4-a716-446655440000",
  "password": "mypassword"
}

// Response (201) — valid credentials
{
  "approved": true,
  "chatName": "Secret Room"
}

// Response (201) — invalid room or wrong password
{
  "approved": false,
  "chatName": null
}
```

##### 3. Send a Message — `POST /chats/message`

Stores a new message in the specified chat room.

- **DTO:** `SendMessageDto` — `code` (UUID), `senderName` (non-empty string), `content` (non-empty string)
- **Errors:** `404 Not Found` if the room does not exist.

```json
// Request
{
  "code": "550e8400-e29b-41d4-a716-446655440000",
  "senderName": "Alex",
  "content": "Hello!"
}

// Response (201)
{
  "content": "Hello!",
  "senderName": "Alex"
}
```

##### 4. Get Messages — `POST /chats/messages`

Verifies the room password and returns all messages in the room ordered chronologically (`createdAt ASC`).

- **DTO:** `GetMessagesDto` — `code` (UUID), `password` (non-empty string, min length 6)
- **Errors:** `404 Not Found` if the room does not exist; `401 Unauthorized` if the password does not match.

```json
// Request
{
  "code": "550e8400-e29b-41d4-a716-446655440000",
  "password": "mypassword"
}

// Response (201)
[
  {
    "id": 1,
    "content": "Hello!",
    "senderName": "Alex",
    "createdAt": "2026-01-01T12:00:00.000Z"
  }
]
```

---

### Mobile App (`apps-ui/mobile-app/anonym_chat/`)

- **SDK:** Dart `^3.9.2`, Flutter (Material Design)
- **Dependencies:** `http: ^1.6.0`
- **Dev Dependencies:** `flutter_lints: ^5.0.0`, `flutter_launcher_icons: ^0.14.4` (generates Android & iOS icons from `assets/logo.png`)

#### Screens & Flow

| Screen | File | Responsibility |
| :--- | :--- | :--- |
| `HomePage` | [`home_page.dart`](apps-ui/mobile-app/anonym_chat/lib/pages/home_page.dart) | Landing page with navigation to **HostPage** or **JoinPage**. |
| `HostPage` | [`host_page.dart`](apps-ui/mobile-app/anonym_chat/lib/pages/host_page.dart) | Collects display name, room name, and password. Calls `ChatService.createChat` and opens `ChatPage`. |
| `JoinPage` | [`join_page.dart`](apps-ui/mobile-app/anonym_chat/lib/pages/join_page.dart) | Collects display name, room UUID code, and password. Calls `ChatService.joinChat` and opens `ChatPage` when `approved == true`. |
| `ChatPage` | [`chat_page.dart`](apps-ui/mobile-app/anonym_chat/lib/pages/chat_page.dart) | Lists messages via `MessageItem`, auto-scrolls to the bottom, copies the room UUID code to clipboard, and polls `getMessages` every 3 seconds via `Timer.periodic`. |

#### API Client

[`ChatService`](apps-ui/mobile-app/anonym_chat/lib/services/chat_service.dart) currently points to:

```dart
final String baseUrl = 'https://anonymchatapi.zenithfactory.dev/chats';
```

Message ownership (`isMyMessage`) is determined client-side by comparing `message.senderName == widget.senderName`.

---

## Getting Started

### Prerequisites

- **Node.js** & **npm**
- **PostgreSQL** (running locally on port `5432` with a database named `anonymchat`)
- **Flutter SDK** (Dart `^3.9.2`)

### 1. Run the Backend (`api/`)

```bash
cd api
npm install
npm run start:dev
```

The API starts on `http://localhost:3002` (or `process.env.PORT` if set).

> Update the PostgreSQL connection settings in [`api/src/app.module.ts`](api/src/app.module.ts) to match your local database before running.

#### Useful Backend Scripts

| Command | Description |
| :--- | :--- |
| `npm run start:dev` | Start in watch mode |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm run start:prod` | Run compiled build (`node dist/main`) |
| `npm run lint` | Run ESLint with `--fix` |
| `npm run format` | Format source & test files with Prettier |
| `npm run test` | Run unit tests (Jest) |
| `npm run test:e2e` | Run end-to-end tests |

### 2. Run the Mobile App (`apps-ui/mobile-app/anonym_chat/`)

```bash
cd apps-ui/mobile-app/anonym_chat
flutter pub get
flutter run
```

To point the mobile app at your local backend instead of the hosted URL, edit `baseUrl` in [`lib/services/chat_service.dart`](apps-ui/mobile-app/anonym_chat/lib/services/chat_service.dart):

- **Android emulator:** `http://10.0.2.2:3002/chats`
- **iOS simulator / desktop / web:** `http://localhost:3002/chats`

---

## Known Limitations & Roadmap

A few things to keep in mind from the current codebase:

- **Hardcoded DB config & auto-sync:** [`api/src/app.module.ts`](api/src/app.module.ts) currently hardcodes PostgreSQL credentials and sets `synchronize: true`. Move credentials to environment variables and use migrations with `synchronize: false` for production.
- **Unauthenticated message sending:** `ChatService.sendMessage` in [`api/src/chat/chat.service.ts`](api/src/chat/chat.service.ts) checks that the chat exists but does **not** verify `password` (even though the mobile client sends it). Add `password` to `SendMessageDto` and verify it with `bcrypt.compare`.
- **Open CORS:** `origin: '*'` is enabled in [`api/src/main.ts`](api/src/main.ts) for development. Restrict it to trusted origins in production.
- **Polling vs. real-time:** Messages are fetched via 3-second HTTP polling. Migrating to WebSockets (e.g., Socket.IO via `@nestjs/websockets`) would reduce latency and server load.
- **Sender identity:** `isMyMessage` compares `senderName` strings, so two participants using the same display name will see each other's messages aligned as their own.
- **Web app:** `apps-ui/web-app/` is currently a placeholder and not yet implemented.
