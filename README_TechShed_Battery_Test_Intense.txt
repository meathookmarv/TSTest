Tech Shed Moderate+ Battery Test (Intense)
====================================

Files:
- tech_shed_battery_test_intense.html  -> Open this file in the phone's browser
- TechShedTest.mp4 / TechShedTest.mov  -> (Optional, recommended) Bright SDR 1080p60 video with this exact name

How to run:
1) Copy both files to the phone's local storage (same folder).
2) Set brightness to 200–300 lux, disable auto brightness. Lock refresh to 60 Hz (or max for a "performance" variant).
3) Volume 50% on speakers. Wi‑Fi ON. Mobile data per your protocol. DND OFF.
4) Charge to 100%, settle 5–10 min.
5) Open tech_shed_battery_test_intense.html, tap Start, then Fullscreen. Leave until power‑off.
6) Record total runtime.

Cycle (≈19 minutes per loop):
- 6 min video playback
- 8 min auto‑scrolling feed (ping‑pong pattern)
- 3 min heavy canvas animation (GPU-ish)
- 1 min CPU burst (short calculation loop)
- 1 min idle
Loops forever.

This variant drains faster than the standard moderate test while staying realistic and repeatable.
