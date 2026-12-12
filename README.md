================================================================================
NOVASQUAD — SMART HOME DIGITAL METER & 3D ARCHITECTURAL ENERGY MONITOR
================================================================================

1. PROJECT OVERVIEW
--------------------------------------------------------------------------------
VillaGrid 3D is an interactive, zero-dependency 3D architectural smart home 
energy telemetry simulator and bi-directional DLMS digital smart meter monitor. 

Built inside a single self-contained HTML file using Three.js (WebGL) and HTML5 
Canvas, it transforms abstract kilowatt-hour (kWh) utility numbers into a 
tactile, spatial G+1 cutaway smart villa. Users can click directly on 3D 
appliances inside the rooms or toggle circuit breakers on the control panel to 
observe real-time power flow, grid import/export states, electrical parameters 
(Voltage, Current, Power Factor, Frequency), and live billing telemetry.


2. PROBLEM STATEMENT & SOLUTION
--------------------------------------------------------------------------------
The Problem:
Traditional smart meters and utility dashboards display static numbers or dense 
spreadsheets, making it difficult for homeowners to intuitively understand 
which appliances drive peak demand or how rooftop solar generation offsets 
grid consumption in real time.

Our Solution:
VillaGrid 3D bridges spatial architecture and IoT energy metering:
- Visualizes live energy conduits pulsing between the courtyard smart meter, 
  rooftop 4kW Solar PV array, and 7 household/EV loads.
- Synchronizes a 3D physical meter LCD screen on the villa's front pillar with 
  a high-precision digital DLMS-CAT6 console and a 60-second rolling telemetry 
  graph.
- Works offline/instantly in any modern browser with an automatic 2D SVG 
  architectural fallback if WebGL is unavailable.


3. KEY FEATURES
--------------------------------------------------------------------------------
[A] Interactive 3D G+1 Architectural Cutaway Villa (Three.js)
    - Ground Floor: Living Lounge (65" OLED Smart TV, animated BLDC Ceiling Fan) 
      and Modular Kitchen (Double-Door Refrigerator, glowing Induction Cooktop).
    - First Floor: Master Bedroom (1.5T Inverter Split AC with animated cool 
      airflow particles) and Attached Bath (Storage Water Geyser).
    - Covered Carport: Parked Electric Vehicle connected to a 7.4kW EV Wallbox 
      Charger.
    - Terrace Roof: 4kW Monocrystalline Solar PV Array with an animated "Lift 
      Roof" cutaway toggle for unobstructed top-down inspection.

[B] Bi-Directional DLMS-CAT6 Digital Smart Meter Console
    - Real-time switching between GRID IMPORT (+P) and SOLAR EXPORT (-P).
    - Live calculation of Cumulative Energy (kWh), Net Power (kW), Voltage (V), 
      Current (A), Power Factor (PF), Grid Frequency (Hz), and Session Cost 
      (calculated at ₹7.50/unit).
    - Dynamic impulse LED blinking rate proportional to live power draw.
    - Simulation Speed Toggle (1x Real-Time vs. 60x Fast-Tick Demo Mode).

[C] Dynamic Lighting & Solar Ambience Engine
    - Morning Sun: 100% Solar PV output (3.20 kW generation).
    - Golden Courtyard: 75% Solar PV output (2.40 kW) with warm dusk shadows.
    - Cozy Evening Lounge: 0% Solar PV output (0.00 kW) with warm interior 
      lighting and full grid import behavior.

[D] Telemetry Graph, Event Log & Camera Presets
    - 60-second rolling HTML5 Canvas chart plotting Load (kW), Solar PV (kW), 
      and Net Grid Power (kW) at 1Hz.
    - Timestamped Smart Meter Event Log recording every appliance switch and 
      ambience change.
    - 5 Smooth-Interpolated Camera Presets (Full Villa, Digital Meter Close-Up, 
      Living & Kitchen, 1st Floor Bedroom, EV Carport) + full OrbitControls.


4. TECH STACK & ARCHITECTURE
--------------------------------------------------------------------------------
- Core Engine: Vanilla JavaScript (ES6+) centralized reactive state engine
- 3D Rendering: Three.js (r128) + OrbitControls + Raycasting + CanvasTexture
- 2D Telemetry & Fallback: HTML5 2D Canvas (Rolling Chart & 3D Meter LCD) + 
  Interactive SVG Architectural Cutaway Fallback
- Styling & Typography: Tailwind CSS (CDN), Inter & JetBrains Mono fonts
- Deployment Footprint: 100% Single-File Architecture (Zero build step required)


5. HOW TO RUN / DEMO INSTRUCTIONS
--------------------------------------------------------------------------------
Option 1 — Instant Local Launch:
  1. Download `smart_home_digital_meter_energy_monitor.html`.
  2. Double-click the file to open it in any modern web browser (Chrome, Edge, 
     Firefox, Safari). No Node.js, npm, or backend server is required.

Option 2 — Local HTTP Server (Optional):
  1. Run `python3 -m http.server 8080` in the project directory.
  2. Open `http://localhost:8080/smart_home_digital_meter_energy_monitor.html`.

Recommended 60-Second Hackathon Judge Walkthrough:
  1. Start in "Morning Sun" mode and click "60x" on the Smart Meter top bar to 
     accelerate kWh integration and session cost tracking.
  2. Click "Digital Meter Close-Up" (Camera 02) to see the live 3D LCD screen 
     on the courtyard pillar update in sync with the right-hand console.
  3. Toggle the "7.4kW EV Wallbox Charger" ON to watch the meter flip from 
     SOLAR EXPORT (-P) to GRID IMPORT (+P), voltage droop realistically, and 
     orange power pulses race toward the carport.
  4. Click "Lift Roof" and switch ambience to "Cozy Evening" to demonstrate 
     zero-solar night load behavior.


6. FUTURE SCOPE
--------------------------------------------------------------------------------
- Integration with real MQTT / Home Assistant / ESP32 PZEM-004T smart meter 
  hardware streams via WebSockets.
- Time-of-Day (ToD) dynamic utility tariff schedules and automated peak-load 
  shedding recommendations.
- Exportable CSV/JSON energy audit reports for homeowners and microgrid planners.

================================================================================
