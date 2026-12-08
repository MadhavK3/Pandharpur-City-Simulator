# Pandharpur City Simulator - Project Documentation

**Live Deployment:** [https://om29dev.github.io/Pandharpur-City-Simulator/](https://om29dev.github.io/Pandharpur-City-Simulator/)

**Project Owners:** Madhav Khobare, Om Bharambe, Atharva Lokhande

---

## 1. Introduction

**Pandharpur City Simulator (Pandharpur Darshan 3D)** is an interactive web application that pairs a 3D urban model of Pandharpur, Maharashtra with a Design and Analysis of Algorithms (DAA) visualization engine. Users can explore sacred landmarks along the Chandrabhaga River, simulate Ashadhi Ekadashi crowd surges and road barricades, complete 6 guided pilgrimage missions, and inspect step-by-step execution traces of 7 graph algorithms.

![Pandharpur Darshan 3D Overview](images/city-day-pathfinding.jpg)

---

## 2. System Architecture

The application is structured into three decoupled layers:

1. **Presentation & 3D WebGL Layer** (`src/components/`, `src/screens/`)
   - Renders the interactive 3D world using Three.js, React Three Fiber (`@react-three/fiber`), and `@react-three/drei`.
   - Renders 2D HUD panels, drawers, and modals using React 19, Framer Motion, and Lucide React.
2. **State & Orchestration Layer** (`src/store/simulationStore.js`)
   - Centralized Zustand 5 store managing active algorithms, start/target/multi-stop nodes, edge barricades, crowd multipliers, playback step index, lighting modes, camera focus, and mutually exclusive right-side drawers.
3. **DAA Algorithmic & Graph Engine** (`src/engine/`, `src/data/`)
   - Models the pedestrian and road network (`pedestrianGraph.js`, `graphModel.js`, `graphMutations.js`, `graphValidation.js`).
   - Executes deterministic step-recording algorithm runners (`dijkstra.js`, `astar.js`, `bfs.js`, `dfs.js`, `kruskal.js`, `prim.js`, `multiStop.js`) registered in `algorithmRegistry.js`.

### 2.1 Repository Structure

```text
Pandharpur-City-Simulator/
|-- .github/workflows/deploy.yml   # GitHub Pages CI/CD deployment
|-- brain/                         # Architecture, algorithm, and tech specs
|-- docs/
|   |-- DOCUMENTATION.md           # Full project documentation (this file)
|   +-- images/                    # Application screenshots for docs/README
|-- public/
|   |-- images/                    # Landmark photographic references & maps
|   +-- models/                    # 3D GLB temple models and manifest
|-- src/
|   |-- components/
|   |   |-- algorithms/            # AlgorithmLab.jsx (trace & complexity UI)
|   |   |-- city/                  # CityCanvas, Terrain, River, Roads, Lighting, Crowd
|   |   |-- landmarks/             # LandmarkPanel.jsx (details & aarti schedule)
|   |   |-- layout/                # TopNavigation.jsx, Sidebar.jsx
|   |   |-- missions/              # MissionPanel.jsx (6 gamified missions)
|   |   |-- network/               # NetworkEditor.jsx (barricades & crowd control)
|   |   +-- playback/              # PlaybackControls.jsx (timeline scrubber)
|   |-- data/                      # cityLayout, landmarks, missions, pedestrianGraph
|   |-- engine/
|   |   |-- algorithms/            # 7 DAA algorithm implementations + registry
|   |   |-- graph/                 # graphModel, graphMutations, graphValidation
|   |   +-- rendering/             # textureUtils.js
|   |-- screens/                   # WelcomeScreen.jsx
|   |-- store/                     # simulationStore.js
|   +-- test/                      # Vitest unit tests for graph & all 7 algorithms
|-- package.json
|-- vite.config.js
+-- README.md
```

### 2.2 3D Coordinate Frame & Layering

- **Origin `[0, 0, 0]`**: Central courtyard and sanctum of Shree Vitthal-Rukmini Mandir.
- **X-Axis (East-West)**: Positive X (`+X`) extends toward Chandrabhaga River and Ghats; Negative X (`-X`) extends toward the western town districts, Railway Station, and ST Stand.
- **Y-Axis (Elevation)**: `Y = 0` at street level, negative Y at riverbed and lower ghat steps, positive Y up to temple shikhara spires.
- **Z-Axis (North-South)**: Positive Z (`+Z`) toward southern ghats and Mahadwar bazaar; Negative Z (`-Z`) toward northern residential alleys and Bhakta Niwas.
- **UI Z-Index Isolation**: Drei `<Html>` 3D labels are pinned to `zIndexRange={[0, 0]}` so 2D HTML drawers (`AlgorithmLab`, `LandmarkPanel`, `MissionPanel`, `NetworkEditor`) and modals (`WelcomeScreen`) never collide with WebGL pins.

---

## 3. DAA Algorithms & Mathematical Modeling

All algorithms are registered in `src/engine/algorithms/algorithmRegistry.js` and produce a uniform step trace so the 3D overlay and Playback Dock can animate frontier expansion, visited nodes, and final optimal paths.

### 3.1 Complexity Matrix

| Algorithm | Class | Time Complexity | Space Complexity | Optimality Guarantee | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dijkstra** | Greedy / Exact | `O((V + E) log V)` | `O(V)` | Guaranteed (non-negative weights) | Exact shortest darshan path across weighted roads |
| **A* Search** | Informed Heuristic | `O(E)` best, `O(b^d)` worst | `O(V)` | Guaranteed (admissible heuristic) | Fast goal-directed routing toward a shrine |
| **BFS** | Unweighted Exhaustive | `O(V + E)` | `O(V)` | Minimum hop count | Level-by-level radial exploration |
| **DFS** | Unweighted Depth-First | `O(V + E)` | `O(V)` | Not guaranteed | Exploring winding bazaar alleys |
| **Kruskal MST** | Greedy / Disjoint-Set | `O(E log E)` | `O(V)` | Minimum total tree weight | Minimal-cost city-wide corridor / utility network |
| **Prim MST** | Greedy / Priority Queue | `O((V + E) log V)` | `O(V + E)` | Minimum total tree weight | Expanding utility network outward from a shrine |
| **Multi-Stop** | Traveling Pilgrim | `O(k * (V + E) log V)` | `O(V)` | Heuristic approximation | Ordered multi-shrine yatra itineraries |

### 3.2 Edge Weight Cost Metrics

The graph engine in `src/engine/graph/graphModel.js` supports three cost metrics:

1. **Physical Distance (`distance`)**:
   - `Weight(e) = DistanceMeters(e)`
2. **Crowd-Degraded Time (`crowd_time`)**:
   - Models pedestrian slowdown under dense festival crowds (`v0 = 1.2 m/s`):
   - `CF_eff = 1.0 + (CF_base - 1.0) * Multiplier_crowd`
   - `Weight(e) = ceil((DistanceMeters(e) / 1.2) * CF_eff)`
3. **Scenic / Pilgrim Sanctity (`scenic`)**:
   - Favors ghat steps and pradakshina circumambulation paths (`Bonus = 0.7`) over crowded commercial roads (`Bonus = 1.1`):
   - `Weight(e) = round(DistanceMeters(e) * Bonus)`

### 3.3 A* Heuristic Function

A* uses straight-line 3D Euclidean distance between node `u` and `goal`:

```text
h(u, goal) = sqrt((x_u - x_g)^2 + (y_u - y_g)^2 + (z_u - z_g)^2) * 1.2
```

---

## 4. User Interface & Features Guide

### 4.1 Welcome Screen
Upon loading, the Welcome Screen introduces the simulation, highlights the 7 DAA algorithms, 3D shrines, barricade/rerouting tools, and 6 gamified missions, and lists mouse navigation controls (Left-Click: Orbit 3D, Right-Click: Pan, Scroll: Zoom, Click: Inspect Landmarks).

![Welcome Screen](images/welcome-screen.jpg)

### 4.2 Top Navigation & Visual Modes
The top bar provides single-click toggles for:
- **Lighting Presets**: Sun, Dusk, Aarti, and Night.
- **Camera & Scene Toggles**: Camera presets, Graph overlay (`Graph`), Crowd simulation (`Crowd`), and Post-processing Bloom (`Bloom`).
- **Right-Side Drawers** (mutually exclusive): `Barricades` (`NetworkEditor`), `Missions` (`MissionPanel`), and `Algorithm Lab` (`AlgorithmLab`).

![Dusk Lighting Mode](images/city-dusk-pathfinding.jpg)

### 4.3 Route Planner & Playback Dock
- **Route Planner (Left Sidebar)**: Select algorithm, Start node, Goal node, intermediate Yatra stops (for Multi-Stop), and edge cost metric.
- **Playback Dock (Bottom)**: Play, pause, step forward/backward, reset, scrub through any recorded step (e.g., `Step 58 of 58`), and switch speed (`0.5x`, `1x`, `2x`, `4x`).

### 4.4 Landmark Inspector
Clicking any 3D shrine pin opens the Landmark Details drawer displaying its Marathi and English titles, photographic reference, historical summary, darshan hours, live crowd level, holy aarti schedule, archival map preview, and quick buttons (`Set as Start`, `Set as Goal`, `Add to Yatra Stops`).

![Landmark Inspector Drawer](images/landmark-inspector.jpg)

### 4.5 Gamified Missions (`src/data/missions.js`)
The simulator includes 6 structured missions with automatic state validation:
1. **The Devotee's First Darshan** (Dijkstra): Shortest path from Railway Station to Vitthal Mandir Mahadwar.
2. **Holy Chandrabhaga Snan & Darshan Ritual** (Multi-Stop): Ordered yatra from Chandrabhaga Ghat through Pundalik Mandir and Namdev Payari to Vitthal Mandir.
3. **Ashadhi Ekadashi Crowd Bottleneck Bypass** (A* / Dynamic Rerouting): Bypass barricaded Mahadwar Road from Shivaji Maharaj Chowk to Vitthal Mandir.
4. **Additional Missions**: Progressive scenarios covering BFS dispersion, MST infrastructure connectivity (Kruskal/Prim), and emergency medical routing.

---

## 5. Development, Testing & Deployment

All commands below use **Windows PowerShell**:

### 5.1 Local Development
```powershell
npm install
npm run dev
```

### 5.2 Automated Testing (Vitest)
The `src/test/` directory contains unit tests for `graphModel` and all 7 algorithms (`astar`, `bfs`, `dfs`, `dijkstra`, `kruskal`, `prim`, `multiStop`):
```powershell
npx vitest run
```

### 5.3 Production Build & Preview
```powershell
npm run build
npm run preview
```

### 5.4 Deployment
The project is configured with `base: './'` in `vite.config.js` and deploys to GitHub Pages via `.github/workflows/deploy.yml` at:
[https://om29dev.github.io/Pandharpur-City-Simulator/](https://om29dev.github.io/Pandharpur-City-Simulator/)

---

## 6. Project Owners & License

- **Madhav Khobare**
- **Om Bharambe**
- **Atharva Lokhande**

Licensed under the [MIT License](../LICENSE).
