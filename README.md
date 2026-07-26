# ROP Screening Device

A low-cost neonatal retinal screening device built to expand ROP (Retinopathy of Prematurity) screening access in regions with limited ophthalmological infrastructure — for under $500, versus $20,000+ for commercial alternatives.

## Motivation

Retinopathy of Prematurity can cause irreversible blindness in premature infants if not caught early, but screening requires specialized retinal imaging equipment that's inaccessible in many regions. This project builds a portable, affordable imaging system to close that gap.

## System Overview

The device pairs a Raspberry Pi Zero 2W (with a 64MP camera sensor) with a Python/Qt desktop application, connected over USB. The Pi handles live preview streaming and high-resolution image capture; the desktop app handles the clinical workflow — patient management, live camera preview, capture triggering, and image review.

**Architecture:**
- `camera_daemon.py` — runs on the Pi; serves an MJPEG preview stream over HTTP, listens for capture/control commands over a CDC ACM serial connection, and handles full-resolution (48MP) still capture
- Desktop app (`main.py`, `device_manager.py`, QML UI) — Qt-based clinical interface; manages the serial connection to the Pi, receives captured images over TCP, and drives the capture workflow
- `receive_image.py` — receives raw sensor data from the Pi and applies a full ISP pipeline (black level correction, lens-shading correction, AWB, color correction, gamma) when hardware JPEG encoding isn't used

## Key Technical Highlights

- **4x increase in image resolution** (12MP → 48MP) on the same memory-constrained Raspberry Pi Zero 2W, achieved by redesigning the capture pipeline around asynchronous kernel memory (CMA) management and a new USB image transfer architecture — eliminating a hard out-of-memory ceiling that previously capped resolution
- **Parallelized capture pipeline** — JPEG encoding and camera-mode restoration run concurrently in separate threads rather than sequentially, reducing total per-capture latency
- Full clinical workflow UI (patient management, live preview, capture, review) built in Python/Qt, kept responsive throughout high-resolution acquisition

## Tech Stack

- **Embedded/Pi:** Python, picamera2, threading, raw CSI-2 sensor interfacing
- **Desktop:** Python, PySide6/Qt, QML
- **Communication:** USB CDC ACM (serial control), TCP (image transfer), HTTP/MJPEG (live preview)

## Collaboration

Built as a team project by Clin Vadakkal Shaiju, Teo Kakabadze, Alisha Sankhe and Samer Marmash as part of the Rice University's EDES 200, in collaboration with Thorlabs and Edmund Optics, who provided optical components. 
