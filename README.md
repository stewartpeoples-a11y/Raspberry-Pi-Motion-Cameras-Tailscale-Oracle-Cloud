# Raspberry Pi Motion Cameras + Tailscale + Oracle Cloud (Always Free)

## Overview
A reliable, low-maintenance home security camera setup using two Raspberry Pi 3s with USB cameras, a free Oracle Cloud instance ( https://www.oracle.com/uk/cloud/free/) , Tailscale (https://tailscale.com/) for zero-config VPN, and MediaMTX (https://github.com/bluenviron/mediamtx/) for lightweight RTSP streaming, motion (https://motion-project.github.io/) for motion detection. 

This replaced my old setup (Pi + motion + rclone → Google Drive) that was slow on the SD card and hogging CPU.

## Why I changed
- Running motion + image processing + rclone on the Pis themselves was very CPU intensive when motion was detected.
- Slow uploads and the odd SD card corruption  
- Wanted a live view and instant notifications on my phone from anywhere in the world

## Current Setup

### Raspberry Pis (x2)
- Both running MediaMTX see (https://github.com/bluenviron/mediamtx) for details of how to install and setup 
- Tailscale client running at boot

### Oracle Cloud Always-Free AMD instance
- Runs everything:
  - Two Motion daemons (one per camera)
  - Home Assistant (in Docker) for notifications, live view, and smart-home control
  - Stores all snapshots and videos
- Tailscale node + exit node + subnet router

### Networking – Tailscale magic
All devices (Pis, cloud server, my phone) are on the same Tailscale network.

Key Tailscale command run at boot on each Pi:
```bash
tailscale up --accept-routes=true --advertise-exit-node --advertise-routes=192.168.0.0/24
```
### Motion.conf
Changed these two lines, rtsp points to ip of one of the Pis and the on_event_start sends message to Home Assitant
```bash
netcam_url rtsp://100.93.91.75:8554/cam
on_event_start curl -X POST -H "Content-Type: application/json" -d '{ "message": "Motion Detected" }' http://127.0.0.1:8123/api/webhook/motion    
```
