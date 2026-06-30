# Traefik Proxy Docker Compose

This repository contains a **minimal yet production‑ready** Docker Compose setup for **Traefik** (v2) acting as a reverse proxy with automatic Let’s Encrypt certificates.

---

## 📦 What’s Included

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Defines the Traefik service, a sample `whoami` service, and the required Docker network. |
| `README.md` (this file) | Documentation on how to run, configure, and extend the stack. |

### Core Features
- **Traefik Dashboard** – accessible at `http://<host>:8080` (insecure mode, for local/dev only).
- **Automatic HTTPS** – uses ACME TLS‑Challenge to obtain certificates from Let’s Encrypt. Certificates are stored in `./letsencrypt/acme.json`.
- **Docker Provider** – automatically discovers services labeled with `traefik.enable=true`.
- **Sample Service** – `whoami` (returns its hostname) demonstrates how to expose a container through Traefik.

---

## 🚀 Quick Start

1. **Clone the repository** (or copy the folder you just created):
   ```bash
   git clone https://github.com/asadtahta95/traefik-proxy-docker-compose.git
   cd traefik-proxy-docker-compose
   ```

2. **Update the ACME email** (optional but recommended) in `docker-compose.yml`:
   ```yaml
   - "--certificatesresolvers.myresolver.acme.email=admin@example.com"
   ```
   Replace `admin@example.com` with your real email address.

3. **Start the stack**:
   ```bash
   docker compose up -d
   ```
   This pulls the `traefik` and `whoami` images, creates the `web` network, and launches the containers.

4. **Verify**:
   - Open `http://localhost:8080` → you should see the Traefik dashboard.
   - Open `http://whoami.local` (add a host entry in `/etc/hosts` pointing `whoami.local` to your Docker host IP, e.g., `127.0.0.1 whoami.local`). You’ll get a JSON response showing the container’s hostname.

---

## 📂 Directory Layout

```
.
├─ docker-compose.yml   # Compose definition (Traefik + example service)
├─ letsencrypt/          # Stores ACME certificates (auto‑created)
└─ README.md             # Documentation (this file)
```

> **⚠️ Security note** – The dashboard is enabled in insecure mode (`--api.insecure=true`). For production, remove this flag and configure proper authentication (e.g., Basic Auth or OAuth). Also, consider using a dedicated domain and securing the `letsencrypt` directory.

---

## 🛠️ Customizing Traefik

### Adding Your Own Services
Add a new service to `docker-compose.yml` and label it for Traefik. Example:
```yaml
  myapp:
    image: myorg/myapp:latest
    container_name: myapp
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.myapp.rule=Host(`myapp.example.com`)"
      - "traefik.http.routers.myapp.entrypoints=websecure"
      - "traefik.http.routers.myapp.tls=true"
      - "traefik.http.routers.myapp.tls.certresolver=myresolver"
    networks:
      - web
```
After editing, run `docker compose up -d` again; Traefik will automatically pick up the new container.

### TLS/HTTPS Settings
- **Resolver name** – `myresolver` is defined in the command section. Adjust if you rename it.
- **Storage file** – `./letsencrypt/acme.json` must be writable. The repository ships an empty directory; Docker will create the file on first certificate request.
- **Challenge type** – TLS‑Challenge works for most setups. If you need DNS‑01 (for wildcard certs), replace the command flag with the appropriate provider configuration.

---

## 📊 Verifying the Setup

```bash
# List running containers
docker ps
# Expected output contains 'traefik' and 'whoami'

# Check that Traefik has loaded the configuration
curl -s http://localhost:8080/api/http/routers | jq
```
You should see a JSON object listing the `whoami` router.

---

## 🙏 Contributing

Feel free to open issues or submit pull requests:
- Add support for additional challenge types.
- Provide a production‑grade `docker-compose.override.yml` with secure dashboard access.
- Extend the README with CI/CD examples.

---

*Happy routing!*