# Phase 2 — Docker

**Status:** ✅ Complete  
**Goal:** Install Docker Engine and Docker Compose on Kali Linux — the foundation every service in this lab runs on.

← [[01 - Phase 1 — System Prep]] | Next → [[03 - Phase 3 — Pi-hole + Unbound]]

---

## Why Docker

Every service in this stack (Pi-hole, Unbound, WireGuard, Plex, Samba, Ntfy) runs as a Docker container. Containers are isolated from each other and from the base OS — a broken container can't damage the system, and restarting a service is as simple as `docker compose restart`.

The entire lab is defined in a single `docker-compose.yml` file. That file is the source of truth — it can rebuild the whole stack on any machine in minutes. That's what makes this approach professional and reproducible.

---

## Steps Completed

### 1. Install Docker Engine

The standard Docker install script fails on Kali because Kali identifies itself differently from Debian — the script tried to use a `kali-rolling` repository that doesn't exist in Docker's registry.

**The fix — use Debian bookworm repo manually:**

```bash
# Clean up failed attempt
sudo rm /etc/apt/sources.list.d/docker.list
sudo rm /etc/apt/keyrings/docker.asc

# Install dependencies
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings

# Add Docker's GPG key
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the correct repo (bookworm = what Kali is based on)
echo \
  "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Verify:**
```bash
sudo docker run hello-world
```

---

### 2. Add User to Docker Group

```bash
sudo usermod -aG docker YOUR_USERNAME
newgrp docker
```

Without this, every `docker` command requires `sudo`. Adding your user to the `docker` group allows running Docker as a regular user.

> **Security note:** Being in the `docker` group is effectively equivalent to having `sudo` access — a container can mount `/etc` and read sensitive files. For a solo home lab this is acceptable. On a shared multi-user system, never add untrusted users to the docker group.

---

### 3. Install Docker Compose Plugin

```bash
sudo apt install docker-compose-plugin -y
docker compose version
```

**`docker compose` vs `docker-compose`:** The old standalone `docker-compose` (Python-based, v1) is deprecated. The new `docker compose` is a plugin built into the Docker CLI (Go-based, v2). Faster, better maintained, and the current standard. Always use `docker compose` (with a space, not a hyphen).

---

### 4. Verify Everything Works

```bash
docker run hello-world
docker ps -a
```

**What `docker ps -a` shows:**

| Column | Meaning |
|---|---|
| CONTAINER ID | Unique short ID |
| IMAGE | Which image it was built from |
| COMMAND | What ran when it started |
| CREATED | How long ago created |
| STATUS | Running / Exited / Restarting |
| PORTS | What ports it exposes |
| NAMES | Container name |

`STATUS` is the most useful column — `Up 2 hours` means healthy, `Exited (1)` means it crashed.

---

## Challenges Faced

### Docker install script failed on Kali

**What happened:** Running `curl -fsSL https://get.docker.com | sudo sh` produced:
```
E: The repository 'https://download.docker.com/linux/debian kali-rolling Release' does not have a Release file.
```

**Why it happened:** The auto-detect script read Kali's OS identifier and tried to use `kali-rolling` as the Debian codename. Docker doesn't maintain a `kali-rolling` repository — only standard Debian releases like `bookworm`.

**How it was fixed:** Manually specified `bookworm` as the repository target, bypassing the auto-detection entirely. Kali is built on Debian bookworm so all packages are compatible.

---

## Key Concepts for CCNA/Network+

- **Containerization vs virtualisation** — containers share the host kernel, VMs have their own
- **Network isolation** — Docker bridge networks, port mapping
- **Service dependencies** — `depends_on` in compose files
- **Infrastructure as code** — the entire stack defined in one YAML file

---

← [[01 - Phase 1 — System Prep]] | Next → [[03 - Phase 3 — Pi-hole + Unbound]]
