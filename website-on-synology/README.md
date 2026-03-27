# Hosting a Website on a Synology NAS

## Prerequisites

- Synology NAS (any model running DSM 7+)
- A domain pointed to Cloudflare (nameservers configured)
- SSH access to your NAS enabled (Control Panel → Terminal & SNMP) — *Options A & B only*

## Option 0: Web Station (Easiest — No Terminal, No Docker)

Synology has a built-in web hosting package. Everything is done through the DSM GUI — perfect for non-technical users.

### 1. Install Packages

Open **Package Center** and install:

- **Web Station**
- **Apache** or **Nginx** (Web Station will prompt you)
- *(Optional)* **PHP** if your site needs it

### 2. Add Your Files

Place your website files in the default web folder:

```
/volume1/web/
```

You can do this via **File Station** — just drag and drop files into the `web` shared folder. An `index.html` in that folder is all you need.

### 3. Configure Web Station

1. Open **Web Station** from the DSM main menu
2. Go to **Web Service Portal**
3. Click **Create** → choose **Name-based** or **Port-based**
4. Set the hostname to your domain (e.g. `yourdomain.com`)
5. Point the document root to `/volume1/web/` (or a subfolder)
6. Select the backend (Apache/Nginx) and PHP profile if needed
7. Click **Save**

### 4. Make It Accessible

You still need traffic to reach your NAS. Pick one:

- **Cloudflare Tunnel** (no ports to open): install `cloudflared` via Container Manager (see Option A's tunnel setup) and point it at `http://localhost:80`
- **Port forwarding**: forward ports 80/443 on your router to the NAS IP
- **Synology QuickConnect**: built-in, but limited — not ideal for custom domains
- **Synology DDNS + Let's Encrypt**: Control Panel → External Access → DDNS, then Control Panel → Security → Certificate → Add (Let's Encrypt). This gives you HTTPS with zero terminal usage.

### 5. HTTPS via DSM (No Terminal)

1. Control Panel → External Access → **DDNS** → register a Synology DDNS or use a custom domain
2. Control Panel → Security → **Certificate** → Add → Get a certificate from Let's Encrypt
3. Enter your domain and email — DSM handles the rest
4. Assign the certificate to Web Station under **Configure** in the Certificate section

Your site is now live with HTTPS, entirely configured through the GUI.

---

## Option A: Cloudflare Tunnel (Recommended — No Port Forwarding Needed)

### 1. Create the Tunnel

1. Cloudflare Dashboard → Zero Trust → Networks → Tunnels → Create a tunnel
2. Name it, copy the tunnel token

### 2. Docker Compose

SSH into your NAS or use Container Manager. Create a project directory:

```bash
mkdir -p /volume1/docker/website && cd /volume1/docker/website
```

`docker-compose.yml`:

```yaml
services:
  web:
    image: nginx:alpine
    restart: unless-stopped
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro

  tunnel:
    image: cloudflare/cloudflared:latest
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token <YOUR_TUNNEL_TOKEN>
    depends_on:
      - web
```

### 3. Configure the Tunnel Route

In Cloudflare Zero Trust → Tunnels → your tunnel → Public Hostname:

| Field     | Value                  |
|-----------|------------------------|
| Domain    | `yourdomain.com`       |
| Service   | `http://web:80`        |

### 4. Add Your Site

```bash
mkdir -p html
echo "<h1>Hello from Synology</h1>" > html/index.html
```

Optional `nginx.conf`:

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### 5. Start

```bash
docker compose up -d
```

Site is live at `https://yourdomain.com` — Cloudflare handles TLS automatically.

---

## Option B: Port Forwarding + Let's Encrypt (for certificates)

### 1. Router

Forward ports `80` and `443` to your NAS IP.

### 2. Cloudflare DNS

Add an **A record** pointing `yourdomain.com` to your public IP (or use DDNS).

### 3. Docker Compose with Caddy (Auto-TLS)

```yaml
services:
  web:
    image: caddy:alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./html:/srv:ro
      - caddy_data:/data
      - caddy_config:/config

volumes:
  caddy_data:
  caddy_config:
```

`Caddyfile`:

```
yourdomain.com {
    root * /srv
    file_server
}
```

Caddy automatically provisions and renews Let's Encrypt certificates.

---

## Tips

- **DDNS**: If your public IP changes, use Cloudflare API or Synology's built-in DDNS to keep DNS updated. With Cloudflare Tunnel this is irrelevant.
- **Reverse proxy for multiple services**: Add more public hostnames in the tunnel config, or add more site blocks in Caddy.
- **Firewall**: Synology firewall (Control Panel → Security → Firewall) — allow traffic on ports you need.
- **Permissions**: If you get permission errors on mounted volumes, check that the files are readable by UID `101` (nginx) or `0` (caddy).
- **Logs**: `docker compose logs -f web` to debug.
