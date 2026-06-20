# CI4 WebSocket Chat — Setup Guide

## File structure to copy into your CI4 project

```
your-ci4-project/
├── server/
│   └── ws_server.php          ← WebSocket server (run separately)
├── app/
│   ├── Controllers/
│   │   └── Chat.php
│   ├── Models/
│   │   └── MessageModel.php
│   └── Views/
│       └── chat/
│           ├── index.php      ← Chat room UI
│           └── login.php      ← Login page
├── supervisor.conf            ← Production process manager
├── nginx.conf                 ← Production web server config
└── database.sql               ← Run this once in MySQL
```

---

## Step 1 — Install Ratchet

```bash
cd /your/ci4/project
composer require cboden/ratchet
```

---

## Step 2 — Create the database table

```bash
mysql -u root -p your_database < database.sql
```

---

## Step 3 — Set DB credentials

Option A: They are read automatically from your CI4 `.env` file if it has:
```
database.default.hostname = localhost
database.default.database = your_db
database.default.username = your_user
database.default.password = your_pass
```

Option B: Edit `server/ws_server.php` lines 38–41 directly.

---

## Step 4 — Add routes to app/Config/Routes.php

Copy the lines from `app/Config/Routes.php` into your existing Routes.php.

---

## Step 5 — Start the WebSocket server (development)

```bash
php server/ws_server.php
```

Keep this terminal open. You should see:
```
✓ Database connected
✓ ChatServer ready
  Listening : ws://0.0.0.0:8080
```

---

## Step 6 — Run CI4 (development)

In a SECOND terminal:
```bash
cd /your/ci4/project
php spark serve
```

---

## Step 7 — Open the chat

Visit: http://localhost:8080 (or your CI4 dev URL)
Go to: /chat/login → enter a name → start chatting

Open in two browser tabs to test real-time messages.

---

## Production deployment

### 1. Keep ws_server.php alive with Supervisor
```bash
sudo apt install supervisor
sudo cp supervisor.conf /etc/supervisor/conf.d/chat-ws.conf
# Edit the path inside chat-ws.conf to match your server
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start chat-ws
sudo supervisorctl status chat-ws    # should show RUNNING
```

### 2. Configure Nginx
```bash
sudo cp nginx.conf /etc/nginx/sites-available/chat
# Edit yourdomain.com and paths inside the file
sudo ln -s /etc/nginx/sites-available/chat /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 3. Update WS_URL in the view

Open `app/Views/chat/index.php`, find this line:
```js
const WS_URL = `ws://${location.hostname}:8080`;
```
Change it to:
```js
const WS_URL = 'wss://yourdomain.com/ws';
```

### 4. SSL (HTTPS/WSS)
```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
```
This auto-configures SSL. WSS (secure WebSocket) works through Nginx proxy.

---

## How it works

```
Browser ←──── WebSocket (ws://...) ────→ ws_server.php (port 8080)
                                                │
                                           MySQL DB
                                                │
CI4 app ←──── HTTP (port 80/443) ───→ Apache/Nginx
```

1. Browser opens a persistent WebSocket connection to port 8080
2. Browser sends `{"type":"auth","username":"john"}`
3. Server confirms with `{"type":"auth_ok"}`
4. User types a message → browser sends `{"type":"message","message":"hello"}`
5. Server saves to DB → broadcasts to ALL connected clients instantly
6. All browsers receive the message without any polling
