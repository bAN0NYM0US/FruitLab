# FruitLab

> Built for Homelab, Local AI, & Gaming.

![FruitLab Banner](https://i.imgur.com/GTYdYXY.png)

# FruitLab

> Turn macOS and iOS/iPadOS into an always-on homelab, local AI node, development workstation, and gaming setup.

[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-black?style=flat-square&logo=apple)](https://www.apple.com/mac/)
[![iOS](https://img.shields.io/badge/iOS-Companion%20%26%20Control-007AFF?style=flat-square&logo=apple)](https://www.apple.com/ios/)
[![Homebrew](https://img.shields.io/badge/Homebrew-Brewfile%20Ready-FBB040?style=flat-square&logo=homebrew)](https://brew.sh/)
[![YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@YOUR_CHANNEL)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/YOUR_INVITE_CODE)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

---

## Table of Contents

- [Overview](#-overview)
- [Hardware & Architecture](#-hardware--architecture)
- [Pillars](#️-pillars)
  - [Homelab & Networking](#homelab--networking)
  - [Local AI](#local-ai)
  - [Coding & DevOps](#coding--devops)
  - [Gaming & Streaming](#gaming--streaming)
- [App Catalog](#-app-catalog)
  - [Mac App Store](#mac-app-store)
  - [Homebrew (CLI & Casks)](#homebrew-cli--casks)
  - [Standalone Installers](#standalone-installers)
- [Quick Start](#-quick-start)
- [Repository Structure](#-repository-structure)
- [Roadmap](#-roadmap)
- [Contributing & Disclaimer](#-contributing--disclaimer)

---

## Overview

**FruitLab** documents how to get maximum utility out of Apple hardware without fighting the OS. Instead of treating a Mac strictly as a laptop or desktop client, this repository covers running self-hosted services, local inference workloads, containerized/local dev environments, and low-latency game streaming—paired with iPhone and iPad workflows for remote monitoring, control, and on-the-go access.

---

## Hardware & Architecture

Customize this section with your actual fleet and network layout:

| Role | Device | Specs / Notes | Uptime / Mode |
| :--- | :--- | :--- | :--- |
| **Primary Node / Server** | e.g., Mac mini / Mac Studio | e.g., M-series, 32GB+ Unified Memory, NVMe / NAS | 24/7 (Sleep prevented) |
| **Mobile Workstation** | e.g., MacBook Pro / MacBook Air | Local dev, portable AI testing, SSH/Tailscale client | On-demand |
| **Pocket & Tablet Control** | iPhone / iPad | Shortcuts, SSH, remote dashboards, Moonlight/Steam Link | Always-on / Mobile |

```text
[iPhone / iPad] ──(Tailscale / LAN)──► [macOS Host Node]
                                           ├── Homelab Services (Containers, DNS, Backups, Media)
                                           ├── Local AI Runtime (Unified Memory / MLX / Ollama)
                                           ├── Coding Stack (Editors, Runtimes, CLI, Git)
                                           └── Gaming (Native macOS, Translation Layers, Streaming)
