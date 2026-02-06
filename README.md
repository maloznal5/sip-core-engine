# Custom SIP Core (VoIP) Implementation

## 🚀 Overview
High-performance SIP client developed from scratch using **Raw Sockets** (no heavy libraries like PJSIP or Asterisk). Designed for low-latency audio streaming on constrained devices (Android/Termux/IoT).

## 🛠 Tech Stack
* **Core:** C++17 (Memory management, Buffer processing)
* **Logic:** Python 3.11 (AsyncIO orchestration)
* **Network:** UDP Raw Sockets, custom NAT traversal implementation
* **Media:** G.711 A-law encoding (Real-time conversion via FFmpeg pipe)

## ⚡ Key Features
* **Zero-Dependency:** Manual implementation of SIP 2.0 headers (INVITE, ACK, BYE).
* **Low Footprint:** <50MB RAM usage under load (100+ concurrent calls).
* **Failover:** Automatic gateway switching upon packet loss detection.

## 🔒 License
Proprietary software. Public repository contains architecture overview only.
