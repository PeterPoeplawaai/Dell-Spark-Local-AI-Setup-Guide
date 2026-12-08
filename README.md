# Dell Spark Local AI Guide: Models, Clustering, Entra ID SSO & Open MobileUI

A practical end-to-end guide to setting up a **Dell Spark** workstation for local AI inference, installing top free open-weight models, clustering two units, enabling **Microsoft Entra ID** single sign-on in **Open WebUI**, and connecting **Open MobileUI** on iOS and Android.

---

## Index

1. [Unboxing & Initial Hardware Setup](#1-unboxing--initial-hardware-setup)
2. [Base OS, GPU/Memory & Container Runtime](#2-base-os-gpumemory--container-runtime)
3. [Installing Three Top Free AI Models](#3-installing-three-top-free-ai-models)
4. [Deploying Open WebUI](#4-deploying-open-webui)
5. [Connecting Two Dell Sparks (Dual-Node Setup)](#5-connecting-two-dell-sparks-dual-node-setup)
6. [Microsoft Entra ID SSO for Open WebUI](#6-microsoft-entra-id-sso-for-open-webui)
7. [Connecting Open MobileUI (iOS & Android)](#7-connecting-open-mobileui-ios--android)
8. [Verification & Common Troubleshooting](#8-verification--common-troubleshooting)

---

## 1. Unboxing & Initial Hardware Setup

1. **Inspect hardware and accessories:** Unbox the Dell Spark, power supply, network/high-speed interconnect cables, and quick-start documentation.
2. **Place with clear airflow:** Position on a flat surface with unrestricted intake and exhaust clearance.
3. **Connect power and network:** Plug in power, Ethernet (management/LAN), and display/KVM or connect over SSH once online.
4. **Power on and complete initial setup:** Boot the system, apply firmware/OS updates, and record the assigned local IP address (`ip addr show`).

---

## 2. Base OS, GPU/Memory & Container Runtime

Update packages and verify hardware resources before pulling models:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git ca-certificates gnupg jq
free -h
