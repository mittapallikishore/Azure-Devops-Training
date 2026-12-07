# 13 – Hands-on Lab and Validation

## 1. Lab objective
Configure NGINX as a reverse proxy for a local Node.js service and verify that requests pass through NGINX to the backend.

## 2. Prerequisites
- Node.js and npm.
- NGINX installed and running.
- A local terminal with permission to edit NGINX configuration.
- A backend service listening on port 3000.

## 3. Create a small Express backend

```bash
mkdir reverse-proxy-demo
cd reverse-proxy-demo
npm init -y
npm install express
```

Create `server.js`:

```javascript
const express = require("express");
const app = express();

app.get("/", (req, res) => {
  res.json({
    message: "Response from backend through reverse proxy",
    receivedHost: req.headers.host,
    forwardedFor: req.headers["x-forwarded-for"] || null,
    forwardedProto: req.headers["x-forwarded-proto"] || null
  });
});

app.get("/health", (req, res) => {
  res.status(200).json({ status: "healthy" });
});

app.listen(3000, "127.0.0.1", () => {
  console.log("Backend listening on 3000");
});
```

Run:

```bash
node server.js
```

## 4. Configure NGINX
Add a server block in the active NGINX configuration:

```nginx
server {
    listen 8080;
    server_name localhost;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 5. Validate and test

```bash
nginx -t
```

If syntax is valid, reload using the method supported by the installed operating system and NGINX package. On a typical Linux system:

```bash
sudo systemctl reload nginx
```

Test direct backend and proxy endpoint:

```bash
curl http://127.0.0.1:3000/health
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/
```

Expected: both health checks return HTTP 200 and the proxied root response comes from the Express backend.

## 6. Validation checklist
- [ ] Backend process starts successfully.
- [ ] Backend responds directly on port 3000.
- [ ] NGINX configuration passes `nginx -t`.
- [ ] NGINX listens on port 8080.
- [ ] Request through NGINX reaches the backend.
- [ ] Forwarded headers are visible and interpreted correctly.
- [ ] Access and error logs are checked.
- [ ] A backend-stop test produces the expected proxy error.
- [ ] After restarting the backend, proxy requests recover.

## 7. Troubleshooting
- **Connection refused:** confirm backend process, bind address, and port.
- **502:** inspect NGINX error log and verify upstream connectivity.
- **404:** inspect NGINX location matching and backend route.
- **Unexpected host or scheme:** inspect forwarded headers and application proxy-trust settings.
- **Config test failure:** read the exact file and line reported by `nginx -t`.

## 8. Evidence to capture
Record:
- NGINX configuration used.
- `nginx -t` successful output.
- Direct backend response.
- Reverse-proxy response.
- Health endpoint response.
- Relevant access/error log lines with secrets and personal data removed.
- Any errors encountered, root cause, fix, and retest result.

## 9. Outcome
The lab is complete when the backend is reachable through the NGINX endpoint, the configuration validates, and the request/response path is demonstrated with evidence. Do not mark a step as completed until it has actually been executed and verified.
