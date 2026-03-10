# Raspberry Pi Zero Camera Infrastructure

Modern, robust camera setup using **MediaMTX** (for low-latency streaming) and **Ansible** (for Infrastructure-as-Code).

## Architecture
1. **Pi Zeros (Cameras):** Run MediaMTX to capture video with the `libcamera` stack and stream via RTSP.
2. **Pi Server (NVR):** Collects RTSP streams and handles motion detection/recording.

## Setup Instructions

### 1. Initial Flash (Windows)
1. Use **Raspberry Pi Imager**.
2. Choose **Raspberry Pi OS Lite (32-bit)** for Pi Zero W, or **(64-bit)** for Zero 2.
3. **Critical:** Click the **Cog Icon** (Settings):
   - Set hostname (e.g., `cam01`).
   - Enable SSH (Use your public key from `~/.ssh/id_rsa.pub`).
   - Set WiFi credentials.
4. Flash the SD card and boot the Pi.

### 2. Sync to WSL
Run the following in PowerShell to sync this repo to your WSL environment:
```powershell
Sync-RepoToWsl
```

### 3. Deploy via Ansible (WSL)
1. Open your WSL terminal.
2. Navigate to the repo: `cd ~/repos/motioneye/ansible`
3. Update `hosts.ini` with your Pi's IP addresses.
4. Run the playbook:
   ```bash
   ansible-playbook -i hosts.ini setup-cameras.yml
   ```

## RTSP Stream URL
Once deployed, the stream will be available at:
`rtsp://<pi_ip>:8554/cam`
