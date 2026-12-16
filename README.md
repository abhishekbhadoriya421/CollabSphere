# CollabSphere

CollabSphere is a real-time chat app for teams. People create an organisation, add members, and talk in channels or direct messages.

- Messages, emoji reactions and deletes appear live for everyone in the channel.
- Organisations have three roles: Admin, Member and Guest. Only an Admin can add people.
- Login uses a short access token plus a longer refresh token in a cookie that scripts cannot read.
- Live connections and saved data run as separate services.

## Tech used

| Part | Built with |
|---|---|
| Frontend | React 19, TypeScript, Redux Toolkit, Tailwind CSS 4, Vite |
| API gateway | Node.js, TypeScript, Express, Sequelize, Mongoose |
| Socket gateway | Node.js, TypeScript, Socket.io |
| Users, organisations, channels | MySQL |
| Messages and reactions | MongoDB |
| Online users and login cache | Redis |
| Login | JWT, bcrypt |

## How it works

```mermaid
flowchart LR
  A[React app] -->|REST /api| B[API gateway :8080]
  A <-->|Socket.io| C[Socket gateway :4000]
  C -->|save over HTTP| B
  B --> D[(MySQL)]
  B --> E[(MongoDB)]
  B --> F[(Redis)]
  C --> F
```

### Login

1. The API checks the password against its bcrypt hash.
2. It returns an access token that lasts 5 minutes and sets a `refreshToken` cookie that lasts 7 days.
3. The React app sends the access token with each API call. `POST /api/auth/refresh` gives it a new one.

### Sending a message

1. The browser connects to the socket gateway. The gateway reads the `refreshToken` cookie, checks it, and records the user as online in Redis.
2. Opening a chat sends `join_channel`.
3. `send_message` goes straight to the other people in the channel as `receive_message`, so they see it at once.
4. The socket gateway then posts the message to the API gateway, which saves it in MongoDB.
5. Everyone gets `message_saved` with the real message ID. It replaces the temporary ID that the sender's browser made.

Reactions and deletes work the same way: show first, then save.

CollabSphere does not use an AI model.

## Set up on a laptop

You need Node.js 20 or newer, MySQL 8, MongoDB and Redis.

### 1. Get the code

```bash
git clone https://github.com/abhishekbhadoriya421/CollabSphere.git
cd CollabSphere
npm install
cd shared-services && npm install
cd ../services/api-gateway && npm install
cd ../socket-gateway && npm install
cd ../../collabsphere-frontend && npm install
cd ..
```

### 2. Create the MySQL tables

Run this SQL. Use these tables rather than `PostgreSQLTables.sql`, which is an older draft.

<details>
<summary>Show the SQL</summary>

```sql
CREATE DATABASE collabsphere;
USE collabsphere;

CREATE TABLE users (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  email VARCHAR(255) NOT NULL UNIQUE,
  username VARCHAR(255) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  gender ENUM('MALE','FEMALE','OTHERS'),
  profile_photo TEXT,
  refresh_token TEXT,
  created_at DATETIME,
  updated_at DATETIME
);
CREATE TABLE organizations (
  id INT PRIMARY KEY AUTO_INCREMENT,
  code VARCHAR(255) NOT NULL UNIQUE,
  name VARCHAR(255) NOT NULL,
  description VARCHAR(255),
  created_by INT,
  updated_by INT,
  created_at DATETIME,
  updated_at DATETIME
);
CREATE TABLE memberships (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  organization_id INT NOT NULL,
  role ENUM('Admin','Guest','Member') NOT NULL,
  created_by INT,
  updated_by INT,
  created_at DATETIME,
  updated_at DATETIME
);
CREATE TABLE channels (
  id INT PRIMARY KEY AUTO_INCREMENT,
  org_id INT NOT NULL,
  name VARCHAR(255) NOT NULL,
  type ENUM('channel','dm','group') NOT NULL,
  created_by INT,
  created_at DATETIME,
  updated_at DATETIME
);
CREATE TABLE channel_members (
  id INT PRIMARY KEY AUTO_INCREMENT,
  channel_id INT NOT NULL,
  user_id INT NOT NULL,
  joined_at DATETIME,
  created_at DATETIME,
  updated_at DATETIME
);
CREATE TABLE activity_item (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  icon_class VARCHAR(255),
  content VARCHAR(255),
  is_active ENUM('ACTIVE','IN-ACTIVE') NOT NULL,
  created_at DATETIME,
  updated_at DATETIME
);
```

</details>

The side menu reads its items from `activity_item`. `icon_class` is a Font Awesome class:

```sql
INSERT INTO activity_item (icon_class, content, is_active) VALUES ('fas fa-comments', 'Chat', 'ACTIVE');
```

MongoDB creates its collection by itself.

### 3. Add the settings

Create a file named `.env` in the main `CollabSphere` folder:

```env
PORT=8080
SOCKET_PORT=4000
FRONTEND_URL=http://localhost:5173
SOCKET_URL=http://localhost:4000
SOCKET_CROS_ORIGIN=http://localhost:5173

JWT_SECRET=<long random text>
JWT_REFRESH_SECRET=<different long random text>

DB_PROD_HOST=localhost
DB_PROD_NAME=collabsphere
DB_PROD_USER=<mysql user>
DB_PROD_PASS=<mysql password>
MONGO_URI_PROD=mongodb://localhost:27017/collabsphere
REDIS_URI=redis://localhost:6379
NODE_ENVIRONMENT=DEVELOPMENT
```

Keep the names exactly as shown, including `SOCKET_CROS_ORIGIN`. MySQL must be on port 3306, and the app expects ports 8080 and 4000.

### 4. Check the API route

In `services/api-gateway/src/index.ts`, the route line must be:

```ts
app.use('/api', router);
```

If a logging function sits between `'/api'` and `router`, remove it. It does not call `next()`, so every API request would wait forever.

### 5. Start it

Use three terminals:

```bash
cd services/api-gateway && npm run dev
cd services/socket-gateway && npm run dev
cd collabsphere-frontend && npm run dev
```

Open http://localhost:5173/auth/site/create, make an account and log in. Create an organisation, then add a second account to it by email.

## Open it on a phone

The phone and the laptop must be on the same Wi-Fi. Replace `<laptop-ip>` with the address shown by `ipconfig` (Windows) or `ip addr` (Linux).

1. In `.env`, set `FRONTEND_URL` and `SOCKET_CROS_ORIGIN` to `http://<laptop-ip>:5173`.
2. In `collabsphere-frontend/src/utils/socket.ts`, change `http://localhost:4000` to `http://<laptop-ip>:4000`.
3. Restart both gateways, and start the frontend with `npx vite --host`.
4. On the phone, open `http://<laptop-ip>:5173`. If it does not load, allow Node.js through the laptop's firewall.

After this change, use the same address on the laptop too.

## Main API routes

| Route | What it does |
|---|---|
| `POST /api/auth/register`, `/login`, `/refresh`, `/logout` | Accounts and tokens |
| `POST /api/organization/create-ou`, `/add-user`, `/update-ou` | Organisations and members |
| `GET /api/user/search-user` | Finds people to message |
| `GET /api/channel/get-dm-channel/:target_user_id` | Opens or creates a direct message |
| `POST /api/channel/get-user-channel` | Lists a user's channels |
| `GET /api/chat/message/:channelId` | The latest 20 messages |
| `GET /api/chat/get-message-offset` | Older messages, 20 at a time |

| Socket event | Direction |
|---|---|
| `join_channel`, `send_message`, `send_user_reaction`, `send_delete_message` | Browser to server |
| `receive_message`, `message_saved`, `receive_user_reaction`, `receive_delete_message`, `user_joined` | Server to browser |

## Folders

```text
collabsphere-frontend/      React app
services/api-gateway/       REST API, login, MySQL and MongoDB
services/socket-gateway/    live chat
services/message-service/   placeholder for moving messages out of the API
services/upload-service/    placeholder for file uploads
shared-services/            Redis connection used by both gateways
docker-compose.yml          containers for a Linux server
```

## Docker

`docker-compose.yml` is for a Linux server and reads its settings from `/home/ubuntu/app-secrets/.env`. For now, use the steps above to run the chat: the socket gateway and the frontend still have `localhost` addresses in the code, and those do not work between containers.
