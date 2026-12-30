# Homelab Hybrid LLM Infrastructure

A privacy-first, self-hosted AI inference platform combining an always-on low-power server node with an on-demand high-VRAM workstation behind a single **Open WebUI** interface.

## Architecture

- **Always-On Node (Proxmox VE VM — Ubuntu Server 24.04)**
  - **GPU:** NVIDIA GeForce RTX 2080 (8GB VRAM) via PCIe passthrough (`vfio-pci`, `q35` + `OVMF`)
  - **Stack:** Docker Compose, NVIDIA Container Toolkit, Ollama (`7B–9B` Q4 models), Open WebUI
  - **Role:** 24/7 availability over LAN / WireGuard VPN for quick summaries, Q&A, and mobile access.
- **On-Demand Compute Node (Windows 11 Workstation — Planned/Optional)**
  - **GPU:** AMD Radeon RX 7900 XTX (24GB VRAM)
  - **Stack:** LM Studio (Vulkan backend), LAN-scoped Windows Defender Firewall rule (`TCP 1234`, `LocalSubnet`)
  - **Role:** Heavy-context tasks (`24B–32B` Q4 models) routed seamlessly through the same Open WebUI dropdown when the workstation is awake.

## Quick Start (Server Node)

1. Verify GPU passthrough inside the VM:
   ```bash
   nvidia-smi
   ```
2. Copy the environment template if customizing ports:
   ```bash
   cp .env.example .env
   ```
3. Start Ollama and Open WebUI:
   ```bash
   docker compose up -d
   ```
4. Pull baseline 8GB-friendly models:
   ```bash
   docker exec -it ollama ollama pull gemma2:9b
   docker exec -it ollama ollama pull qwen2.5:7b
   ```
5. Open `http://<SERVER_IP>:3000` to create your local admin account.

## Notes on Open WebUI Model Settings

- For **`gemma2:9b`**, disable **Builtin Tools** in **Workspace → Models** (`gemma2` does not support native tool calling in Ollama).
- For **`qwen2.5:7b`**, keep unnecessary **Builtin Tools** disabled (including **Knowledge Base**) so tool schemas do not leak into standard text summaries; uploaded reference documents can still be attached directly in chat with `#`.

## Security Hygiene

- No real LAN IPs, credentials, API tokens, or persistent Docker volumes (`open_webui_data`, `ollama_data`) are tracked in this repository.
- Server IP is assigned via router DHCP reservation.
- On-demand workstation endpoints should be restricted to `LocalSubnet` via firewall rules.
