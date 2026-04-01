# CircuitVision

AI-powered computer vision tool for electricians. Scan an electrical panel with your phone camera and get instant, actionable details — breaker specs, wiring info, load analysis, code compliance, and auto-generated documentation.

---

## Vision

CircuitVision is a **B2B tool for professional electricians**. Point your phone camera at an electrical box and get intelligent analysis. Built as an **MCP (Model Context Protocol) tool** — the CV engine integrates into any AI assistant workflow, so electricians get conversational answers about what they're looking at.

**The killer feature:** Auto-generated panel schedules from a photo. This is the #1 tedious task electricians hate doing manually — scan the panel, export a PDF for permits.

---

## Computer Vision Features

### Panel Identification
- Snap a pic → instantly get manufacturer, model, age, recall status
- **Recall database** — scan a panel/breaker and know if it's been recalled (Federal Pacific, Zinsco, etc.)

### Breaker Mapping
- Auto-generate a **panel schedule** from a photo
- Identify each breaker, its amperage, and circuit assignments
- Export as PDF for permits

### Wiring Analysis
- **Wire gauge detection** — identify wire sizes from a photo
- **Wire color code reference** — scan a bundle of wires, identify what each color means for that specific system (residential vs commercial vs 3-phase)
- Connection quality assessment

### Code Compliance
- Flag potential **NEC (National Electrical Code) violations**
- Double-tapped breakers, wrong wire gauge for amperage, etc.
- **Inspection prep** — scan the panel before the inspector arrives, get a checklist of what might fail

### Load Calculations
- Estimate current load vs. panel capacity
- **Voltage drop calculator** — input run length and load, get wire size recommendations on the spot

### Conduit & Wiring Guides
- **Conduit fill calculator** — snap a pic of conduit, identify size, tells you how many more wires you can pull through (NEC fill tables are annoying to look up)
- **Receptacle/switch wiring guide** — point at an outlet or switch, get a wiring diagram overlay for that specific device

### Parts & Materials
- **Parts list generation** — "you need X breakers, Y wire" based on what it sees
- **Estimate builder** — scan existing work, auto-generate a materials list with pricing

### Thermal Imaging
- If paired with a **FLIR phone attachment**, highlight hot spots and flag overloaded circuits
- Thermal overlay on top of panel photo

---

## Safety Features

### Arc Flash Risk Assessment
- Identify panel characteristics and flag arc flash hazard levels

### Recall Database
- Instant lookup against known recalled panels and breakers
- Federal Pacific, Zinsco, Challenger, etc.

### Lockout/Tagout Assistance
- Identify which breakers to lock out for a specific circuit
- Generate LOTO procedures from panel scan

---

## Documentation & Business Features

### Auto-Generated Panel Schedules
- Scan → panel schedule PDF
- The #1 tedious task for electricians, automated

### Job Documentation
- Before/after photos with auto-generated notes for permits or clients
- **Label printing** — generate panel labels from the scan

### Client Reports
- Auto-generate professional reports with annotated photos
- "Here's what I found, here's what I fixed"

### Estimate Builder
- Scan existing work → materials list with pricing
- Integration with estimating/invoicing tools

### Time Tracking
- Photo-based check-in/check-out at job sites
- Job history for compliance

---

## Training & Knowledge

### Apprentice Mode
- Scan anything, get an ELI5 explanation of what it is and how it works
- Guided learning from real-world panels

### NEC Code Lookup
- Describe or photograph a situation → get the relevant code section
- Contextual — shows the code that applies to what you're looking at

### Troubleshooting Assistant
- "This outlet isn't working" → guided diagnostic steps based on what the camera sees
- Step-by-step with visual overlays

---

## B2B Model

- **Per-seat subscription** for electrical companies
- Integration with estimating/invoicing tools
- Job history / documentation for compliance
- Training tool for apprentices
- Tiered pricing: solo electrician → small shop → enterprise

---

## Tech Stack

### Mobile App
- **React Native / Expo** — cross-platform iOS + Android
- Camera integration for real-time scanning
- Offline mode for job sites with poor signal (cache models locally)

### Backend
- **MCP server** — CV intelligence as a tool for AI assistants
- Image processing pipeline: phone camera → preprocessing → model inference → structured response
- NEC code database + recall database

### Computer Vision
- Object detection for breakers, wires, panels, outlets, switches
- OCR for breaker labels, panel placards, wire markings
- Custom models fine-tuned on electrical equipment
- Potentially start with Claude vision API for prototyping, move to edge models for speed

### Data
- NEC code database (searchable, versioned)
- Manufacturer panel/breaker database (specs, recall status, age identification)
- Wire gauge / ampacity tables
- Conduit fill tables

---

## Development Phases

### Phase 1 — Panel Scanner MVP
- [ ] Camera capture + image upload
- [ ] Panel identification (manufacturer, model, rating)
- [ ] Basic breaker detection and counting
- [ ] Recall database lookup
- [ ] Simple report output

### Phase 2 — Smart Analysis
- [ ] Auto-generated panel schedules from photo
- [ ] Wire gauge detection
- [ ] NEC violation flagging
- [ ] Load calculation
- [ ] PDF export

### Phase 3 — Documentation & Business
- [ ] Before/after job documentation
- [ ] Client report generation
- [ ] Materials list / estimate builder
- [ ] Label printing
- [ ] Time tracking

### Phase 4 — Advanced Features
- [ ] Conduit fill calculator
- [ ] Wiring diagram overlays
- [ ] Voltage drop calculator
- [ ] FLIR thermal overlay integration
- [ ] Apprentice mode

### Phase 5 — B2B & Scale
- [ ] Multi-user accounts for electrical companies
- [ ] Subscription billing
- [ ] Invoicing tool integrations
- [ ] Job history / compliance dashboard
- [ ] Offline mode with edge models

---

## Open Questions

1. Start with Claude vision API or train custom models from the start?
2. How to build the training dataset — partner with electrical companies for labeled photos?
3. NEC code database — is there an API, or do we need to digitize it?
4. How accurate does wire gauge detection need to be before it's useful vs. dangerous?
5. FLIR integration — which phone attachments have open APIs?
6. Offline mode priority — how often are electricians on job sites with no signal?

---

## References

- [NEC (National Electrical Code)](https://www.nfpa.org/codes-and-standards/nfpa-70-standard-development/70)
- [Federal Pacific Panel Recalls](https://www.cpsc.gov/)
- [FLIR ONE SDK](https://www.flir.com/developer/)
