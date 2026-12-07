# 03 – NGINX Configuration and Practical Implementation

## 1. Scenario
A Node.js/Express application listens on `127.0.0.1:3000`. NGINX listens on port 80 and forwards requests to the application. In production, terminate HTTPS on a properly managed TLS endpoint and use secure proxy-to-origin transport where the network requires it.

## 2. Minimal reverse-proxy configuration

```nginx
server {
    listen 80;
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

### Directive explanation
| Directive | Purpose |
|---|---|
| `listen 80` | Accept HTTP connections on port 80 |
| `server_name` | Match the requested host name |
| `location /` | Match paths under the root location |
| `proxy_pass` | Forward the request to the upstream URL |
| `proxy_set_header Host` | Pass the original host header |
| `X-Real-IP` | Pass the peer address seen by NGINX |
| `X-Forwarded-For` | Append proxy/client address chain |
| `X-Forwarded-Proto` | Pass the original request scheme |

## 3. Express test backend

```javascript
const express = require("express");
const app = express();

app.get("/", (req, res) => {
  res.json({
    message: "Hello from the backend",
    service: "demo-service"
  });
});

app.get("/health", (req, res) => {
  res.status(200).json({ status: "healthy" });
});

app.listen(3000, "127.0.0.1", () => {
  console.log("Backend listening on port 3000");
});
```

## 4. Test sequence
1. Start the backend.
2. Confirm it responds directly on `http://127.0.0.1:3000/`.
3. Add the NGINX server configuration.
4. Run `nginx -t` to validate syntax.
5. Reload NGINX.
6. Request the public proxy endpoint.
7. Check access and error logs if the response is unexpected.

Useful Linux commands:

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status nginx
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

On a local Windows setup, use the NGINX executable and configuration paths for the installed distribution. Do not assume Linux `systemctl` commands work on Windows.

## 5. Path-based routing example

```nginx
upstream login_service {
    server 127.0.0.1:3001;
}

upstream product_service {
    server 127.0.0.1:3002;
}

upstream payment_service {
    server 127.0.0.1:3003;
}

server {
    listen 80;
    server_name shop.local;

    location /api/login/ {
        proxy_pass http://login_service/;
    }

    location /api/products/ {
        proxy_pass http://product_service/;
    }

    location /api/payments/ {
        proxy_pass http://payment_service/;
    }
}
```

**Trailing slash caution:** NGINX URI replacement behavior differs depending on whether `proxy_pass` includes a URI component (such as the trailing `/`). Test the final upstream path deliberately. Do not copy path rules without checking the path received by the application.

## 6. Timeouts and request size
Production configuration should set suitable connect, send, and read timeouts based on service behavior. Payment operations may require careful end-to-end timeout design and idempotency; simply increasing proxy timeouts does not guarantee a safe payment workflow.

Example directives to evaluate:

```nginx
proxy_connect_timeout 5s;
proxy_send_timeout 30s;
proxy_read_timeout 30s;
client_max_body_size 10m;
```

Choose values from measured application behavior and requirements, not blindly from this example.

## 7. Configuration workflow
- Make one change at a time.
- Keep configuration in version control.
- Validate with `nginx -t`.
- Reload rather than restart when a safe reload is supported.
- Confirm the new behavior with a request.
- Inspect logs and retain a rollback version.

## 8. Common mistakes
- Backend port is incorrect or the application is not running.
- NGINX cannot resolve the upstream hostname.
- Firewall blocks proxy-to-backend traffic.
- Wrong `server_name` or `location` match.
- Incorrect `proxy_pass` trailing-slash behavior.
- Application trusts forwarded headers from untrusted clients.
- TLS certificate path, chain, or key permissions are wrong.
