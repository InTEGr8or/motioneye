# motioneye

## Commands

```powershell
# Sync repo from Windows to WSL
Sync-RepoToWsl

# Then inside WSL:
cd ~/repos/motioneye/ansible
ansible-playbook -i hosts.ini setup-cameras.yml
```

## Architecture

- **Pi Zero cameras** run MediaMTX, stream via RTSP using `libcamera` stack.
- **Pi Server (NVR)** collects RTSP streams for motion detection/recording (not in this repo).
- Stream URL: `rtsp://<ip>:8554/cam`

## Critical details

- **`arch`** defaults to `armv6` in `setup-cameras.yml:7` — change to `arm64` for Pi Zero 2 W.
- **`mediamtx_version`** pinned to `v1.9.1` at `setup-cameras.yml:6` — update for newer releases.
- **Ansible runs from WSL only** (not native Windows). The `Sync-RepoToWsl` PowerShell helper syncs the repo over.
- **`hosts.ini`** has two groups: `[cameras]` (pi zeros) and `[server]` (NVR). Update IPs before deploy.
- Ansible SSH key expected at `~/.ssh/id_rsa`, user `pi`.

## Style

- Single playbook, single template. No tests, no lint, no CI.
- Uses `libcamera-apps` on the Pis — no legacy `raspistill`/`raspivid`.
