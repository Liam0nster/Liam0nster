I run Administration and IT for a restoration company, and I'm finishing an M.S. in
Digital Forensics with a concentration in penetration testing and reverse engineering.

Most of what's here started as something I needed and couldn't find, or something a class made me
curious enough to build.

## Projects

**[PyR0D](https://github.com/Liam0nster/PyR0D)** — Transparent allowlist gateway. Authorized sources
reach the protected resource; everything else gets routed into a tarpit that holds the connection open
indefinitely instead of dropping it, so a scanner never learns it was blocked. Python daemon reading
packets off netfilter NFQUEUE, managing iptables mangle and nat rules. Fails closed: if the daemon
dies, traffic drops rather than passes.

**[network-atlas](https://github.com/Liam0nster/network-atlas)** — Network diagram builder in a single
HTML file. No build step, no dependencies, no CDN calls. Open the file and diagram!

**[PyQt6-PDF-Organizer](https://github.com/Liam0nster/PyQt6-PDF-Organizer)** — Desktop app for
reordering, rotating, and merging PDFs. Python, PyQt6, PyMuPDF, pypdf. Built it because I wanted to try 
something locally run.

## Homelab

Two-node Proxmox cluster running Windows 11, Kali, and Ubuntu VMs for reverse engineering coursework
and OS-specific tooling, with Nginx Proxy Manager fronting internal services, test web servers, a
Kiwix offline knowledge server, and an RSS aggregator. Around it: a RAID 1 NAS, Pi-hole DNS on a
Pi Zero 2 W, and Home Assistant on a Pi 5.

Most of what I publish here gets broken in that lab first.

## What I work with

**Forensics and RE** — Autopsy, FTK Imager, REMnux, Cutter, Malcat, Detect It Easy, ProcMon, RegShot, INetSim, ALEAPP, iLEAPP

**Network** — Zeek, Snort, tcpdump, NetworkMiner, Wireshark, Nmap

**Systems** — Ubuntu, Proxmox, VMware, Python, SQL, Bash

## Elsewhere

I write at **[blog.liam0nster.com](https://blog.liam0nster.com)** about homelabbing, IT systems,
cybersecurity, digital forensics, and more.

I also run **Lusky Dev**, doing web hosting and development for a small set of clients.
