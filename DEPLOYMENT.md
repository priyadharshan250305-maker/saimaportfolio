# Deployment Guide

This guide covers deploying the database-free portfolio application safely behind HTTPS in production.

## 1. Prerequisites

- Node.js 20+ (tested on Node.js v24.22.0)
- `npm`

## 2. Install Dependencies

```bash
npm ci --omit=dev
```

## 3. Configure Environment Variables

Copy `.env.example` to `.env` and generate a strong `CSRF_SECRET` (minimum 32 characters; 64 hex chars recommended):

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Example production `.env`:

```env
NODE_ENV=production
PORT=3000
HOST=127.0.0.1
CSRF_SECRET=<paste-64-char-random-hex-secret>
COOKIE_SECURE=true
TRUST_PROXY=true
FORCE_HTTPS=true
LOG_DIR=./logs
```

> **Note:** Startup intentionally fails in `NODE_ENV=production` if `CSRF_SECRET` is missing, shorter than 32 characters, or still uses the example placeholder.

## 4. Recommended HTTPS Deployment (Nginx Reverse Proxy + TLS)

Run the Node app bound to `127.0.0.1:3000` (using `pm2` or `systemd`) and terminate TLS at Nginx (e.g., with Let's Encrypt / Certbot):

```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.example;

    ssl_certificate /etc/letsencrypt/live/your-domain.example/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.example/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 5. Alternative: Direct Node.js HTTPS

If you terminate TLS directly in Node.js without a reverse proxy, set:

```env
TLS_ENABLED=true
TLS_KEY_PATH=/path/to/privkey.pem
TLS_CERT_PATH=/path/to/fullchain.pem
COOKIE_SECURE=true
```

## 6. Post-Deployment Verification Checklist

1. Verify `GET /api/health` returns `{"status":"ok","database":"none"}`.
2. Confirm `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, and `X-Frame-Options: DENY` headers are present over HTTPS.
3. Verify `GET /api/resume/download` downloads `Saima_Thasleem_Resume.pdf`.
4. Submit a test inquiry on `/contact` and confirm it appears in `logs/contact-inquiries.jsonl`.
