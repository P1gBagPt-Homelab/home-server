# Guide 24: Self-Hosted Cloud Drive with FileBrowser Quantum (FBQ)

> **Status**: ✅ **Standard Operational Specification for Project Janus**  
> * **Service**: [FileBrowser Quantum (FBQ)](https://github.com/gtsteffaniak/filebrowser) (Actively maintained, modern Go fork)  
> * **Container Image**: `ghcr.io/gtsteffaniak/filebrowser:stable`  
> * **Web Endpoint**: [`https://drive.your-domain.duckdns.org`](https://drive.your-domain.duckdns.org) (or `https://files.your-domain.duckdns.org`)  
> * **Local LAN Endpoint**: `http://192.168.1.68:8082`  
> * **Platform**: Coolify PaaS (Docker Compose) or Standalone Docker CE  
> * **Primary Storage**: SAMSUNG HD103SJ 1TB HDD (`/data/storage/drive/`)  
> * **Config & Database**: Fast SSD Pool (`/data/volumes/filebrowser/data/`)  
> * **Resource Footprint**: **~25 MB – 40 MB RAM** (<0.5% CPU idle)  
> * **Security & Network**: 100% WireGuard-only private access via Traefik Wildcard SSL (Guide 19 compliance)  
> * **Automated Backup**: Rclone AES-256 cloud sync to Google Drive (Guide 10)  

---

## 1. Architecture & Why FileBrowser Quantum

While **MinIO S3** ([Guide 13](13-minio-s3-object-storage-setup.md)) handles programmatic storage for Docker containers, code APIs, and database dumps, humans need a visual **Google Drive equivalent** to organize project folders, drop media assets, preview images, and stream video/screen recordings directly in the browser.

### Key Advantages:
1. **Raw Files on Disk (No Lock-In)**: Unlike Seafile or Nextcloud, FBQ does not chop files into proprietary database blobs. A video uploaded to `Project-A/recordings/demo.mp4` is a plain, standard file sitting on `/data/storage/drive/projects/Project-A/recordings/demo.mp4`. It can be read directly by terminal scripts, Jellyfin, or Rclone backups at any time.
2. **Media-First In-Browser Streaming**: Instant playback for MP4/MKV video recordings, audio preview, PDF inspection, and image gallery lightboxes without forcing multi-gigabyte downloads.
3. **Ultra-Lightweight Go Binary**: Consumes only **~25 MB RAM** (vs 600MB+ for Nextcloud), starts in under 2 seconds, and requires zero PHP, Apache, or external database maintenance.
4. **Project Isolation**: Top-level project directory segregation with granular user permissions and optional scoped root paths.

```text
                     ┌──────────────────────────────────────────────┐
                     │          Traefik Proxy (Wildcard SSL)        │
                     │   *.your-domain.duckdns.org (Closed 80/443)  │
                     └──────────────────────┬───────────────────────┘
                                            │ https://drive.your-domain...
                                            ▼
                     ┌──────────────────────────────────────────────┐
                     │          FileBrowser Quantum (FBQ)           │
                     │         Port 80 (Internal Container)         │
                     └───────────────┬──────────────────────┬───────┘
                                     │                      │
        Database & Config Mount      │                      │ Bulk Files Mount
        (Fast SSD Pool)              ▼                      ▼ (1TB Cold Storage HDD)
                     ┌──────────────────────┐   ┌───────────────────────────────────┐
                     │ /data/volumes/       │   │ /data/storage/drive/projects/     │
                     │  filebrowser/data/   │   │  ├── Project-Alpha/               │
                     │   ├── database.sqlite│   │  │   ├── assets/ (graphics, audio)│
                     │   └── config.yaml    │   │  │   └── recordings/ (video/mp4)  │
                     └──────────────────────┘   │  ├── Project-Beta/                │
                                                │  └── Shared-Assets/               │
                                                └───────────────────────────────────┘
```

---

## 2. Directory Preparation on Janus Host

SSH into the Ubuntu Server (`ssh daniel@192.168.1.68` or over WireGuard `ssh daniel@10.8.0.1`):

```bash
# 1. Create fast SSD directory for SQLite database and config
sudo mkdir -p /data/volumes/filebrowser/data

# 2. Create high-capacity storage directory on the 1TB HDD
sudo mkdir -p /data/storage/drive/projects

# 3. Create initial project subfolders
sudo mkdir -p /data/storage/drive/projects/General
sudo mkdir -p /data/storage/drive/projects/Recordings

# 4. Set ownership and permissions for the current user and docker service
sudo chown -R $USER:$USER /data/volumes/filebrowser /data/storage/drive
sudo chmod -R 775 /data/volumes/filebrowser /data/storage/drive

# 5. Create initial config.yaml (FileBrowser Quantum requires this file to exist)
cat << 'EOF' > /data/volumes/filebrowser/data/config.yaml
http:
  port: 80
  baseURL: "/"

server:
  sources:
    - path: "/srv"
      name: "Project Drive"

auth:
  methods:
    password:
      enabled: true
      signup: false
EOF
```

---

## 3. Coolify Deployment Walkthrough

### Step 1: Create Resource in Coolify
1. Navigate to Coolify (`https://coolify.your-domain.duckdns.org` or `http://192.168.1.68:8000`).
2. Open your **`Core Services`** or **`Infrastructure`** project.
3. Click **+ New Resource** $\rightarrow$ **Docker Compose**.
4. Set name to: **`filebrowser-quantum`**.

### Step 2: Docker Compose Configuration

Paste the following production configuration:

```yaml
services:
  filebrowser:
    image: ghcr.io/gtsteffaniak/filebrowser:stable
    container_name: filebrowser-quantum
    restart: unless-stopped
    environment:
      # Initial admin password (change immediately in Web UI or set here)
      - FILEBROWSER_ADMIN_PASSWORD=ChangeThisSecurePassword123!
      # Enable automated internal database backups
      - FILEBROWSER_DISABLE_AUTOMATIC_BACKUP=false
    volumes:
      # 1. Fast SSD volume: persistent SQLite database and settings
      - /data/volumes/filebrowser/data:/home/filebrowser/data
      # 2. 1TB HDD volume: bulk files, project assets, recordings
      - /data/storage/drive:/srv
    ports:
      - "8082:80"
```

### Step 3: Coolify Traefik Domain Routing
1. In Coolify, under the service settings, enter the domain:
   ```text
   https://drive.your-domain.duckdns.org
   ```
2. Set the internal port to: `80` (or `8082` depending on proxy mapping).
3. Click **Deploy**.

---

## 4. First-Time Setup & Security Hardening

1. Connect to WireGuard VPN on your Mac, phone, or laptop.
2. Open [`https://drive.your-domain.duckdns.org`](https://drive.your-domain.duckdns.org) in your browser.
3. Log in with:
   * **Username**: `admin`
   * **Password**: The password you defined in `FILEBROWSER_ADMIN_PASSWORD` (or view logs via `docker logs filebrowser-quantum`).
4. **Change Credentials & Security**:
   * Navigate to **Settings** $\rightarrow$ **Profile**.
   * Update your username and choose a unique, strong password.
   * Enable **2-Factor Authentication (TOTP)** using 1Password, Bitwarden, or Google Authenticator.

---

## 5. Multi-Project Isolation & User Management

To isolate projects between personal work, experiments, and external collaborators:

### Strategy A: Shared Workspace (Single Super-User)
If you are the sole administrator of Janus:
* Organize your root storage into structured folders:
  ```text
  /srv/
  ├── Projects/
  │   ├── JanusDeck/
  │   │   ├── screenshots/
  │   │   └── recordings/
  │   ├── Client-A/
  │   │   └── design-assets/
  │   └── 3D-Models/
  └── Personal/
  ```

### Strategy B: Scoped Multi-User Isolation (Per-Project Users)
If a team member or client needs access to only one project:
1. Go to **Settings** $\rightarrow$ **User Management** $\rightarrow$ **+ New**.
2. Set Username (e.g., `client-alpha`).
3. Set **Scope / Root Directory**: Change `/` to `/Projects/Client-Alpha`.
4. Permissions toggle:
   * Allow file creation, upload, and download.
   * *Disable* administrative settings and shell execution.
5. Result: When `client-alpha` logs in, they only see their specific project directory; all other host and project files are invisible.

### Strategy C: Quick Public Share Links (Expiring & Passworded)
To share a 4GB demo video or project bundle without creating a user account:
1. Right-click or select any file or folder in the UI.
2. Click **Share**.
3. Choose an **Expiration Date** (e.g., 24 hours, 7 days).
4. (Optional) Set a password.
5. Copy the instant shareable link.

---

## 6. Video Streaming, Audio & Media Playback

FileBrowser Quantum includes built-in media previewers:
* **Video Player**: Native HTML5 player with pause, scrub, volume, and fullscreen controls. Plays `.mp4`, `.webm`, and `.mkv` files directly over HTTPS without downloading.
* **Audio Player**: Plays project audio tracks, voice notes, and sound effects with a persistent playback bar.
* **Image Gallery**: Lightbox preview with keyboard arrow navigation for `.png`, `.jpg`, `.svg`, and `.webp`.
* **Code & Markdown Viewer**: In-browser text editor for `.md`, `.json`, `.yaml`, and configuration files with syntax highlighting.

---

## 7. Automated Cloud Backup Integration (Guide 10)

Because all files live in standard Linux directories, backing up your cloud drive requires zero database exports.

Update your Janus automated backup script (`/opt/janus/scripts/backup-to-gdrive.sh`) to include the Drive directories:

```bash
# 1. Backup FileBrowser Quantum SQLite database and configuration (SSD)
rclone sync /data/volumes/filebrowser/data gdrive-crypt:janus-backups/volumes/filebrowser \
  --fast-list --transfers 4

# 2. Backup high-priority project assets (1TB HDD)
rclone sync /data/storage/drive/projects gdrive-crypt:janus-backups/drive/projects \
  --fast-list --transfers 4 --exclude "node_modules/**" --exclude "*.tmp"
```

---

## 8. Maintenance & Verification Checklist

| Task | Command / Location | Expected Result |
| :--- | :--- | :--- |
| **Check Container Status** | `docker ps \| grep filebrowser` | Container healthy, `Up X days` |
| **Live Telemetry & RAM** | `docker stats filebrowser-quantum` | RAM utilization **< 40 MB** |
| **View Container Logs** | `docker logs -f filebrowser-quantum` | Clean HTTP request logs with zero errors |
| **Storage Usage** | `df -h /data/storage/drive` | Accurately reflects 1TB HDD capacity |
| **WireGuard Access** | `curl -I https://drive.your-domain.duckdns.org` | HTTP 200/302 over VPN; unreachable without VPN |
