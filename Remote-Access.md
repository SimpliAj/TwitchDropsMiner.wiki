# Remote Access

Access your dashboard from anywhere — phone, other PC, etc.

---

## Option A: Nginx Reverse Proxy (Recommended)

Expose port 80/443 only, route internally.

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:8080/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

For HTTPS, add a Let's Encrypt certificate:

```bash
certbot --nginx -d your-domain.com
```

---

## Option B: Direct Port Access

Open ports in your firewall:

```bash
# UFW
ufw allow 8080
ufw allow 8082  # if using multi-account
```

Then access at: `http://your-server-ip:8080`

---

## Password Protection

Set the `WEB_PASSWORD` environment variable to lock the dashboard:

```bash
# PM2
TDM_PORT=8080 WEB_PASSWORD=mysecretpassword pm2 start "python main.py" --name twitchdrops
```

The dashboard will show a login screen. The session lasts **30 days** (cookie-based).

### Logging in to Twitch on a remote server

When TDM runs on a server, its **Login** panel shows a one-line command with the server's address. Run it on your own PC; it opens a normal browser window for the Twitch login and asks for this dashboard password if one is set. Prefer https for this: on plain http the session and password travel unencrypted (the panel warns about it).

### Change Password

1. Go to **Settings → Login & Password**
2. Enter new password → Save

---

## Session Cookie

After logging in, the browser stores a 30-day session cookie. You stay logged in across browser restarts until:
- The cookie expires
- You click **Settings → System → Logout**
- The server restarts with a different `WEB_PASSWORD`

---

## Multi-Account Remote Access

For the two-account setup with Nginx, both accounts are accessible through one domain:

| URL | Account |
|-----|---------|
| `https://your-domain.com/` | Account 1 |
| `https://your-domain.com/acc2/` | Account 2 |

See [Multi-Account](Multi-Account) for the full Nginx config.
