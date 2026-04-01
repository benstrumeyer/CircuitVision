# CircuitVision — Ideas

## Core Concept
AI-powered computer vision tool for electricians. Scan an electrical panel with your phone camera and get instant, actionable details.

## Feature Ideas

### Computer Vision Features
- **Panel ID** — snap a pic, instantly know the manufacturer, model, age, recall status
- **Breaker Mapping** — auto-generate a panel schedule from a photo (electricians hate doing this manually)
- **Wire Gauge Detection** — identify wire sizes from a photo
- **Code Violations** — flag obvious NEC (National Electrical Code) issues (double-tapped breakers, wrong wire gauge for amperage, etc.)
- **Load Calculation** — estimate total load vs panel capacity
- **Parts List Generation** — "you need X breakers, Y wire" based on what it sees
- **Job Documentation** — before/after photos with auto-generated notes for permits or clients
- **Label Printing** — generate panel labels from the scan
- **Conduit Fill Calculator** — snap a pic of conduit, it identifies size and tells you how many more wires you can pull through (NEC fill tables are annoying to look up)
- **Wire Color Code Reference** — scan a bundle of wires, identify what each color means for that specific system (residential vs commercial vs 3-phase)
- **Receptacle/Switch Wiring Guide** — point at an outlet or switch, get a wiring diagram overlay for that specific device
- **Voltage Drop Calculator** — input the run length and load, get wire size recommendations on the spot
- **Thermal Imaging Overlay** — if paired with a FLIR phone attachment, highlight hot spots and flag overloaded circuits

### Business / Documentation
- **Auto-generated Panel Schedules** — the #1 tedious task, scan and export as a PDF for permits
- **Estimate Builder** — scan existing work, auto-generate a materials list with pricing
- **Inspection Prep** — scan the panel before the inspector arrives, get a checklist of what might fail
- **Time Tracking per Job** — photo-based check-in/check-out at job sites
- **Client Reports** — auto-generate a professional report with annotated photos ("here's what I found, here's what I fixed")

### Safety
- **Arc Flash Risk Assessment** — identify panel characteristics and flag arc flash hazard levels
- **Recall Database** — scan a panel/breaker and instantly know if it's been recalled (Federal Pacific, Zinsco, etc.)
- **Lockout/Tagout Assistance** — identify which breakers to lock out for a specific circuit

### Training / Knowledge
- **Apprentice Mode** — scan anything, get an ELI5 explanation of what it is and how it works
- **NEC Code Lookup** — describe or photograph a situation, get the relevant code section
- **Troubleshooting Assistant** — "this outlet isn't working" → guided diagnostic steps based on what the camera sees

### B2B Angles
- Per-seat subscription for electrical companies
- Integration with estimating/invoicing tools
- Job history / documentation for compliance
- Training tool for apprentices

## Platform
- Mobile app (React Native / Expo)
- Backend MCP server for CV intelligence

## Status
🚧 Brainstorming phase
