# [App Name]
> Agricultural monitoring & early detection system
COMP2850 - Group 1 Project

## Problem:
- Pest and disease outbreaks cause major yield losses for small-scale farmers. By the time a problem is visible, it has often already spread. Existing precision agriculture tools are unaffordable and too technical for everyday users.

## Key Features:
1. **Live Sensor Data:** Temperature, humidity, leaf wetness, light, vibration and pest trap counts, updated in real time per field site.
2. **Trend Graphs:** Tap any data card to see historical trends with a rolling average, so users see direction, not just current readings.
3. **Plant Scanner:** Camera-guided scan for on-the-spot plant diagnosis with a plain-language result and recommended next action.


### Value to users:
* Mobile-first for field conditions: large tap targets, minimal text, works on a smartphone while inspecting crops
* Covers the whole supply chain: farmers, shop owners, distribution managers and researchers
* Handles patchy LoRaWAN connectivity gracefully: designed for rural field environments
* Affordable open alternative to expensive commercial precision agriculture platforms

### How it works:
* Mobile-first for field conditions: large tap targets, minimal text, works on a smartphone while inspecting crops
* Covers the whole supply chain: farmers, shop owners, distribution managers and researchers
* Handles patchy LoRaWAN connectivity gracefully: designed for rural field environments
* Affordable open alternative to expensive commercial precision agriculture platforms

### System Architecture:
* _LoRaWAN sensors → CSV data layer (Python + pandas) → Logic layer (SQLite) → Kivy mobile app_