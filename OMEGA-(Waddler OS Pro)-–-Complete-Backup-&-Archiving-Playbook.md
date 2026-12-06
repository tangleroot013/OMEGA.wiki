## 1️⃣ Primary Source of Truth – GitHub Repository  

| Action | Command / File |
|--------|----------------|
| **Create repo** (private or public) | `gh repo create OMEGA --public --clone` *(or `Waddler-OS`)* |
| **Add project files** | ```bash<br># From your project root<br>git add ~/my-new-agent/ ~/bin/<br>git commit -m "Initial OMEGA commit"<br>git push origin main<br>``` |
| **README.md** *(example skeleton)* | ```markdown<br># OMEGA – Waddler OS Pro<br><br>## Overview<br>Lean management layer for Crostini‑based Linux environments. Provides system telemetry, dev scaffolding, and AI‑assisted workflow tooling.<br><br>## Tools<br>- **sysdash** – real‑time CPU / memory / disk dashboard.<br>- **omega_doctor** – sanity‑check of all binaries.<br>- **omega_sync** – permission synchronisation.<br>- **ai_snapshot** – capture project context for LLM prompts.<br>- **env_clean**, **duck‑budget**, … (list all 14 tools).<br><br>## Installation<br>```bash<br>./bootstrap_omega.sh<br>```<br><br>## License<br>MIT (or your preferred license).<br>``` |
| **.gitignore** *(keep repo tidy)* | ```gitignore<br>.venv/<br>*.log<br>*_archive_*.tar.gz<br>``` |
| **Push** | `git push origin main` |

---  

## 2️⃣ Docker Image – “Run Anywhere”  

**Dockerfile (Ubuntu‑based, ~120 MB)**  

```dockerfile
# ---- Dockerfile ----
FROM ubuntu:22.04

# Install minimal runtime deps
RUN apt-get update && apt-get install -y \
    bash coreutils ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Create non‑root user (optional but recommended)
ARG USERNAME=omega
ARG UID=1000
ARG GID=1000
RUN groupadd -g $GID $USERNAME && \
    useradd -m -u $UID -g $GID -s /bin/bash $USERNAME

# Copy the OMEGA binaries and scripts
COPY --chown=$USERNAME:$USERNAME bin/ /home/$USERNAME/bin/
COPY --chown=$USERNAME:$USERNAME my-new-agent/ /home/$USERNAME/my-new-agent/

# Add to PATH
ENV PATH="/home/$USERNAME/bin:${PATH}"

# Set workdir
WORKDIR /home/$USERNAME

# Switch to non‑root user
USER $USERNAME

# Default entrypoint – show a short help banner
CMD ["bash", "-c", "echo 'OMEGA Docker image ready. Use sysdash, omega_doctor, ai_snapshot, …'"]
```

**Build & Push**  

```bash
# Build locally
docker build -t ghcr.io/<your‑username>/omega:latest .

# Log in to GitHub Container Registry (or Docker Hub)
echo $CR_PAT | docker login ghcr.io -u <your‑username> --password-stdin

# Push
docker push ghcr.io/<your‑username>/omega:latest
```

**Deploy on any machine**  

```bash
docker run --rm -it ghcr.io/<your‑username>/omega:latest
# Or mount a host directory for persistent state:
docker run --rm -it -v "$HOME/.omega":/home/omega/.omega ghcr.io/<your‑username>/omega:latest
```

---  

## 3️⃣ Mirrored Cloud Backup (rclone)  

1. **Install rclone**  

```bash
curl https://rclone.org/install.sh | sudo bash
```

2. **Configure a remote** (example: Google Drive)  

```bash
rclone config   # Follow the interactive wizard, name the remote “gdrive”
```

3. **Sync script (run daily via cron)**  

```bash
#!/usr/bin/env bash
# backup_omega_cloud.sh
SRC="$HOME"
DEST="gdrive:OMEGA-backup"

# Exclude the virtual env and large Docker layers
rclone sync "$SRC/bin" "$DEST/bin" --exclude ".venv/**"
rclone sync "$SRC/my-new-agent" "$DEST/my-new-agent"
```

```bash
chmod +x backup_omega_cloud.sh
# Daily at 02:30 AM
(crontab -l 2>/dev/null; echo "30 2 * * * $HOME/backup_omega_cloud.sh") | crontab -
```

> **Result:** A raw, browser‑accessible copy of every file, independent of Git.

---  

## 4️⃣ Cold‑Storage Archive (USB / SSD)  

```bash
# Run manually or via a monthly cron job
DATE=$(date +%Y%m%d)
ARCHIVE="$HOME/omega_archive_${DATE}.tar.gz"

tar -cvzf "$ARCHIVE" ~/bin ~/my-new-agent --exclude="*.venv*"

# Optional: verify checksum
sha256sum "$ARCHIVE" > "${ARCHIVE}.sha256"
```

- **Copy** the `.tar.gz` (and its checksum) to an external drive.
- Store the drive **offline** in a safe location.

---  

## 5️⃣ Bootstrap Script – One‑Click Restore  

**bootstrap_omega.sh (place in repo root)**  

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_URL="https://github.com/<your‑username>/OMEGA.git"
TARGET_BIN="$HOME/bin"

# 1️⃣ Clone the repository
if [ -d "$HOME/OMEGA" ]; then
    echo "Repository already exists, pulling latest…"
    git -C "$HOME/OMEGA" pull
else
    git clone "$REPO_URL" "$HOME/OMEGA"
fi

# 2️⃣ Install binaries
mkdir -p "$TARGET_BIN"
cp -r "$HOME/OMEGA/bin/." "$TARGET_BIN/"

# 3️⃣ Make them executable
chmod +x "$TARGET_BIN/"*

# 4️⃣ Verify installation
echo "Installed tools:"
ls -1 "$TARGET_BIN"

# 5️⃣ Run a quick health check
"$TARGET_BIN/omega_doctor"

echo "OMEGA bootstrap complete."
```

- **Public Gist** – create a gist with the above content and note the raw URL.
- **One‑liner for fresh machines**  

```bash
bash <(curl -s https://gist.githubusercontent.com/<user>/<gist-id>/raw/bootstrap_omega.sh)
```

---  

## 📦 Summary of Artifacts & Locations  

| Artifact | Where it lives | Access method |
|----------|----------------|---------------|
| **GitHub repo** (`OMEGA`) | `github.com/<user>/OMEGA` | `git clone …` |
| **Docker image** | `ghcr.io/<user>/omega:latest` | `docker pull …` |
| **Cloud sync** | `gdrive:OMEGA-backup` (or Dropbox/OneDrive) | `rclone sync …` |
| **Cold‑storage tarball** | External USB/SSD (`omega_archive_YYYYMMDD.tar.gz`) | Physical copy |
| **Bootstrap script** | Public Gist (`bootstrap_omega.sh`) | `curl … | bash` |

By maintaining **all five layers** you guarantee:

- **Versioned source control** (Git) for code & docs.  
- **Identical runtime** across any host (Docker).  
- **Instant web‑access** to raw files (cloud sync).  
- **Protection against account loss** (offline tarball).  
- **Zero‑step reinstalls** (bootstrap script).

You’re now set to keep OMEGA **pristine, portable, and always recoverable**. 🚀