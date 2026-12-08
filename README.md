# 🚀 Dell Spark Local AI Setup Guide

![Dell-Spark-Local-AI-Architecture-cloudflare-banner](Dell-Spark-Local-AI-Architecture-cloudflare-banner.png)

Welcome to the complete step-by-step guide for setting up and running multiple open-weight AI models locally on your **Dell Spark** workstation (Dell Pro Max with GB10 / NVIDIA RTX Spark).

Leveraging the **128 GB** of unified memory (or **256 GB** when linking two units) and Blackwell architecture, this guide takes you from unboxing your machine to hosting a private, multi-model AI server with a ChatGPT-style web interface, enterprise Microsoft Entra ID SSO via Cloudflare Tunnel, and native smartphone access.

---

## 📑 Index

1. [Hardware & Prerequisites](#1-hardware--prerequisites)
2. [Unboxing & Initial Setup](#2-unboxing--initial-setup)
3. [System Updates & GPU Verification](#3-system-updates--gpu-verification)
4. [Installing the AI Runtime (Ollama)](#4-installing-the-ai-runtime-ollama)
5. [The Top 3 Free AI Models to Install](#5-the-top-3-free-ai-models-to-install)
   * [Model 1: DeepSeek-R1 (70B) — Deep Reasoning & Logic](#model-1-deepseek-r1-70b--deep-reasoning--logic)
   * [Model 2: Qwen3-Coder (30B) — Software Engineering & Agents](#model-2-qwen3-coder-30b--software-engineering--agents)
   * [Model 3: Gemma 4 (31B) — Multimodal Vision, Audio & General Chat](#model-3-gemma-4-31b--multimodal-vision-audio--general-chat)
6. [Installing a Web UI (Open WebUI)](#6-installing-a-web-ui-open-webui)
7. [Connecting Two Dell Sparks (Dual-Node Clustering)](#7-connecting-two-dell-sparks-dual-node-clustering)
8. [Connecting Open WebUI to Microsoft Entra ID (SSO)](#8-connecting-open-webui-to-microsoft-entra-id-sso)
   * [Part A: Exposing Local Open WebUI via Cloudflare Tunnel (`cloudflared`) on Ubuntu 24.04](#part-a-exposing-local-open-webui-via-cloudflare-tunnel-cloudflared-on-ubuntu-2404)
   * [Part B: Registering the App in Microsoft Entra ID](#part-b-registering-the-app-in-microsoft-entra-id)
   * [Part C: Updating the Open WebUI Docker Container](#part-c-updating-the-open-webui-docker-container)
9. [Connecting the Open MobileUI App (iOS & Android)](#9-connecting-the-open-mobileui-app-ios--android)
10. [Managing & Switching Models](#10-managing--switching-models)
11. [Troubleshooting & Performance Tips](#11-troubleshooting--performance-tips)

---

## 1. Hardware & Prerequisites

Before getting started, verify your environment:

* **Hardware:** Dell Spark Workstation (e.g., Dell Pro Max with GB10 / RTX Spark, 128 GB Unified Memory).
* **Operating System:** NVIDIA DGX OS (Ubuntu 24.04 LTS ARM64/x86_64) or Windows 11 Pro with WSL2 enabled. *(Note: This guide assumes the factory-installed **NVIDIA DGX OS / Ubuntu 24.04** environment, which provides optimal CUDA and Blackwell tensor core performance).*
* **Peripherals (for initial setup):** Monitor (HDMI/DisplayPort), USB keyboard, USB mouse, and an Ethernet cable (recommended for fast model downloads).
* *(Optional for Dual-Spark Setup)*: A direct-attach **QSFP28 / QSFP56 (100GbE / 200GbE) DAC cable** to link two Dell Spark units via their integrated ConnectX-7 NICs.

---

## 2. Unboxing & Initial Setup

1. **Unpack the System:** Remove the Dell Spark unit, power adapter/cord, and documentation from the box. Place the chassis on a flat, well-ventilated desk surface—ensure at least 4 inches (10 cm) of clearance around the intake and exhaust vents.
2. **Connect Peripherals:**
   * Plug your monitor into the rear DisplayPort or HDMI port.
   * Connect your keyboard and mouse to the USB ports.
   * Connect an Ethernet cable to the RJ45 port (or prepare your Wi-Fi credentials).
3. **Power On:** Connect the power cable to the rear power input, plug it into a wall outlet, and press the front power button.
4. **First-Boot OS Wizard:**
   * Follow the on-screen **NVIDIA DGX OS / Ubuntu 24.04** setup prompts.
   * Select your language, keyboard layout, and time zone.
   * Connect to your network.
   * Create your administrator username and strong password.
   * Allow the initial system configuration to complete and reboot if prompted.

---

## 3. System Updates & GPU Verification

Once you reach the desktop, open the **Terminal** (`Ctrl + Alt + T`) and ensure your OS and NVIDIA Blackwell drivers are completely up to date.

1. **Update system packages:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

2. **Verify your GPU and Unified Memory:**
   Run the NVIDIA System Management Interface to confirm your Spark GPU is recognized:
   ```bash
   nvidia-smi
   ```
   *You should see your NVIDIA GB10 / RTX Spark GPU listed along with CUDA version details.*

3. **Install essential utilities:**
   ```bash
   sudo apt install -y curl git pciutils lshw
   ```

---

## 4. Installing the AI Runtime (Ollama)

**Ollama** is the easiest and most efficient local inference engine for managing, running, and serving multiple LLMs simultaneously via a local API.

1. **Run the official Ollama installer:**
   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   ```

2. **Verify the installation:**
   ```bash
   ollama --version
   ```

3. **Optimize Ollama for 128 GB Unified Memory (Optional but Recommended):**
   By default, Ollama unloads models after 5 minutes and loads one at a time. Because your Dell Spark has 128 GB of unified memory, you can keep multiple large models loaded in memory at once!

   Edit the Ollama systemd service:
   ```bash
   sudo systemctl edit ollama.service
   ```

   Add the following lines under `[Service]` to allow up to 3 models in memory simultaneously and enable Flash Attention:
   ```ini
   [Service]
   Environment="OLLAMA_MAX_LOADED_MODELS=3"
   Environment="OLLAMA_FLASH_ATTENTION=1"
   Environment="OLLAMA_KEEP_ALIVE=24h"
   ```

   Save (`Ctrl + O`, `Enter`) and exit (`Ctrl + X`), then reload Ollama:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart ollama
   ```

---

## 5. The Top 3 Free AI Models to Install

With **128 GB of unified memory**, your Dell Spark can comfortably run massive, workstation-class open-weight models that consumer GPUs cannot handle. Below are the **three best free models** covering distinct specializations.

| Model | Pull Tag | Size | License | Primary Strength |
| :--- | :--- | :--- | :--- | :--- |
| **DeepSeek-R1 (70B)** | `deepseek-r1:70b` | ~43 GB | MIT | Complex reasoning, math, & strategic analysis |
| **Qwen3-Coder (30B)** | `qwen3-coder:30b` | ~19 GB | Apache 2.0 | Full-stack coding, debugging, & agentic tool use |
| **Gemma 4 (31B)** | `gemma4:31b` | ~20 GB | Gemma License | Multimodal (vision/audio), writing, & daily assistant |

*Total combined footprint: ~82 GB — meaning all three models can fit inside your 128 GB memory pool simultaneously!*

### Model 1: DeepSeek-R1 (70B) — Deep Reasoning & Logic
DeepSeek-R1 uses chain-of-thought reinforcement learning to "think" through complex problems step-by-step before answering. At 70B parameters, it rivals top proprietary cloud models for research, mathematics, and architecture planning.
```bash
ollama pull deepseek-r1:70b
```

### Model 2: Qwen3-Coder (30B) — Software Engineering & Agents
Built specifically for software development, Qwen3-Coder features a 256K context window and high-speed Mixture-of-Experts (MoE) inference. It excels at repository-wide refactoring, writing clean code, and acting as a local coding agent (compatible with Cline, Continue, or Roo Code in VS Code).
```bash
ollama pull qwen3-coder:30b
```

### Model 3: Gemma 4 (31B) — Multimodal Vision, Audio & General Chat
Google's flagship open-weight workstation model brings native multimodal understanding (text, images, and audio) alongside fast, articulate general-purpose reasoning and multilingual support.
```bash
ollama pull gemma4:31b
```

---

## 6. Installing a Web UI (Open WebUI)

While you can chat with your models in the terminal, **Open WebUI** gives you a sleek, self-hosted ChatGPT-like interface where you can switch between your three models, upload documents (RAG), and analyze images.

1. **Install Docker (if not already present on DGX OS):**
   ```bash
   curl -fsSL https://get.docker.com | sh
   sudo usermod -aG docker $USER
   newgrp docker
   ```

2. **Launch Open WebUI connected to your local Ollama instance:**
   ```bash
   docker run -d \
     --network=host \
     -v open-webui:/app/backend/data \
     -e OLLAMA_BASE_URL=http://127.0.0.1:11434 \
     --name open-webui \
     --restart always \
     ghcr.io/open-webui/open-webui:main
   ```

3. **Access your Local AI Portal:**
   Open your browser and navigate to:
   ```text
   http://localhost:8080
   ```
   Create your local admin account (stored 100% locally on your Dell Spark) and select **DeepSeek-R1**, **Qwen3-Coder**, or **Gemma 4** from the top-left model dropdown!

---

## 7. Connecting Two Dell Sparks (Dual-Node Clustering)

If you own **two Dell Spark workstations**, you can link them directly together via their rear **NVIDIA ConnectX-7 (QSFP) high-speed ports**. This combines their resources into a **256 GB unified memory pool**, allowing you to run massive frontier models (such as 235B+ or 405B parameter models) or load-balance multiple models across both nodes.

### Step 1: Physical Cable Connection
1. Power down both Dell Spark units.
2. Plug a **QSFP28 / QSFP56 Direct Attach Copper (DAC) cable** into the rear QSFP port on **Spark Node 1** and connect the other end to the QSFP port on **Spark Node 2**.
3. Ensure both units are also connected to your standard router/switch via Ethernet for internet access and management, then power both machines on.

### Step 2: Configure Static Point-to-Point Networking
Identify the high-speed ConnectX network interface name (usually `enp1s0f0np0` or `ibp1s0`) on both machines using `ip a`, then assign static IPs on a dedicated private subnet so traffic flows directly over the QSFP cable.

* **On Spark Node 1 (Primary):**
  ```bash
  sudo nmcli con add type ethernet ifname <QSFP_INTERFACE> con-name spark-link ip4 10.10.10.1/24
  sudo nmcli con up spark-link
  ```

* **On Spark Node 2 (Worker):**
  ```bash
  sudo nmcli con add type ethernet ifname <QSFP_INTERFACE> con-name spark-link ip4 10.10.10.2/24
  sudo nmcli con up spark-link
  ```

* **Test the high-speed link from Node 1:**
  ```bash
  ping -c 4 10.10.10.2
  ```

### Step 3: Set Up Passwordless SSH Between Nodes
Distributed inference engines require Node 1 to launch processes on Node 2 without password prompts.

1. **On Node 1, generate an SSH key and copy it to Node 2:**
   ```bash
   ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
   ssh-copy-id <username>@10.10.10.2
   ```

2. **Verify passwordless login:**
   ```bash
   ssh <username>@10.10.10.2 hostname
   ```

### Step 4: Choose Your Dual-Spark Workload Mode

#### Option A: Split-Model Load Balancing (Using Ollama + Open WebUI)
Run heavy reasoning models on Node 1 and coding/multimodal models on Node 2, then combine them into a single unified Open WebUI interface:
1. On **Node 2**, expose Ollama on the high-speed link by editing `sudo systemctl edit ollama.service` and adding:
   ```ini
   [Service]
   Environment="OLLAMA_HOST=0.0.0.0:11434"
   ```
   Then run `sudo systemctl restart ollama`.
2. In **Open WebUI** on Node 1, go to **Admin Panel → Settings → Connections → Ollama**, click **`+` (Add Connection)**, and enter `http://10.10.10.2:11434`. Open WebUI will automatically aggregate models from both machines!

#### Option B: Tensor Parallelism for 200B+ Models (Using `llama.cpp` RPC)
To split a single massive model (like **DeepSeek-V3 / R1 671B quantized** or **Llama-3.1 405B**) across all **256 GB of combined memory**, use `llama.cpp` with RPC enabled:
1. **On Node 2 (Start the RPC Memory Server):**
   ```bash
   ./build/bin/rpc-server -H 10.10.10.2 -p 50052
   ```
2. **On Node 1 (Launch inference spanning both Sparks):**
   ```bash
   ./build/bin/llama-server \
     -m /path/to/massive-model.gguf \
     --rpc 10.10.10.2:50052 \
     -ngl 99 \
     --host 0.0.0.0 --port 8081
   ```
   *Both Sparks will now pool their Blackwell tensor cores and 256 GB unified memory to serve the model as one unified system.*

---

## 8. Connecting Open WebUI to Microsoft Entra ID (SSO)

If you are deploying your Dell Spark for a team or organization, you can integrate **Microsoft Entra ID (formerly Azure AD)** so users can log in seamlessly with their Microsoft 365 accounts and MFA.

> **Why an HTTPS Endpoint Is Required:** Microsoft Entra ID strictly rejects plain `http://` redirect URIs on local VLAN IP addresses (such as `http://192.168.1.50:8080`). If your Dell Spark runs on an internal VLAN with **outbound internet access** and no public IP, inbound port forwarding, or local TLS certificate, **Cloudflare Tunnel (`cloudflared`)** solves this cleanly by creating an outbound-only encrypted tunnel to Cloudflare's edge and providing a browser-trusted `https://` domain.

---

### Part A: Exposing Local Open WebUI via Cloudflare Tunnel (`cloudflared`) on Ubuntu 24.04

#### Prerequisites for Part A
* A Cloudflare account with a domain whose DNS is managed by Cloudflare.
* Outbound internet access on TCP `443` and TCP/UDP `7844` from your Ubuntu 24.04 server.
* Open WebUI running locally on port `8080`.

#### Step 1: Verify Open WebUI Responds Locally
Run on your Ubuntu 24.04 server to confirm Open WebUI is reachable locally:
```bash
curl -I http://127.0.0.1:8080
```
*Verification:* Returns `HTTP/1.1 200 OK` (or a redirect to `/auth`).

#### Step 2: Add the Official Cloudflare APT Repository on Ubuntu 24.04
Install the repository signing key and add Cloudflare's `any main` suite (recommended by Cloudflare for Ubuntu 24.04 Noble):
```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-public-v2.gpg | sudo tee /usr/share/keyrings/cloudflare-public-v2.gpg >/dev/null

echo "deb [signed-by=/usr/share/keyrings/cloudflare-public-v2.gpg] https://pkg.cloudflare.com/cloudflared any main" | sudo tee /etc/apt/sources.list.d/cloudflared.list

sudo apt update
apt-cache policy cloudflared
```
*Verification:* `apt-cache policy cloudflared` displays an installation candidate from `https://pkg.cloudflare.com/cloudflared`.

#### Step 3: Install `cloudflared`
```bash
sudo apt install -y cloudflared
cloudflared --version
```
*Verification:* Prints the installed `cloudflared` version string without errors.

#### Step 4: Create the Tunnel in Cloudflare Zero Trust
1. Log in to the [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com).
2. Navigate to **Networks → Tunnels** (or **Access → Tunnels**) and click **Create a tunnel**.
3. Select **Cloudflared** as the connector type, name your tunnel (e.g., `dell-spark-internal`), and click **Save tunnel**.
4. Under **Choose your environment**, select **Debian** and your CPU architecture (`amd64` or `arm64` — verify on your server with `dpkg --print-architecture`).
5. Copy the installation command containing your tunnel token (it looks like `sudo cloudflared service install <YOUR_TUNNEL_TOKEN>`).

#### Step 5: Install and Enable the `cloudflared` Systemd Service
Run the token install command from Step 4 on your Ubuntu 24.04 server:
```bash
sudo cloudflared service install <YOUR_TUNNEL_TOKEN>
sudo systemctl enable --now cloudflared
sudo systemctl status cloudflared --no-pager
```
*Verification:* The service status reports `active (running)` and the connector status in the Cloudflare Zero Trust dashboard turns **Healthy**.

#### Step 6: Map Your HTTPS Hostname to Local Open WebUI
1. In the Cloudflare dashboard under your tunnel's **Public Hostname** tab, click **Add a public hostname**:
   * **Subdomain:** `spark-ai`
   * **Domain:** `yourdomain.com` *(creates `https://spark-ai.yourdomain.com`)*
   * **Service Type:** `HTTP`
   * **URL:** `127.0.0.1:8080`
2. Click **Save hostname**. Cloudflare automatically creates the proxied DNS CNAME record.
3. *(Recommended)* In **Zero Trust → Access → Applications**, optionally restrict access by corporate/home IP ranges so only authorized networks can reach the tunnel URL.
4. Open `https://spark-ai.yourdomain.com` in a browser and verify Open WebUI loads over valid HTTPS before proceeding to Entra ID.

---

### Part B: Registering the App in Microsoft Entra ID

1. Sign in to the [Microsoft Entra Admin Center](https://entra.microsoft.com).
2. Navigate to **Identity → Applications → App registrations** and click **+ New registration**.
3. Configure the registration:
   * **Name:** `Dell Spark Open WebUI`
   * **Supported account types:** *Accounts in this organizational directory only (Single tenant)*
   * **Redirect URI:** Select **Web** (do *not* select SPA) and enter:
     ```text
     https://spark-ai.yourdomain.com/oauth/microsoft/callback
     ```
4. Click **Register**.
5. On the **Overview** page, copy and save:
   * **Application (client) ID**
   * **Directory (tenant) ID**
6. Go to **Certificates & secrets → Client secrets → + New client secret**, create a secret, and **copy the secret `Value` immediately** (it will not be shown again).
7. Go to **Token configuration → + Add optional claim**:
   * Select **ID** token type, check **`email`**, and click **Add** (grant Microsoft Graph permission if prompted). *Open WebUI requires the `email` claim to match and create user profiles.*
8. Go to **API permissions** and verify that `User.Read`, `openid`, `profile`, and `email` (Microsoft Graph Delegated) are present.

---

### Part C: Updating the Open WebUI Docker Container

Stop and remove your existing Open WebUI container (your chat history and database remain safe inside the `open-webui` Docker volume), then relaunch it with your HTTPS domain and Entra ID environment variables:

```bash
docker stop open-webui && docker rm open-webui

docker run -d \
  --network=host \
  -v open-webui:/app/backend/data \
  -e OLLAMA_BASE_URL=http://127.0.0.1:11434 \
  -e WEBUI_URL="https://spark-ai.yourdomain.com" \
  -e ENABLE_OAUTH_SIGNUP="true" \
  -e ENABLE_LOGIN_FORM="true" \
  -e OAUTH_MERGE_ACCOUNTS_BY_EMAIL="true" \
  -e MICROSOFT_CLIENT_ID="<YOUR_APPLICATION_CLIENT_ID>" \
  -e MICROSOFT_CLIENT_SECRET="<YOUR_CLIENT_SECRET_VALUE>" \
  -e MICROSOFT_CLIENT_TENANT_ID="<YOUR_DIRECTORY_TENANT_ID>" \
  -e MICROSOFT_REDIRECT_URI="https://spark-ai.yourdomain.com/oauth/microsoft/callback" \
  -e MICROSOFT_OAUTH_SCOPE="openid profile email User.Read" \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

*Tip:* Open `https://spark-ai.yourdomain.com` in an incognito browser window and click **Continue with Microsoft** to verify SSO login. Once verified, you can set `-e ENABLE_LOGIN_FORM="false"` to enforce Microsoft SSO exclusively while keeping your initial admin account linked by email.

---

## 9. Connecting the Open MobileUI App (iOS & Android)

You can chat with the AI models running on your Dell Spark from your smartphone using **Open MobileUI**, a free, open-source native client built specifically for Open WebUI (supporting voice mode, camera/photo uploads, reasoning collapse, and Microsoft SSO).

### Step 1: Ensure Network Reachability from Your Phone
Your smartphone needs a network path to your Dell Spark's Open WebUI server:
* **Cloudflare Tunnel HTTPS Domain (Recommended — Works Anywhere + Supports Entra ID SSO):** Use `https://spark-ai.yourdomain.com` from Part A above.
* **Local Wi-Fi Only (Local Login):** Ensure your phone is on the same Wi-Fi/LAN as your Dell Spark and use `http://<DELL_SPARK_LOCAL_IP>:8080` (find your IP with `hostname -I`).
* **Private VPN Overlay:** Use **Tailscale** (`curl -fsSL https://tailscale.com/install.sh | sh` on your Dell Spark + Tailscale app on your phone) and connect via `http://100.x.y.z:8080`.

### Step 2: Install Open MobileUI on iOS or Android
* **iOS (iPhone / iPad):** Open the **Apple App Store**, search for **Open MobileUI** (published by Ronas IT), and tap **Get**.
* **Android:** Open the **Google Play Store**, search for **Open MobileUI** (`com.open.web.ui`), and tap **Install**.

### Step 3: Connect the App to Your Dell Spark
1. Launch **Open MobileUI** on your smartphone.
2. On the server connection screen, enter your Dell Spark's Open WebUI address:
   * HTTPS / Cloudflare Tunnel example: `https://spark-ai.yourdomain.com`
   * Local LAN example: `http://192.168.1.50:8080`
   * Tailscale IP example: `http://100.x.y.z:8080`
3. Tap **Connect**.
4. **Sign In:**
   * If using **Microsoft Entra ID**, tap **Continue with Microsoft** to authenticate via SSO (including Microsoft Authenticator MFA).
   * If using a local account, enter your Open WebUI email and password.
5. Tap the **Model Selector** at the top of the chat screen to switch between **DeepSeek-R1 (70B)**, **Qwen3-Coder (30B)**, and **Gemma 4 (31B)** directly from your phone!

---

## 10. Managing & Switching Models

Use these everyday terminal commands to manage your local AI library:

* **List all installed models:**
  ```bash
  ollama list
  ```

* **See which models are currently loaded in memory:**
  ```bash
  ollama ps
  ```

* **Chat with a model directly in the terminal:**
  ```bash
  ollama run qwen3-coder:30b
  ```
  *(Type `/bye` to exit the terminal chat).*

* **Remove a model to free up SSD space:**
  ```bash
  ollama rm <model-name>
  ```

---

## 11. Troubleshooting & Performance Tips

* **Monitor Unified Memory Usage:** Run `watch -n 1 nvidia-smi` or `htop` in a separate terminal tab while prompting to observe memory allocation and GPU utilization.
* **Verify High-Speed Link Speed (Dual-Spark):** Run `ethtool <QSFP_INTERFACE> | grep Speed` to verify your DAC cable is negotiating at full `100000Mb/s` or `200000Mb/s`.
* **Cloudflare Tunnel Connection Issues:** Check daemon logs with `sudo journalctl -u cloudflared -n 50 --no-pager` and verify your VLAN firewall permits outbound TCP `443` and TCP/UDP `7844`.
* **Updating `cloudflared` on Ubuntu 24.04:** Because `cloudflared` is installed via APT, update it with standard system updates rather than `cloudflared update`:
  ```bash
  sudo apt update && sudo apt install --only-upgrade cloudflared
  sudo systemctl restart cloudflared
  ```
* **Entra ID `email` Claim Missing:** If SSO login fails with an email error, double-check that the user's **Mail** field is populated in Entra ID → Users and that the optional `email` ID token claim is enabled in your App Registration.
* **Thermal Management:** During sustained 70B+ model inference, keep the workstation(s) in a cool room and avoid stacking objects on top of the aluminum chassis.
