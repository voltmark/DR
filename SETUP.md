# DogeRAT Server — Setup Guide

## Prerequisites

- [Node.js](https://nodejs.org/) v16.13.2 or higher
- A Telegram bot token (create via [@BotFather](https://t.me/BotFather))
- Your Telegram chat ID (use [@userinfobot](https://t.me/userinfobot))

## Installation

```bash
npm install
```

## Configuration

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and fill in your values:
   ```env
   BOT_TOKEN=123456:ABC-DEF...       # Your Telegram bot token
   BOT_CHAT_ID=987654321             # Your Telegram chat ID
   API_KEY=some_random_secret_key    # Auth key for HTTP endpoints & WebSocket
   ```

3. Generate a strong API key:
   ```bash
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```

## Running

```bash
node index.js
```

The server will start on port 8999 (or the `PORT` value in `.env`).

## HTTPS/WSS (Optional)

1. Generate self-signed certificates (for testing):
   ```bash
   mkdir certs
   openssl req -x509 -newkey rsa:4096 -keyout certs/key.pem -out certs/cert.pem -days 365 -nodes -subj "/CN=localhost"
   ```

2. Update `.env`:
   ```env
   USE_HTTPS=true
   SSL_KEY_PATH=./certs/key.pem
   SSL_CERT_PATH=./certs/cert.pem
   ```

3. Restart the server. It will now run on HTTPS/WSS.

## Android Client

The Android APK must be configured with:
- Your server's public URL (e.g. `https://your-domain.com`)
- The same `API_KEY` value (sent as `x-api-key` header in HTTP requests and WebSocket upgrade)

## Security Notes

- **Never commit your `.env` file** (it's in `.gitignore`)
- **Never share your bot token** — anyone with it can hijack your bot
- **Only use on devices you own** for authorized security research
- All sensitive HTTP endpoints require the `x-api-key` header
- WebSocket connections also require the `x-api-key` header during handshake
