# Heritage Site 3D Models (`pastIQ`)

An interactive WebGL platform for exploring **101 Indian architectural monuments** in procedural 3D, paired with an interactive map, curated architectural dossiers, and an optional Groq-powered AI heritage guide with regional language translation.

Instead of shipping multi-megabyte scanned meshes, every monument is constructed mathematically in JavaScript using **Three.js (r160)** primitives, custom surface shaders, and tiled CC0 stone textures—keeping individual monument modules lightweight and fast to load in any modern browser.

---

## Key Capabilities

- **101 Procedural 3D Monuments (`js/monuments/`)**
  Each landmark—from *Rani ki Vav* and *Taj Mahal* to *Kailasa Temple*, *Konark Sun Temple*, *Vittala Temple*, and *Hawa Mahal*—is built procedurally in its own ES module with real-world proportions, material assignments, and architectural details.
- **Photorealistic Surface & Atmosphere Pipeline (`js/main.js`, `js/surface.js`, `js/textures.js`)**
  - WebGL rendering with `ACESFilmicToneMapping`, soft shadows (`PCFSoftShadowMap`), `EffectComposer` post-processing (`GTAOPass`, `UnrealBloomPass`), and `OrbitControls`.
  - Dynamic **Day / Night** sky shader with sun direction, drifting clouds, starfield, and architectural night lighting.
  - Procedural terrain blending (`js/landscape.js`), coplanar z-fighting separation (`js/coplanar.js`), and CC0 diffuse stone/marble/plaster textures (`assets/textures/`).
- **Three Complementary Views**
  - **Editorial Landing Gallery (`home.html`)**: Served at `/` by `server.py`, showcasing curated monument collections and historical stories.
  - **Global 3D Explorer & India Map (`index.html`)**: Interactive map (`js/india-map.js`, `js/map.js`), searchable monument index, keyboard navigation (`←` / `→`), auto-rotate, and quick plaque stats.
  - **Monument Dossier & Isolated Viewer (`monument.html?id=<slug>`)**: Dedicated 3D inspection paired with structured architectural monographs (`js/monument-details.js`) and AI tools.
- **AI Epigraphy & Multilingual Bridge (`js/groq-agent.js`)**
  - **Heritage Research Agent**: Generates structured dossiers covering engineering, epigraphic inscriptions, cultural history, and source references.
  - **Interactive Q&A Guide**: Answers monument-specific questions in context.
  - **Multilingual Translation**: Translates monographs and Q&A responses across **9 languages** — English (`en`), Hindi (`hi`), Gujarati (`gu`), Tamil (`ta`), Telugu (`te`), Marathi (`mr`), Bengali (`bn`), Kannada (`kn`), and Punjabi (`pa`).

---

## Project Structure

```text
Heritage-Site-3D-Modals/
├── assets/
│   └── textures/           # 7 CC0 diffuse maps (marble, granite, sandstone, plaster, rock)
├── css/
│   └── style.css           # Stylesheet for the 3D explorer stage and sidebar
├── js/
│   ├── monuments/          # 101 procedural monument builder modules
│   ├── coplanar.js         # Coplanar geometry offset helper to prevent z-fighting
│   ├── data.js             # Master registry of monuments, coordinates, and metadata
│   ├── groq-agent.js       # Groq Chat Completions client (research, Q&A, translation)
│   ├── helpers.js          # Shared Three.js materials, geometry helpers, and theme state
│   ├── india-map.js        # Vector map data and projection for India
│   ├── landscape.js        # Ground and surrounding landscape blending
│   ├── main.js             # Primary 3D stage, post-processing, lighting, and UI bindings
│   ├── map.js              # Interactive map controller
│   ├── monument-details.js # Curated architectural dossiers and historical metadata
│   ├── naturalize.js       # Organic weathering/variation pass for procedural meshes
│   ├── surface.js          # Custom surface shaders, water animation, and reflection logic
│   └── textures.js         # Texture loader and material-to-photo mapping
├── vendor/
│   └── three/              # Local Three.js shaders and post-processing utilities
├── favicon.svg
├── home.html               # Editorial homepage (default route on /)
├── index.html              # Interactive map + 101-monument 3D stage
├── monument.html           # Individual monument dossier & isolated 3D viewport
├── server.py               # Local Python HTTP server with ES module MIME configuration
└── README.md
```

---

## Getting Started

### Prerequisites

- **Python 3.8+** (used to serve ES modules with proper MIME types on Windows/macOS/Linux)
- A modern WebGL-capable browser (Chrome, Edge, Firefox, or Safari)
- *(Optional)* A **Groq API key** if you want to run live AI research, Q&A, or translation features

### Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Rutvik995/Heritage-Site-3D-Modals.git
   cd Heritage-Site-3D-Modals
   ```

2. **Start the local server:**
   ```bash
   python server.py
   ```
   `server.py` starts on port `8000` with explicit `.js` (`application/javascript`) and `.css` MIME mappings and CORS headers enabled.

3. **Open in your browser:**
   - **Gallery Home:** `http://localhost:8000/`
   - **3D Explorer & India Map:** `http://localhost:8000/index.html`
   - **Example Monument Dossier:** `http://localhost:8000/monument.html?id=rani-ki-vav`

### Configuring AI Features (Optional)

AI features in `js/groq-agent.js` call `https://api.groq.com/openai/v1/chat/completions` (defaulting to `qwen/qwen3.8-27b` with `openai/gpt-oss-20b` configured as fallback).

- No API key is hardcoded in the repository.
- When you trigger an AI action in the UI without a stored key, the browser prompts for your Groq API key and saves it locally in `localStorage` under `PASTIQ_GROQ_KEY`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **3D Engine** | [Three.js r160](https://threejs.org/) (`WebGLRenderer`, `OrbitControls`, `EffectComposer`, `GTAOPass`, `UnrealBloomPass`) |
| **Frontend** | Vanilla HTML5, CSS3, ES6 Modules |
| **Typography** | Google Fonts (`Cinzel`, `Playfair Display`, `Plus Jakarta Sans`, `Rozha One`, `Hind`) |
| **Textures** | CC0 surface maps from [Poly Haven](https://polyhaven.com/) |
| **AI Inference** | [Groq API](https://groq.com/) (`qwen/qwen3.8-27b`) |
| **Dev Server** | Python `http.server` + `socketserver` (`server.py`) |

---

## Acknowledgments

- Built upon the open-source **pastIQ** heritage visualization codebase.
- Surface textures sourced under CC0 from **Poly Haven**.
