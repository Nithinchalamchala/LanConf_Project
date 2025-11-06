# LANConf — Private LAN Video Conferencing

**LANConf** is a secure, private LAN-based video conferencing application with real-time chat, file sharing, screen sharing, and an admin dashboard for monitoring active users, bandwidth, messages, and files.

---

## Features

### User Features
- Join a room using your name and room number.
- Real-time video and audio streaming between participants.
- Mute/unmute microphone and camera.
- Screen sharing with participants.
- Send and receive chat messages in real-time.
- Send and receive files within the room.
- View number of active participants and current screen sharer.

### Admin Dashboard
- Monitor all active rooms and participants.
- View the number of messages and files exchanged in each room.
- Real-time aggregate bandwidth usage per room.
- Remove (kick) participants from any room.
- Fully responsive and visually styled using Tailwind CSS.

---

## Tech Stack

- **Frontend:** HTML, CSS, TailwindCSS, JavaScript
- **Backend:** Node.js, Express.js, HTTPS server
- **Real-Time Communication:** Socket.IO
- **Security:** HTTPS with self-signed certificates
- **Dashboard:** TailwindCSS, JavaScript, Socket.IO (admin namespace)
- **File Sharing:** Base64 encoded files via Socket.IO

---

## Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/lanconf.git
cd lanconf


Start the server

node server.js

Access the application

Conference client: https://<local-ip>:3000/
Admin dashboard: https://<local-ip>:3000/dashboard/
Replace <local-ip> with your machine's LAN IP (shown in the server console).

Directory Structure :

lanconf/
├─ public/             # Frontend files for conference client
│  ├─ index.html
│  ├─ style.css
│  └─ script.js
├─ dashboard/          # Admin dashboard files
│  ├─ index.html
│  ├─ style.css
│  └─ script.js
├─ server.key          # SSL key
├─ server.cert         # SSL certificate
├─ server.js           # Node.js server
├─ package.json
└─ README.md

