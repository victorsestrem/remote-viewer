# Remote Viewer: Case Study

> A self-hosted remote-access platform for my own machines, an audited fork of open-source projects (RustDesk), in production for my own use: a desktop client in Rust and Flutter, an ID and relay server, and a web panel. The code was audited before any change (security review of the fork), connections fail closed without a valid key, and every security finding has an ID and a retest.
> **Source code is private.** This repository documents the project; a walkthrough with sanitized demo data is available on request.

![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)

**Stack:** Rust and Flutter desktop client (macOS and Windows), Rust ID/rendezvous and relay servers, a Laravel web panel with 2FA, Docker, Nginx, a small Linux VPS.

**Credits:** this is an audited fork. The client comes from [RustDesk](https://github.com/rustdesk/rustdesk) (AGPL-3.0) and the panel and server setup from the cortendesk project. The numbers below are about my changes, audits and measurements, not about the size of the upstream code.

**Status:** in production for my own use (personal, not sold to clients). 290 commits since November 12, 2026.

## The problem

I needed remote access to my own Macs and Windows machines across different networks, without sending sessions through a third-party service and without paying per seat. Open-source remote-desktop software solves most of it, but running someone else's client and server with full control of my machines means trusting code I had not read.

## What I built

- **Audit first, change later.** Before modifying anything, three audits: the panel and server (no malicious code found; I compile the server myself), the client (no backdoor found; two high findings to fix in the fork), and performance under load.
- **Fail closed.** Without a valid server key the client refuses to connect instead of falling back to an unencrypted session. Direct connections by IP are refused; the client only talks to my own server, whose address and public key are fixed at build time.
- **My own signing for macOS.** A self-made certificate kept stable across versions, so Screen Recording and Accessibility permissions survive updates without a paid Apple developer account (tested by switching versions back and forth).
- **Reduced surface.** Single sign-on, role management, share links and camera were switched off; unused panel menus were hidden.
- **Server hardening.** Only the needed ports are open, per-IP and global connection limits, rate limits on new connections, limited log sizes, file permissions tightened inside the container.

## Technical decisions and trade-offs

**Fork instead of writing from scratch.** Remote desktop with NAT traversal is years of work; the fork gets there in weeks.
*Trade-off:* I own the security of code written upstream by others, which is why the audit came first and why upstream updates need review before merging.

**A small VPS as the meeting point.** Machines on different networks need a server to find each other. A temporary mesh VPN worked as a bridge at first and was retired once the client refused anything but my own server.
*Trade-off:* a public server is an attack surface, so it went through the same QA and retest process as any client system.

**Accept documented residual risks.** Some findings stay open by decision, with the reason written down (for example, a library version that cannot move until the client's Rust toolchain moves).
*Trade-off:* the report shows open items, and that is more honest than a clean list.

## Results

- **Panel load test (k6):** 500 simulated devices in session with no errors, p95 latency of 21.5 ms (MySQL, 2 CPU cores).
- **Memory on a 1 GB VPS:** about 100 MiB idle and 291 MiB in the worst case measured (500 devices in session).
- **72 findings tracked with IDs across 5 QA reports**, each one retested in the next round with proof.
- **Connection saturation test:** a test I ran myself in a lab environment, simulating 3 clients opening 25,000 connections each (75,000 in total); the connection limits refused the excess and the server stayed up.

## Limits, stated honestly

- It serves my own machines. It is not a product and has no customers.
- macOS and Windows only; Linux, Android and iOS are out of scope.
- Some findings stay open by documented decision; the reports keep them listed with the reason.
- No IPs, keys or raw audit reports are published here.

## My role

I chose the base projects, ran the audits, made the security and branding changes in the fork, set up the server, and ran the load tests, working with Claude Code and Cursor.

---
Built by **Victor Sestrem** · [LinkedIn](https://www.linkedin.com/in/victor-sestrem/) · victor-sestrem@hotmail.com
