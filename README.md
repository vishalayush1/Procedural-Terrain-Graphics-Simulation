# Procedural Terrain & Computer Graphics Simulation

![Unity](https://img.shields.io/badge/Unity-6000.0.58f2-black.svg?style=flat&logo=unity)
![C#](https://img.shields.io/badge/C%23-Unity%206-239120?style=flat&logo=c-sharp&logoColor=white)
![Render Pipeline](https://img.shields.io/badge/HDRP-17.0.4-blueviolet.svg?style=flat)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

A Unity 6 (HDRP) computer graphics and **Procedural Content Generation (PCG)** simulation project exploring real-time rendering, spatial optimization, procedural algorithms, shaders, and game AI systems from scratch.

![Render Image](Renders/Render1.jpeg)

[Watch Demo on YouTube](https://youtu.be/nBNbVOthfqU)

---

## 🎯 Project Overview

Built as a hands-on computer graphics laboratory in Unity 6, this repository brings together core rendering and simulation algorithms implemented in C# and Shader Graph:

- **Multi-Octave Perlin Noise Terrain** with power-curve height redistribution, single/multi-center island masking, height-based splatmap painting, and 2D minimap visualization
- **Chunk-Based GPU Instancing** (`Graphics.DrawMeshInstanced`) with blue-noise distribution, slope/height filtering, camera frustum culling, and distance culling
- **Grid-Based Flood-Fill Water Detection** for automatically identifying terrain basins and placing dynamic water planes
- **Procedural Texture Synthesis** generating tileable sand and multi-layer soil/dirt textures at runtime via Voronoi distance fields and Perlin noise
- **Custom CPU Particle System** built from scratch with object pooling, gravity/velocity integration, color/size gradients, and camera billboarding
- **3D Cellular Automata Volumetric Clouds** using neighbor birth/death rules on a 3D voxel grid
- **NavMesh NPC AI & Multi-Layer Sphere-Line Collision** with vision-cone perception, raycast line-of-sight checks, and parametric quadratic intersection math
- **Dynamic Day/Night Cycle & Atmospheric Fog** with HDRP sun rotation, intensity/color-temperature curves, and valley fog chunk streaming
- **Survival, Inventory & Profiling Tools** including health/stamina/hunger/thirst mechanics, hotbar/inventory UI, and a `Unity.Profiling` performance monitor

---

## ✨ Key Features

### 1. Procedural Terrain Generation & Texturing
- **Multi-Octave Noise (`PerlinNoiseTerrainGenerator.cs`)**: Combines configurable octaves (1–8), noise scale, and random seed offsets to build natural heightmaps.
- **Island Shaping**: Supports `RealCenter` (radial falloff with smoothstep edges) and `MultiCenter` (weighted multi-peak archipelagos) modes, plus power-exponent redistribution for sharper peaks and flatter valleys.
- **Automatic Terrain Painting (`TerrainTexturePainter.cs`)**: Builds Unity `TerrainLayer` assets and computes height-mapped alphamaps for smooth transitions across sand, grass, rock, and snow layers.
- **2D Heightmap Minimap (`TerrainGenerator2DView.cs`)**: Renders normalized terrain heightmaps to a `RawImage` in either grayscale or height-banded color mode.

### 2. GPU Instancing & Spatial Partitioning
- **Coordinator Pattern (`ProceduralObjectSpawnerGPUMaster.cs`)**: Tracks player chunk coordinates and fires `onPlayerMovedToNewChunk` only when the player crosses chunk boundaries.
- **Instanced Spawner (`ProceduralObjectSpawnerGPU.cs`)**: Divides the world into `ObjectChunk` cells, samples a `blueNoiseTexture` to prevent clumping, aligns transforms to terrain normals/slopes, and renders up to 1,023 matrices per `Graphics.DrawMeshInstanced` batch.
- **Culling**: Combines squared-distance culling with a dot-product camera FOV frustum check.

### 3. Flood-Fill Water Detection & Debug Grid
- **Basin Analysis (`InnerTerrainWaterDitection.cs`)**: Divides the terrain into an $N \times N$ grid, classifies cells as water, land, or skipped regions using configurable height thresholds, transposes coordinates to match Unity world axes, and groups connected water cells with flood fill to spawn water planes.
- **Helpers & Debuggers**: Includes `HELPER_TerrainGridFilter.cs`, `HELPER_CombinedWaterMap.cs`, and `DEBUG_TerrainGridVisualizer.cs`.

### 4. Procedural Texture Generation
- **Sand Generator (`TextureGenerator_Sand.cs`)**: Uses Voronoi nearest-grain distance fields combined with Perlin surface detail for seamless, tileable sand textures.
- **Dirt Generator (`TextureGenerator_Dirt.cs`)**: Composites five procedural layers—Perlin base soil, Voronoi pebbles, high-frequency grain particles, noise-based moisture darkening, and Voronoi organic matter.

### 5. Custom CPU Particle System
- **Built Without Unity's `ParticleSystem` (`VFX_ParticalSystem.cs`)**: Pools `Particle` objects on a generated quad mesh, integrates gravity and initial velocity spread, interpolates 3-stop colors (`startColor` → `midColor` → `endColor`) and size over lifetime, and draws billboarded quads via `Graphics.DrawMesh` and `MaterialPropertyBlock`.

### 6. Volumetric Cloud Generation
- **3D Cellular Automata (`VolumetricClouds.cs` / `CloudCellularAutomata`)**: Seeds a 3D boolean grid by `initialDensity`, iterates 26-neighbor counts against `birthThreshold` and `deathThreshold`, and instantiates voxel cloud meshes.

### 7. NPC AI & Mathematical Hit Detection
- **State Machine AI (`NPC_Controller.cs`)**: Transitions across `Idle`, `Patrol`, `Chase`, and `Attack` states using 2D detection range, vision cone angle checks, eye-level raycast line-of-sight verification, `NavMeshAgent` steering, and `Animator` velocity blending.
- **Multi-Layer Sphere-Line Intersection (`Player_HitCollisionManager.cs`, `MathUtils.cs`)**: Performs hierarchical 3-layer bounding sphere vs. line-segment quadratic intersection tests (`CheckSpereCollisionWithLine`) for weapon hit detection (`Player_Weapon_LongSword.cs`, `NPC_WeponHandeller.cs`, `NPC_HealthManager.cs`).

### 8. Survival, Inventory & Environmental Systems
- **Survival & Combat Stats (`Mng_SurvivalStatsManager.cs`, `Mng_PlayerHelthStaminaManager.cs`)**: Tracks health, stamina, hunger, and thirst with color-coded UI bars and death events.
- **Inventory & Items (`Mng_InventoryManager.cs`, `Mng_ItemHandler.cs`, `Item.cs`, `ItemStick.cs`)**: Hotbar + main inventory UI (`I` / `Tab`) with craftable items and equippable objects.
- **Day/Night & Fog (`Mng_DayAndNightCycle.cs`, `FogChunkSpawner.cs`)**: Drives HDRP directional light rotation, intensity curves, and Kelvin color temperature (`6750` scaling) over a 24-hour cycle, alongside height-filtered valley fog chunks.
- **Performance Profiling (`Mng_Mng_PerformanceMonitor.cs`, `Mng_FpsCounter.cs`, `Main.cs`)**: Uses `Unity.Profiling.ProfilerRecorder` to display FPS, main/render thread frame times, memory usage, draw calls, batches, and triangle/vertex counts.

### 9. Custom Shader Graphs
- **Water (`Assets/Shaders/Water/`)**: `WaterShader.shadergraph` and `WaterShader Still.shadergraph` for animated waves, surface normals, refraction/reflection, and shoreline depth fade.
- **Fog (`Assets/Shaders/Fog/`)**: `FOG.shadergraph` for soft volumetric fog blending.
- **Foliage (`Assets/Shaders/Bush/`, `Assets/Shaders/Pine Trees/`)**: Custom bark and branch/cluster shader graphs with opacity texture mapping.

---

## 🏗️ Project Structure

```text
Procedural-Terrain-Graphics-Simulation/
├── Assets/
│   ├── Scripts/
│   │   ├── Main.cs                                      # Target frame rate setup
│   │   ├── CloudSystem/
│   │   │   └── VolumetricClouds.cs                      # 3D Cellular Automata clouds (CloudCellularAutomata)
│   │   ├── Development [DEBUG]/
│   │   │   └── DEBUG_TerrainGridVisualizer.cs           # Terrain water/grid debug visualizer
│   │   ├── Effects/
│   │   │   └── VFX_ParticalSystem.cs                    # Custom pooled CPU particle system
│   │   ├── Helpers/
│   │   │   ├── Bilboard.cs                              # Camera-facing billboard helper
│   │   │   └── MathUtils.cs                             # Sphere-line segment intersection math
│   │   ├── Items/
│   │   │   ├── IItem.cs                                 # Item interface
│   │   │   ├── Item.cs                                  # ScriptableObject / item data
│   │   │   ├── ItemStick.cs                             # Stick item behavior
│   │   │   └── Mng_ItemHandler.cs                       # World/player item handler
│   │   ├── Managers/
│   │   │   ├── Mng_DayAndNightCycle.cs                  # 24h HDRP sun rotation & color temperature
│   │   │   ├── Mng_FpsCounter.cs                        # Lightweight FPS counter
│   │   │   ├── Mng_GlobalReferences.cs                  # Shared scene references (player, terrain, camera)
│   │   │   └── Mng_Mng_PerformanceMonitor.cs            # Unity.Profiling HUD (memory, draw calls, threads)
│   │   ├── NPC/
│   │   │   ├── NPC_Controller.cs                        # Patrol/Chase/Attack NavMesh state machine
│   │   │   ├── NPC_HealthManager.cs                     # NPC health & damage handling
│   │   │   └── NPC_WeponHandeller.cs                    # NPC weapon hit logic
│   │   ├── Player/
│   │   │   ├── Dummy_StatsManager.cs                    # Stub stats implementation for testing
│   │   │   ├── IPlayerStatsManager.cs                   # Player stats interface
│   │   │   ├── Mng_PlayerHelthStaminaManager.cs         # Health & stamina manager
│   │   │   ├── Mng_SurvivalStatsManager.cs              # Health, stamina, hunger & thirst UI manager
│   │   │   ├── Player_HitCollisionManager.cs            # 3-layer sphere-line collision manager
│   │   │   └── Player_Weapon_LongSword.cs               # Longsword combat script
│   │   ├── Terrain/
│   │   │   ├── PerlinNoiseTerrainGenerator.cs           # Multi-octave Perlin terrain & island masking
│   │   │   ├── TerrainTexturePainter.cs                 # Height-based terrain alphamap painter
│   │   │   ├── InnerTerrainWaterDitection.cs            # Flood-fill basin detection & water planes
│   │   │   ├── HELPER_CombinedWaterMap.cs               # Water map texture helper
│   │   │   ├── HELPER_TerrainGridFilter.cs              # Grid cell filtering helper
│   │   │   └── Object Spawn/
│   │   │       ├── ProceduralObjectSpawnerGPUMaster.cs  # Chunk boundary event coordinator
│   │   │       ├── ProceduralObjectSpawnerGPU.cs        # Blue-noise GPU instanced object spawner
│   │   │       ├── FogChunkSpawner.cs                   # Height-filtered valley fog chunk spawner
│   │   │       ├── TerrainObjectSpawner.cs              # GameObject terrain spawner
│   │   │       └── TerrainObjectSpawnManager.cs         # Spawn orchestration manager
│   │   ├── Textures/
│   │   │   ├── TextureGenerator_Sand.cs                 # Procedural Voronoi + Perlin sand texture
│   │   │   └── TextureGenerator_Dirt.cs                 # 5-layer procedural dirt/soil texture
│   │   └── UI/
│   │       ├── InventoryItem.cs                         # Draggable/slot inventory item UI
│   │       ├── InventorySlot.cs                         # Inventory/hotbar slot UI
│   │       ├── Mng_InventoryManager.cs                  # Inventory toggle & crafting manager
│   │       └── TerrainGenerator2DView.cs                # 2D grayscale/color-mapped heightmap minimap
│   ├── Shaders/
│   │   ├── Bush/                                        # Bush bark & branch Shader Graphs
│   │   ├── Fog/                                         # Volumetric fog Shader Graph
│   │   ├── Pine Trees/                                  # Pine bark & foliage cluster Shader Graphs
│   │   └── Water/                                       # Animated & still water Shader Graphs
│   ├── Scenes/
│   │   ├── PCG - Terrain Generation.unity               # Main procedural terrain & world showcase
│   │   ├── PCG - Terrain Generation (Cinamatics Rendering).unity # Cinematic rendering showcase
│   │   ├── NPC AI Module.unity                          # NPC perception, NavMesh & combat testing
│   │   ├── Testing Area.unity                           # General feature & texture sandbox
│   │   └── Testing Celeullar Automata Cloud.unity       # 3D Cellular Automata cloud testing scene
│   ├── Prototype Game ( With PCG Terrain )/
│   │   └── Scenes/
│   │       └── PCG - Terrain.unity                      # Integrated survival prototype scene
│   ├── Materials/                                       # Custom scene & effect materials
│   ├── Prefabs/                                         # Reusable prefabs
│   ├── Textures/                                        # Blue noise, terrain & procedural textures
│   ├── UI/                                              # UI sprites & prefabs
│   └── Imported Assets/                                 # Third-party foliage, environment & weapon packs
├── Packages/
│   └── manifest.json                                    # Unity package dependencies
├── ProjectSettings/                                     # Unity 6 project & quality settings
├── Renders/
│   └── Render1.jpeg                                     # Showcase render
├── DOCUMENTATION.md                                     # In-depth technical documentation & API reference
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- **Unity 6 (`6000.0.58f2`)** or compatible Unity 6000.0.x release
- **Packages** (automatically resolved from `Packages/manifest.json`):
  - High Definition Render Pipeline (`com.unity.render-pipelines.high-definition` `17.0.4`)
  - Universal Render Pipeline (`com.unity.render-pipelines.universal` `17.0.4`)
  - Shader Graph (`com.unity.shadergraph` `17.0.4`)
  - AI Navigation (`com.unity.ai.navigation` `2.0.9`)
  - Input System (`com.unity.inputsystem` `1.14.2`)
  - Cinemachine (`com.unity.cinemachine` `2.10.4`)
  - Unity UI / TextMeshPro (`com.unity.ugui` `2.0.0`)
- **Recommended Hardware**: 8 GB+ RAM (16 GB recommended for high-resolution terrain + 4K textures in HDRP) and a DirectX 11/12 or Vulkan GPU supporting GPU instancing

### Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/vishalayush1/Procedural-Terrain-Graphics-Simulation.git
   ```
2. Open **Unity Hub**, click **Add → Add project from disk**, and select the cloned folder.
3. Launch the project with **Unity `6000.0.58f2`** and allow Unity to import assets and compile shaders.
4. Open `Assets/Scenes/PCG - Terrain Generation.unity` (or `Assets/Prototype Game ( With PCG Terrain )/Scenes/PCG - Terrain.unity`) and press **Play**.

---

## 🧪 Available Scenes

| Scene | Path | Purpose |
|---|---|---|
| **Main PCG World** | `Assets/Scenes/PCG - Terrain Generation.unity` | Full procedural terrain, texture painting, water detection, GPU-instanced foliage, and fog |
| **Cinematic Rendering** | `Assets/Scenes/PCG - Terrain Generation (Cinamatics Rendering).unity` | HDRP lighting and cinematic showcase setup |
| **Prototype Game** | `Assets/Prototype Game ( With PCG Terrain )/Scenes/PCG - Terrain.unity` | Playable survival & exploration prototype on PCG terrain |
| **NPC AI Module** | `Assets/Scenes/NPC AI Module.unity` | NavMesh patrol, vision-cone detection, line-of-sight chase, and attack behavior |
| **Volumetric Clouds** | `Assets/Scenes/Testing Celeullar Automata Cloud.unity` | 3D Cellular Automata voxel cloud simulation sandbox |
| **Testing Area** | `Assets/Scenes/Testing Area.unity` | Sandbox for testing procedural textures, particles, and collision utilities |

---

## 🎮 Controls

- **`W A S D`** — Move character
- **`Mouse`** — Look around
- **`Shift`** — Sprint (drains stamina)
- **`Left Click`** — Attack (when weapon is equipped)
- **`I` / `Tab`** — Toggle Inventory UI
- **`Esc`** — Pause / Unlock cursor

---

## 🔧 Technical Highlights & Customization

### Terrain Generation (`PerlinNoiseTerrainGenerator.cs`)
Generates a 3-pass heightmap: layered octave Perlin noise $\rightarrow$ min/max normalization + `Mathf.Pow(normalizedHeight, redistributionExponent)` $\rightarrow$ `RealCenter` or `MultiCenter` island masking.

```csharp
[SerializeField] private float noiseScale = 20f;             // Larger = broader features
[SerializeField] private int octaves = 4;                    // 1–8 detail layers
[SerializeField] private float redistributionExponent = 1.5f; // > 1 = steeper peaks, flatter valleys
```

### GPU Instancing (`ProceduralObjectSpawnerGPU.cs`)
Batches per-chunk `Matrix4x4[]` transforms up to the 1,023-instance `Graphics.DrawMeshInstanced` limit with blue-noise sampling and FOV dot-product frustum culling:

```csharp
public float objectDensity = 100f;      // Candidate placements per chunk
public int maxObjectsPerChunk = 1000;   // Hard cap (< 1024 for GPU instancing batch limit)
public float noiseThreshold = 0.3f;     // Blue-noise acceptance threshold
```

### Sphere-Line Segment Collision (`MathUtils.cs`)
Solves the quadratic intersection between a weapon swing segment $P(t) = A + t(B - A)$ ($t \in [0, 1]$) and a bounding sphere $\|P - C\|^2 = r^2$ across three nested collision layers in `Player_HitCollisionManager.cs`.

---

## 📖 Further Documentation

See [DOCUMENTATION.md](DOCUMENTATION.md) for architecture diagrams, step-by-step algorithm walkthroughs, shader node breakdowns, and the full script API reference.

---

## 🐛 Known Limitations & Future Enhancements

- Water plane detection thresholds may require manual tuning for extreme terrain height scales.
- Very high object densities (`> 500` objects per chunk across large render distances) increase CPU chunk generation cost.
- Cellular automata cloud generation runs on the CPU and is best kept at moderate grid dimensions.

Planned improvements:
- [ ] Compute shader acceleration for Perlin terrain and procedural texture generation
- [ ] Multi-biome system with slope- and moisture-driven foliage rules
- [ ] Dynamic weather & wind-driven shader animation across all vegetation
- [ ] World seed save/load serialization

---

## 📝 License & Acknowledgments

- **License**: Released under the [MIT License](https://opensource.org/licenses/MIT).
- **Acknowledgments**: Unity Technologies (Unity 6 & HDRP), Sebastian Lague (procedural terrain concepts), and the Unity/graphics programming community.

---

*Unity Version: `6000.0.58f2` (Unity 6) • Render Pipeline: HDRP `17.0.4`*
