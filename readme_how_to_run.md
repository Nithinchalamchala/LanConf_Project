# LANConf: How to Run

This guide provides the necessary steps to run the **LANConf video conferencing project** on your local machine.

*(This guide assumes you have already cloned the repository and installed dependencies with `npm install`.)*

---

## 1. Node installation

Verify nodejs and npm if not installed.
command to check node installed or not:
```bash
node -v
```
If node js not installed first install Nodejs.
Linux command to install Node and npm:
```bash
sudo apt update
sudo apt install -y nodejs npm
```
mac command to install Node and npm:
```bash
brew update
brew install node

```
windows command to install Node and npm:
```bash
winget install OpenJS.NodeJS.LTS

```
Verify nodejs and npm again.
```bash
node -v
```

---



## 2. Run the Server

Start the Node.js server:

```bash
node server.js
```

You should see a confirmation in your terminal:

```
✅ Secure signaling server running at: https://[your-ip]:3000
📊 Dashboard available at: https://[your-ip]:3000/dashboard/
```

---

## 3. Access the Application

### Bypass Security Warning

Your browser will show a security warning because the certificate is **self-signed**.  
You must bypass this.

- **On any Browser:** Click **“Advanced”**, then click **“Proceed to localhost (unsafe)”**.

---

### Open the Apps

Use these URLs in your browser:

- **Client App:** (https://[serevr-ip]:3000)  
- **Admin Dashboard:** (https://[server-ip]:3000/dashboard)

---

 You’re all set! LANConf should now be running securely on your local machine.
