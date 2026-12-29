# ASTIK.OS — J.A.R.V.I.S. Interface v4.2

An Iron Man-inspired personal portfolio built as a single-file HTML/CSS/JS app.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-00f0ff)

## Overview

**J.A.R.V.I.S. Interface** is Astik Mishra's developer portfolio styled as a full-screen HUD. Everything lives in one HTML file with no build step, frameworks, or npm dependencies—just open it in a browser.

## Features

### Boot Sequence
Startup animation with concentric rings and a typed system log initializing each section, with a `[ SKIP BOOT ]` option.

### Custom Reticle Cursor
On pointer devices, replaces the default cursor with a mouse-tracking crosshair SVG that shrinks on click.

### Arc Reactor Hero
Interactive SVG with three rotating rings (outer, mid, inner), tick marks, and mouse-driven 3D perspective tilt.

### HUD Corner Telemetry
Four fixed corner readouts:
| Corner | Data |
|---|---|
| **Top-Left** | Live clock (ms precision), session status |
| **Top-Right** | Simulated latency, memory usage, node location |
| **Bottom-Left** | Mouse X/Y coordinates |
| **Bottom-Right** | Scroll depth %, audio toggle |

### Project Cards
Cards for four featured projects, each with:
- Status badge (`DEPLOYED` / `ACTIVE_DEV` / `OPEN_SOURCE`)
- Corner bracket hover styling
- Clickable modal showing architecture notes, highlights, tech stack, and GitHub link

#### Featured Projects
| Project | Status | Stack |
|---|---|---|
| **J.A.R.V.I.S. Local Voice Assistant** | Deployed | Python, Ollama, faster-whisper, Piper TTS, CUDA |
| **CamCraft** | Active Dev | Kotlin, Jetpack Compose, CameraX, MediaStore |
| **Retail Inventory & Sales Analytics** | Open Source | Python, SQL, Analytics |
| **Smart Campus Reservation System** | Deployed | Python, SQLite3, Full-Stack |

### Skills Radar & Meters
- Category tabs: Core Languages, AI & Local Inference, Mobile & UI, Systems & DevOps
- Dynamic SVG radar chart
- Per-skill progress bars that filter/dim by selected category

### Contact Section
- One-click copy buttons for GitHub, LinkedIn, and email
- Contact form ("Dispatch Transmission") with submit progress feedback
- Resume download placeholder with status feedback

### Interactive Terminal
Slide-up terminal (`astik@jarvis:~$`) with arrow-key command history and built-in commands:

```
$ help
AVAILABLE DIRECTIVES:
  help      - list directives
  whoami    - identity readout
  projects  - list active deployments
  skills    - subsystem diagnostic summary
  github    - open uplink coordinates
  status    - full system status
  overdrive - toggle alert theme
  clear     - flush terminal buffer
```

### Overdrive Mode
Switches the color theme from cyan to amber/red, speeds up ring rotation, and logs the switch in the terminal.

### Audio Engine
Optional Web Audio API sound effects:
- **Hover**: high sine blip
- **Click**: square wave tap
- **Confirm**: dual-tone chime
- **Alert**: sawtooth tone (when overdrive is toggled)

### Visual Effects
- **Canvas particle field**: floating particles with mouse parallax
- **CSS grid overlay**: background grid with radial mask
- **Scanlines**: repeating CRT-style lines
- **Vignette**: edge darkening
- **Noise pulse**: brief flash layer on feedback events

## Getting Started

Open the HTML file directly in your browser, or serve the folder locally:

```bash
python -m http.server 8000
# Then visit http://localhost:8000 and open "Astik __ J.A.R.V.I.S. Interface.html"
```

No build step, bundler, or package manager is required. All HTML, CSS, and JavaScript live in `"Astik __ J.A.R.V.I.S. Interface.html"`.

## Structure

```
┌─────────────────────────────────────────────────┐
│                 Single HTML File                 │
├──────────┬──────────────────┬────────────────────┤
│  <style> │     <body>       │     <script>       │
│          │                  │                    │
│ CSS vars │ Boot overlay     │ Boot sequence      │
│ HUD      │ HUD corners (4)  │ Canvas particles   │
│ Panels   │ Hero + Reactor   │ Custom cursor      │
│ Terminal │ Project grid     │ HUD telemetry      │
│ Modal    │ Skills layout    │ Arc reactor tilt   │
│ Radar    │ Contact form     │ Project cards/modal│
│ Animate  │ Terminal dock    │ Radar chart (SVG)  │
│ Respond  │ Modal backdrop   │ Terminal emulator  │
│          │                  │ Audio engine       │
│          │                  │ Overdrive toggle   │
└──────────┴──────────────────┴────────────────────┘
```

Implementation notes:
- **External resources**: Only loads Orbitron, Rajdhani, and JetBrains Mono from Google Fonts.
- **Theming**: Colors are controlled by CSS custom properties (`--accent`, `--panel-edge`, etc.).
- **ES5-compatible JS**: Runs directly in modern browsers with no transpilation.
- **`prefers-reduced-motion`**: Disables ring and core animations when reduced motion is enabled.
- **Safe-area insets**: Uses `env()` padding for notched screens.

## Responsive Breakpoints

| Breakpoint | Behavior |
|---|---|
| **> 860px** | Two-column layouts for skills and contact |
| **520-860px** | Single-column skills; compact HUD readouts |
| **< 520px** | Single-column meters; shortened HUD labels; bottom-left HUD hidden |

## Customization

### Change the color scheme
Edit the CSS custom properties in `:root`:

```css
:root {
  --cyan: #00f0ff;     /* Primary accent */
  --blue: #0077ff;     /* Secondary accent */
  --amber: #ffb000;    /* Overdrive primary */
  --red: #ff3b30;      /* Overdrive secondary */
  --bg: #02060f;       /* Background */
  --ink: #d7f6ff;      /* Text color */
}
```

### Add a project
Add an object to the `PROJECTS` array in `<script>`:

```js
{
  id: "my-project",
  name: "Project Name",
  status: "DEPLOYED",          // DEPLOYED | ACTIVE_DEV | OPEN_SOURCE
  statusClass: "deployed",     // deployed | active | open
  short: "One-line description.",
  architecture: "Detailed architecture paragraph.",
  highlights: ["Bullet 1", "Bullet 2"],
  tags: ["Tech1", "Tech2"],
  github: "https://github.com/..."
}
```

### Add a skill category or update values
Edit the `SKILLS` object (the radar chart and meters update from it):

```js
var SKILLS = {
  "Category Name": {
    key: "cat",
    items: [["Skill", 85], ["Another", 72]]
  }
};
```

## License

© Astik Mishra. All rights reserved.
