# Pandharpur City Simulator (Pandharpur Darshan 3D)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-f97316?style=flat-square)](https://om29dev.github.io/Pandharpur-City-Simulator/)
[![Version](https://img.shields.io/badge/version-1.0.0-0ea5e9?style=flat-square)](package.json)
[![License](https://img.shields.io/badge/license-MIT-10b981?style=flat-square)](LICENSE)
[![React](https://img.shields.io/badge/React-19.2-61dafb?style=flat-square)](package.json)
[![Three.js](https://img.shields.io/badge/Three.js-0.186-000000?style=flat-square)](package.json)
[![Zustand](https://img.shields.io/badge/Zustand-5.0-764abc?style=flat-square)](package.json)
[![Vite](https://img.shields.io/badge/Vite-7.2-646cff?style=flat-square)](package.json)

An interactive 3D cultural simulation of the sacred pilgrimage city of **Pandharpur** coupled with a **Design and Analysis of Algorithms (DAA)** visualizer and learning lab.

**Live Deployment:** [https://om29dev.github.io/Pandharpur-City-Simulator/](https://om29dev.github.io/Pandharpur-City-Simulator/)

![Pandharpur Darshan 3D - Daytime City & Algorithm Visualization](docs/images/city-day-pathfinding.jpg)

---

## Overview

**Pandharpur City Simulator (Pandharpur Darshan 3D)** bridges Maharashtra's 800-year-old Warkari pilgrimage heritage with interactive computer science. Explore the holy city of Pandharpur on the banks of the Chandrabhaga River in real-time 3D - featuring **Shree Vitthal-Rukmini Mandir**, **Namdev Payari**, **Chandrabhaga Ghats**, **Pundalik Temple**, and **Mahadwar Bazaar** - while running, inspecting, and comparing 7 graph algorithms step by step.

> "Explore Pandharpur's sacred urban network in 3D while visualizing graph traversal, minimum spanning trees, and dynamic crowd rerouting in real time."

---

## Visual Showcase

| Welcome & Mission Briefing | Daytime 3D City & Pathfinding |
| :---: | :---: |
| ![Welcome Screen](docs/images/welcome-screen.jpg) | ![Daytime City Pathfinding](docs/images/city-day-pathfinding.jpg) |
| *Introduction modal with quick controls and simulation overview* | *3D Pandharpur city grid with active shortest-path trace and playback dock* |

| Dusk Lighting & Bloom Mode | Landmark Inspector Drawer |
| :---: | :---: |
| ![Dusk City Pathfinding](docs/images/city-dusk-pathfinding.jpg) | ![Landmark Inspector](docs/images/landmark-inspector.jpg) |
| *Warm evening lighting with temple lamps, bloom, and graph overlay* | *Shree Vitthal-Rukmini Mandir details, darshan hours, and aarti schedule* |

---

## Key Features

### 3D Pilgrimage City Simulation
- **Sacred Landmarks & Terrain**: Modeled spatial layout anchored around Shree Vitthal-Rukmini Mandir, Chandrabhaga River Ghats, Pundalik Temple, Namdev Payari, Mahadwar Bazaar, and transit hubs.
- **Dynamic Lighting & Atmosphere**: Switch between Sun, Dusk, Aarti, and Night presets with optional post-processing bloom and animated crowd simulation.
- **Interactive Camera & Overlays**: Smooth OrbitControls with ground-plane clamping, landmark focus transitions, 3D graph node/edge overlays, and clickable landmark pins.
- **Landmark Details Drawer**: Inspect cultural history, darshan hours, crowd levels, holy aarti schedules, and photographic references, or set any landmark as Start, Goal, or a Yatra Stop.

### DAA Algorithm Visualizer & Lab
- **7 Implemented Algorithms**:
  - **Dijkstra's Shortest Path**: Exact single-source shortest path over weighted city streets.
  - **A* Informed Search**: Heuristic-guided search using 3D Euclidean distance (`h(u, goal)`).
  - **Breadth-First Search (BFS)**: Unweighted level-order traversal for minimum-hop paths.
  - **Depth-First Search (DFS)**: Deep exploration of narrow bazaar alleys and side streets.
  - **Kruskal's MST**: Disjoint-set minimum spanning tree for minimal-cost infrastructure connectivity.
  - **Prim's MST**: Priority-queue minimum spanning tree expanding outward from a starting shrine.
  - **Multi-Stop Yatra Itinerary**: Sequential multi-target path solver across ordered pilgrimage stops.
- **3 Edge Cost Metrics**: Evaluate routes by **Physical Distance** (`distance`), **Crowd-Degraded Time** (`crowd_time`), or **Scenic / Pilgrim Sanctity** (`scenic`).
- **Step-by-Step Playback Dock**: Scrub through recorded algorithm steps, adjust playback speed (`0.5x`, `1x`, `2x`, `4x`), and inspect frontier, visited sets, pseudocode, and time/space complexity in the Algorithm Lab.

### Barricades, Crowd Surge & Gamified Missions
- **Dynamic Network Editor**: Place Ashadhi Ekadashi police barricades on road edges and adjust crowd surge levels to observe real-time algorithmic rerouting.
- **6 Gamified Missions**: Solve structured pilgrimage challenges - from first darshan shortest paths to crowd bottleneck bypasses and emergency corridor MSTs - to unlock yatra badges.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19 (`^19.2.0`), React DOM 19 |
| **3D Graphics & Canvas** | Three.js (`^0.186.1`), React Three Fiber (`^9.8.1`), `@react-three/drei` (`^10.7.9`) |
| **State Management** | Zustand (`^5.0.15`) |
| **Animations & UI** | Framer Motion (`^12.23.26`), Lucide React (`^0.562.0`), `canvas-confetti` |
| **Build & Testing** | Vite (`^7.2.4`), `@vitejs/plugin-react-swc` (`^4.2.2`), Vitest (`^5.0.4`) |

---

## Documentation

For detailed technical documentation - including system architecture, 3D coordinate system, mathematical edge weight formulas, algorithm complexity tables, and deployment workflow - see:

- [Full Project Documentation](docs/DOCUMENTATION.md)
- [System Architecture Notes](brain/architecture.md)
- [DAA Algorithms Reference](brain/algorithms_reference.md)
- [Tech Stack & Runbook](brain/tech_stack.md)

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- `npm`

### Installation & Local Development

1. **Clone the repository**:
   ```powershell
   git clone https://github.com/MadhavK3/Pandharpur-City-Simulator.git
   cd Pandharpur-City-Simulator
   ```

2. **Install dependencies**:
   ```powershell
   npm install
   ```

3. **Start the development server**:
   ```powershell
   npm run dev
   ```

4. **Run the automated test suite**:
   ```powershell
   npx vitest run
   ```

5. **Build for production**:
   ```powershell
   npm run build
   ```

---

## Project Owners

This project was designed and built by:

- **Madhav Khobare**
- **Om Bharambe**
- **Atharva Lokhande**

---

## License

This project is open-source under the [MIT License](LICENSE).
