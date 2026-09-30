# Astra 3D Engine — Design & Planning Documentation

**Language:** [中文](../wiki/Design-Docs) | [English](../wiki/Design-Docs-EN)

> **This document consolidates the core design and planning content of Astra 3D Engine (A3DE)**, assembled from the 5 design documents originally located in the project's `design/` directory. It covers: **project planning, multi-scene system, project format, scripting system, voxel editor and skeletal animation engine**.

## Table of Contents

- [Chapter 1: Project Overview and Planning](#chapter-1-project-overview-and-planning)
  - [1.1 Project Overview](#11-project-overview)
  - [1.2 Technology Stack Selection](#12-technology-stack-selection)
  - [1.3 Core Architecture Design](#13-core-architecture-design)
  - [1.4 Feature Module Planning](#14-feature-module-planning)
  - [1.5 Technical Challenges and Solutions](#15-technical-challenges-and-solutions)
  - [1.6 Development Roadmap](#16-development-roadmap)
  - [1.7 Reference Open Source Projects](#17-reference-open-source-projects)
- [Chapter 2: Multi-Scene System Design](#chapter-2-multi-scene-system-design)
  - [2.1 Overview](#21-overview)
  - [2.2 Data Structure Design](#22-data-structure-design)
  - [2.3 UI Design](#23-ui-design)
  - [2.4 Core Functions Implementation](#24-core-functions-implementation)
  - [2.5 Prefab System Adaptation](#25-prefab-system-adaptation)
  - [2.6 File Storage Format](#26-file-storage-format)
  - [2.7 Export/Import Adaptation](#27-exportimport-adaptation)
  - [2.8 Runtime Support](#28-runtime-support)
  - [2.9 Implementation Steps](#29-implementation-steps)
  - [2.10 Notes](#210-notes)
  - [2.11 Summary](#211-summary)
- [Chapter 3: Project Format Design](#chapter-3-project-format-design)
  - [Overview](#overview)
  - [3.1 Mainstream Engine Scheme Comparison](#31-mainstream-engine-scheme-comparison)
  - [3.2 Project Folder Structure](#32-project-folder-structure)
  - [3.3 Core File Format Definitions](#33-core-file-format-definitions)
  - [3.4 Asset Reference Mechanism](#34-asset-reference-mechanism)
  - [3.5 Archive Format (.astra)](#35-archive-format-astra)
  - [3.6 Save Strategy](#36-save-strategy)
  - [3.7 Project Manager Implementation](#37-project-manager-implementation)
  - [3.8 Version Control Integration](#38-version-control-integration)
  - [3.9 Error Handling and Recovery](#39-error-handling-and-recovery)
  - [3.10 Performance Optimization](#310-performance-optimization)
  - [3.11 Summary](#311-summary)
- [Chapter 4: Scripting System Design](#chapter-4-scripting-system-design)
  - [Overview](#overview-1)
  - [4.1 Layered Architecture Design](#41-layered-architecture-design)
  - [4.2 Level 1: Preset Component System](#42-level-1-preset-component-system)
  - [4.3 Level 2: Block Programming System](#43-level-2-block-programming-system)
  - [4.4 Level 3: Simplified Script System](#44-level-3-simplified-script-system)
  - [4.5 Level 4: JavaScript Script System](#45-level-4-javascript-script-system)
  - [4.6 Event System Design](#46-event-system-design)
  - [4.7 Inspector Panel Integration](#47-inspector-panel-integration)
  - [4.8 Data Serialization](#48-data-serialization)
  - [4.9 Implementation Priority](#49-implementation-priority)
  - [4.10 Summary](#410-summary)
- [Chapter 5: Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine)
  - [5.1 Vision and Positioning](#51-vision-and-positioning)
  - [5.2 Overall Architecture](#52-overall-architecture)
  - [5.3 Module A: Voxel Editor](#53-module-a-voxel-editor)
  - [5.4 Module B: Animation Engine](#54-module-b-animation-engine)
  - [5.5 Home Workbench](#55-home-workbench)
  - [5.6 Technology Selection Summary Table](#56-technology-selection-summary-table)
  - [5.7 Development Phase Planning](#57-development-phase-planning)
  - [5.8 Risks and Mitigations](#58-risks-and-mitigations)
  - [5.9 Appendix: Astral3D Blueprint Reference Files](#59-appendix-astral3d-blueprint-reference-files)

---

# Chapter 1: Project Overview and Planning

## 1.1 Project Overview

Astra 3D Engine is a web-based 3D game engine editor inspired by Unity and Godot, specifically designed for creating web-based 3D mini games. The project adopts an architecture that separates the editor from the runtime, ensuring that exported games can run independently.

---

## 1.2 Technology Stack Selection

### Core Rendering Engine

**Recommended tech stack: Three.js + custom editor framework**

| Engine          | Advantages                                                                         | Disadvantages                                |
| --------------- | ---------------------------------------------------------------------------------- | -------------------------------------------- |
| **Three.js**    | Most mature ecosystem, large community, complete documentation, good React/Vue integration | Requires substantial custom development      |
| Babylon.js      | Feature-complete, built-in editor                                                  | Large size, lower customization flexibility   |
| PlayCanvas      | Cloud collaboration, built-in physics                                              | Strong commercial dependency                 |

**Why choose Three.js:**

- Open-source projects such as [gg-web-engine](https://github.com/AndyGura/gg-web-engine) have proven that Three.js can be used to build a modular game engine architecture
- The architecture concepts are similar to Unity/Godot, and their component system designs can be referenced
- Rich community resources make it easy to find solutions when problems arise

### Editor Technology Stack

```
Frontend framework: React 18 + JavaScript
State management: Zustand (lightweight) or Redux Toolkit
3D rendering: Three.js + @react-three/fiber (if using React)
Physics engine: Ammo.js (web version of PhysX) or Cannon.js
Asset management: Webpack/Vite
Packaging & publishing: Vite + WebGL compilation
Styling: Modular CSS (split by component)
```

---

## 1.3 Core Architecture Design

### Editor / Runtime Separation Architecture

This is the most critical design decision, ensuring that exported games do not depend on editor code.

> **HOME Workbench** (Phase 6+): Adds a unified entry on top of the editor, supporting switching between multiple tool interfaces (A3DE Editor, Voxel Editor, Asset Library, etc.). See [Chapter 5: Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine).

```mermaid
graph TD
    A["Hierarchy Panel"]
    B["Inspector Panel"]
    C["Animation Panel"]
    EC["Engine Core (Three.js)"]
    SM["Scene Manager"]
    PE["Physics Engine"]
    AM["Asset Manager"]
    RT["Runtime (Pure Three.js, no editor deps)"]

    A --> EC
    B --> EC
    C --> EC
    EC --> SM
    EC --> PE
    EC --> AM
    EC -. "exported as standalone web game" .-> RT
```

### Unity-like Component System Design

```typescript
// Core component architecture example
interface Component {
  uuid: string;
  type: string;
  enabled: boolean;
  update?(deltaTime: number): void;
}

interface GameObject {
  uuid: string;
  name: string;
  transform: TransformComponent;
  components: Component[];
  children: GameObject[];
}

interface Scene {
  uuid: string;
  name: string;
  rootObjects: GameObject[];
  activeCamera: CameraComponent;
}
```
## 1.4 Feature Module Planning

### 1. Scene Hierarchy Panel

- [x] Tree-structured scene graph display
- [x] Drag-and-drop sorting and nesting
- [x] Multi-select, copy and paste
- [x] Search filtering
- [x] Right-click context menu
- [x] Add object dropdown menu
- [x] Compact title bar design
- [x] Parent-child object relationships (created by drag-and-drop, configured in the property panel)
- [x] Expand/collapse child objects (single-click the icon, double-click the parent object)

### 2. Inspector Panel

- [x] Dynamic property editing (based on the type of the selected object)
- [ ] Component add/remove
- [x] Transform controls (position, rotation, scale)
- [x] Color picker
- [x] Asset reference picker, etc.

### 3. Viewport

- [x] Perspective mode
- [x] Orthographic mode
- [x] Camera controls (Orbit)
- [x] First Person/Walking
- [x] Transform tools (Gizmos): move, rotate, scale
- [x] Grid/axis display
- [x] Scene picking (Raycasting)
- [x] Multi-view layout (4 views)
- [x] Orientation sphere / trackball (26-face truncated cuboctahedron)
- [x] Click-to-jump view orientation on the trackball
- [x] Face highlight on the trackball
- [x] Drag-to-rotate on the trackball
- [x] Gimbal lock handling at trackball poles
- [x] Bottom toolbar (view switching)
- [x] Adaptive container resizing (ResizeObserver)

### 4. Editor UI

- [x] Collapsible panel component (CollapsiblePanel)
- [x] Horizontal panel collapse mode
- [ ] Vertical panel collapse mode (when all sidebars are collapsed)
- [x] Toolbar menu shortcuts (Alt+F/E/V/R)
- [x] Language submenu expansion
- [x] Prefab list scrollbar display
- [x] Hierarchy list item style optimization
- [x] Compact panel title container design (24px height)
- [x] Dropdown menu component (Add Object)

### 5. Asset Manager

- [x] Model import (GLTF/GLB first, OBJ supported)
- [x] Texture management (with preview)
- [x] Prefab system
- [x] Asset deletion and renaming
- [x] Right-click menu (rename, delete)
- [x] Compact title bar design
- [x] Custom file browser (replaces the system file selection dialog)
  - [x] Navigation functions (back, forward, up, home)
  - [x] Path bar click-to-jump and direct input
  - [x] Sidebar quick locations and drive list
  - [x] File type filtering
  - [x] Create new folder
  - [x] Single-select and multi-select modes
- [x] SVG icon system (replaces emoji icons)
- [x] Scene file serialization (JSON format)
- [ ] Asset compression and optimization

### 6. Physics System

- [ ] Collider configuration (Box, Sphere, Mesh)
- [ ] Rigidbody properties (mass, drag, gravity)
- [ ] Raycasting
- [ ] Physics materials (friction, restitution)

### 7. Playback Controls

- [x] Play/Stop
- [ ] Pause
- [ ] Runtime debugging (variable monitoring)
- [ ] Time scaling
- [ ] Breakpoint debugging (advanced feature)

### 8. Build & Publish

- [x] WebGL packaging
- [ ] Compression optimization (Terser, Draco)
- [x] Single-file / multi-file output
- [ ] Loading screen customization
- [x] Package as desktop application (Electron)
  - [x] `pnpm desktop` command starts the desktop app for debugging
  - [x] `pnpm desktop:build` builds the desktop installer
  - [x] Custom title bar (using the project toolbar)
  - [x] Window control buttons (minimize, maximize, close)
  - [x] Logo dropdown menu (privacy policy, source code, check for updates, about)
  - [x] Alt+click Logo opens a mini game window
  - [x] Application icon file
  - [ ] Auto-update feature
  - [ ] System tray icon

### 9. Plugin System

- [ ] Plugin manager (PluginManager)
- [ ] Plugin API (ctx object, hook system)
- [ ] Plugin settings UI (PluginSettingsModal)
- [ ] Plugin manifest.json configuration file
- [ ] Plugin entry script (userscript)
- [ ] Plugin l10n internationalization support
- [ ] Plugin settings persistence (LocalStorage)
- [ ] Theme plugin example (modern-dark-theme)
- [ ] Plugin enable/disable feature
- [ ] Plugin search filtering
- [ ] Plugin marketplace / community plugins
- [ ] Plugin dependency management

**Plugin l10n structure**:

```
src/i18n/plugin-settings/     # Translations for the plugin settings UI
src/plugins/plugins/*/l10n/   # Translations shipped with each plugin
```

**Translation sources**:

| Content                | Location                              | Retrieval method                    |
| ---------------------- | ------------------------------------- | ----------------------------------- |
| Plugin settings UI     | `src/i18n/plugin-settings/`           | `msg('pluginSettings.key')`         |
| Plugin name/description | `src/plugins/plugins/[id]/l10n/`      | `pluginMsg(pluginId, 'name')`       |
| Plugin internal text   | `src/plugins/plugins/[id]/l10n/`      | `ctx.msg('key')`                    |

### 10. Mini Game (MiniCraft)

- [x] Minecraft-style 3D voxel game
- [x] First-person view controls
- [x] Block placement and destruction
- [x] Multiple block types (grass, dirt, stone, wood, leaves, sand)
- [x] Procedural terrain generation
  - [x] 2D noise terrain height
  - [x] 3D noise cave system
  - [x] Cave surface entrances
  - [x] Tree generation
- [x] Physics system
  - [x] Gravity simulation
  - [x] Collision detection
  - [x] Jumping
  - [x] Sneaking (edge protection)
- [x] Rendering optimization
  - [x] InstancedMesh batch rendering
  - [x] FPS display
- [x] UI system
  - [x] Minecraft-style pause screen
  - [x] Hotbar (6 slots)
  - [x] Inventory system (27 slots, opened with E key)
  - [x] Crosshair
  - [x] Debug information
- [ ] More terrain features (rivers, lakes)
- [ ] Day/night cycle system
- [ ] More block types (water, lava, etc.)
- [ ] Inventory persistence

### 11. Voxel Editor

> See [Chapter 5: Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine), Module A (Section 3) for detailed design.

- [ ] Standalone interface under the HOME Workbench
- [ ] Build GLTF models from fixed-size blocks
- [ ] Output stored into the global asset library for reference by all projects
- [ ] Three.js InstancedMesh rendering of tens of thousands of blocks in a single draw call
- [ ] Spatial hashing / GPU Picker for block picking
- [ ] Command Pattern + snapshot compression for undo/redo
- [ ] 3D viewport, brush/eraser tools
- [ ] Select + transform tools (select + TransformControls)
- [ ] Color palette (color picker UI)
- [ ] Layers/groups (tree panel + Group management)
- [ ] GLTF/GLB export (merged geometry + export)
- [ ] Project save/open (.avox format read/write)
- [ ] Orthographic three-view
- [ ] PBR material system
- [ ] Texture painting

### 12. Animation Engine

> See [Chapter 5: Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine), Module B (Section 4) for detailed design.

- [ ] Feature panel built into the A3DE main editor
- [ ] Three-layer separation: UI layer (React) / state layer (Store) / engine layer (Core)
- [ ] AnimationManager animation mixer management (blueprint: Astral3D `AnimationManager.ts`)
- [ ] KeyframeTrackFactory track-type inference factory
- [ ] TimelineController Canvas timeline controller / Dope Sheet (blueprint: Astral3D `TimelineTrack.ts`)
- [ ] SkeletonManager bone CRUD + auto-generate bones from Group + skin binding
- [ ] Animation list and playback control bar
- [ ] Timeline Canvas rendering + keyframe drag interaction
- [ ] Track tree parsing (Clip.tracks → tree structure display)
- [ ] Keyframe CRUD (add/delete/drag + two-way binding to Three.js Track)
- [ ] Playhead sync (Mixer update → auto-scroll playhead)
- [ ] Bone visualization (SkeletonHelper + editing panel)
- [ ] SkinnedMesh binding (geometry + bones)
- [ ] Automatic skin weights (distance decay algorithm)
- [ ] Curve editor (bezier interpolation visualization)
- [ ] Animation blending/transitions (crossfade + layer blend)
- [ ] IK/FK support
- [ ] Animation export

### 13. HOME Workbench and Global Asset Library

> See [Chapter 5: Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine), Section 5 for detailed design.

- [ ] Unified entry page (React Router multi-page layout)
- [ ] `/editor` — A3DE Editor route
- [ ] `/voxel-editor` — Voxel Editor route
- [ ] `/settings` — Settings Center route
- [ ] `/resources` — Asset Library Manager route
- [ ] Global asset library storage directory (`~/Documents/Astra3DEngine/Resources/`)
- [ ] models / materials / textures / animations categories
- [ ] Asset library thumbnail previews
- [ ] Tag system
- [ ] Asset search filtering
---

## 1.5 Technical Challenges and Solutions

| Challenge                              | Solution                                                                   |
| -------------------------------------- | -------------------------------------------------------------------------- |
| **Performance**: editor consumes many resources | Use Web Workers to handle non-UI tasks                                    |
| **Precision**: floating point errors   | Use high-precision math libraries (e.g., gl-matrix)                        |
| **Compatibility**: browser differences | Abstract the WebGL context and unify the API                               |
| **Asset loading**: large models lag    | Async loading + progress bar + LOD                                         |
| **Persistence**: scene data storage    | [Chapter 3 Project Format Design](#chapter-3-project-format-design): folder structure + .astra archive |
| **Physics sync**: web physics engines are unstable | Provide a deterministic physics mode option                            |

### Runtime Optimization Considerations

- [ ] Object pool reuse
- [ ] Frustum culling
- [ ] Occlusion culling
- [ ] Material merging
- [ ] WebGL 2.0 feature utilization
- [ ] Instanced rendering

---

## 1.6 Development Roadmap

### Phase 1: Core Framework (MVP)

- [x] Project initialization (Vite + React + Three.js)
- [x] Basic scene management (create/delete/hierarchy)
- [x] Simple viewport (camera controls + grid)
- [x] Transform component and Gizmos (move/rotate/scale tools)
- [x] Basic asset loading (GLTF)

**Goal**: Be able to open the editor, see a 3D scene, create simple objects and save them

### Phase 2: Editor Improvements

- [x] Inspector panel (component editing)
- [x] Asset manager
- [x] Multi-scene system (see [Chapter 2 Multi-Scene System Design](#chapter-2-multi-scene-system-design))
  - [x] State structure refactor (scenes array + currentSceneId)
  - [x] Scene panel separated into its own component (ScenePanel.jsx)
  - [x] Scene CRUD operations (create, delete, rename, set main scene)
  - [x] Scene switching
  - [x] Project format upgrade (backward compatible)
  - [x] Undo/Redo system adaptation
  - [x] Scene settings panel (ambientLight, backgroundColor, fog, etc.)
  - [ ] Export scene as standalone .scene file
  - [x] Shared resources between scenes (prefabs, assets)
  - [ ] Scene quick-switch shortcuts
  - [ ] Scene preview thumbnails
- [x] Prefab system
- [x] Undo/Redo
- [x] Shortcut key support
- [x] Multi-language support (Chinese, English, Japanese, Russian, Latin)
- [x] Theme switching (light/dark mode)
- [x] Settings persistence (LocalStorage)
- [x] Collapsible panel component
- [x] SVG icon system
- [x] Toast notification system
- [x] Custom Dialog system (replaces browser native dialogs)
- [ ] Plugin settings UI
- [ ] Plugin system l10n internationalization
- [x] OBJ model import support
- [x] Model texturing (Inspector + drag-and-drop)
- [x] Cube texture mapping to specific faces
- [x] Model hierarchy preservation
- [x] Light system (point light, directional light, spot light)
- [x] Light rendering toggle (F1 shortcut, toggle state persisted)
- [x] Import folder support
- [x] Multi-row asset bar layout
- [x] Version number metadata file (src/meta.js)
- [x] Panel layout ratio mode (scene panel, prefab panel)

**Project format design** (see [Chapter 3 Project Format Design](#chapter-3-project-format-design)):

- [ ] Project folder structure implementation
- [x] Scene file serialization (JSON format, multi-scene support)
- [ ] Asset metadata system (.meta files)
- [ ] GUID reference mechanism
- [x] Project export as .astra archive
- [x] Project import (unzip .astra)
- [ ] Incremental save mechanism
- [x] Auto-save feature
- [ ] Auto-backup feature

**Goal**: Be able to fully edit a simple scene

### Phase 3: Physics and Interaction

- [ ] Physics engine integration (Ammo.js)
- [ ] Collision detection
- [ ] Basic script components (user-defined logic)
- [ ] Input system (keyboard/mouse/touch)
- [x] Lighting system (basic lights: point light, directional light, spot light)
- [x] Shadow system (fully implemented: all objects and lights support shadows, imported models support shadows)

**Goal**: Be able to create interactive 3D game scenes

### Phase 4: Advanced Features

- [ ] Script coding (see [Chapter 4 Scripting System Design](#chapter-4-scripting-system-design))
- [ ] Advanced lighting features (baking, shadows)
- [ ] Terrain system
- [ ] Particle system
- [ ] Animation system (see [Chapter 5 Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine))
- [ ] Network synchronization (multiplayer)

**Goal**: Be able to create feature-complete 3D games

### Phase 5: Publishing and Ecosystem

- [ ] Build optimization
- [ ] Web platform publishing
- [x] Desktop app packaging (Electron)
  - [x] Electron main process and preload script
  - [x] Custom title bar
  - [x] Window control buttons
  - [x] Logo feature enhancements
  - [ ] App icon and auto-update
- [ ] Plugin system (core features completed)
- [ ] Community asset marketplace
- [ ] Documentation improvements

**Goal**: Build a sustainable open-source ecosystem

### Phase 6: HOME Workbench and Asset Library

> See [Chapter 5: Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine), Sections 5 and 7 for detailed design.

- [ ] HOME Workbench framework (React Router multi-page layout)
- [ ] A3DE editor route migration (embed under /editor route)
- [ ] Global asset library skeleton (storage directory + index file + CRUD API)
- [ ] Asset library UI (thumbnails, tags, search)

**Goal**: Unified entry, support switching between multiple tool interfaces, establish cross-project asset sharing

### Phase 7: Voxel Editor (MVP)

> See [Chapter 5: Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine), Module A (Section 3) and Section 7 for detailed design.

- [ ] Editor page framework (standalone Three.js Scene + basic layout)
- [ ] InstancedMesh renderer (block rendering + picking)
- [ ] Brush/eraser tools (basic drawing interaction)
- [ ] Select + transform tools (select + TransformControls)
- [ ] Color palette (color picker UI)
- [ ] Undo/redo (command pattern history stack)
- [ ] Layers/groups (tree panel + Group management)
- [ ] GLTF/GLB export (merged geometry + export)
- [ ] Project save/open (.avox format read/write)

**Goal**: Users can build models from fixed-size blocks and export them as GLTF

### Phase 8: Skeletal Animation Engine — Playback and Editing

> See [Chapter 5: Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine), Module B (Section 4) and Section 7 for detailed design.

- [ ] AnimationManager core (mixerMap/actionMap + KeyframeTrackFactory)
- [ ] Animation panel UI (playback control bar + animation list selector)
- [ ] Timeline Canvas (Dope Sheet rendering + keyframe drag interaction)
- [ ] Track tree parsing (Clip.tracks → tree structure display)
- [ ] Keyframe CRUD (add/delete/drag + two-way binding to Three.js Track)
- [ ] Playhead sync (Mixer update → auto-scroll playhead)

**Goal**: Load animated models, view/edit keyframes, and play previews inside A3DE

### Phase 9: Skeleton System

> See [Chapter 5: Voxel Editor and Skeletal Animation Engine](#chapter-5-voxel-editor-and-skeletal-animation-engine), Section 4.3.4 and Section 7 for detailed design.

- [ ] SkeletonManager (bone CRUD + hierarchy management)
- [ ] Bone visualization (SkeletonHelper + editing panel)
- [ ] Auto-generate bones from the Voxel Editor's Group
- [ ] SkinnedMesh binding (geometry + bones)
- [ ] Automatic skin weights (distance decay algorithm)
- [ ] Bone transform Gizmo (pose adjustment after selecting a bone)

**Goal**: Create skeletons for static models, bind skins, and edit skeletal animations

### Phase 10: Polish and Advanced Features

- [ ] Curve editor (bezier interpolation visualization)
- [ ] Animation blending/transitions (crossfade + layer blend)
- [ ] Editor multi-view (orthographic three-view)
- [ ] Performance optimization (Web Worker + GPU Picker)
- [ ] Asset library improvements (thumbnail generation / tag system / search)

**Goal**: Polish the experience and reach production-ready level

---

## 1.7 Reference Open Source Projects

### Web 3D Engine References

1. **[gg-web-engine](https://github.com/AndyGura/gg-web-engine)**
   - Modular web game engine integrating Three.js and Ammo.js
   - Excellent architecture reference

2. **[Three.js](https://threejs.org/)**
   - Core rendering engine
   - Rich official examples

3. **[Babylon.js](https://www.babylonjs.com/)**
   - Feature-complete web 3D engine
   - Built-in editor

### Native Engine Architecture References

1. **[Unity Engine](https://unity.com/)**
   - Component system design
   - Editor architecture
   - .meta file system design

2. **[Godot Engine](https://godotengine.org/)**
   - Open-source engine
   - Scene system and node architecture
   - .tscn text scene format

### Project Format Related Libraries

1. **[JSZip](https://stuk.github.io/jszip/)**
   - JavaScript ZIP processing library
   - Used for creating and extracting .astra archives

2. **[chokidar](https://github.com/paulmillr/chokidar)**
   - Cross-platform file watching library
   - Used to detect file changes

3. **[file-saver](https://github.com/eligrey/FileSaver.js/)**
   - Client-side file saving library
   - Used to export project files

### Desktop Packaging Related

1. **[Electron](https://www.electronjs.org/)**
   - Cross-platform desktop application framework
   - Build desktop apps using web technologies
   - Mature ecosystem, complete documentation

2. **[Tauri](https://tauri.app/)**
   - Lightweight desktop application framework
   - Uses the system WebView for a smaller footprint
   - Rust backend, excellent performance

## 1.8 License

This project will be released under the GPL-3 open-source license.
---

# Chapter 2: Multi-Scene System Design

## 2.1 Overview

The multi-scene system is one of the core features of Astra 3D Engine. It allows users to create, manage, and switch between multiple scenes within a single project. This is essential for building multi-level games, separating UI scenes, and managing large projects.

### Design Goals

- **Scene isolation**: each scene independently manages its own object hierarchy
- **Fast switching**: scene switching is smooth and never loses data
- **Main scene marker**: marks the scene loaded when the game starts
- **Persistence support**: each scene is saved separately as a `.scene` file
- **Asset sharing**: all scenes share the same asset library (assets)

---

## 2.2 Data Structure Design

### 2.1 Current State (Single Scene)

```javascript
// App.jsx current structure
const [sceneObjects, setSceneObjects] = useState([]);
```

### 2.2 New State Structure (Multiple Scenes)

```javascript
// Scenes array
const [scenes, setScenes] = useState([
  {
    id: 'scene-main-001', // Unique scene identifier
    name: 'Main Scene', // Scene name
    objects: [], // Object list in the scene
    isMain: true, // Whether this is the main scene
    createdAt: '2026-06-15T10:00:00Z',
    updatedAt: '2026-06-15T15:30:00Z',
    settings: {
      // Scene settings
      ambientLight: { color: '#ffffff', intensity: 0.5 },
      backgroundColor: '#1a1a2e',
      fog: { enabled: false },
    },
  },
]);

// ID of the currently active scene
const [currentSceneId, setCurrentSceneId] = useState('scene-main-001');

// Get the current scene (computed property)
const currentScene = scenes.find((s) => s.id === currentSceneId);
const sceneObjects = currentScene?.objects || [];
```

### 2.3 Scene Object Structure

Objects in each scene keep their existing structure unchanged:

```javascript
{
  id: 'obj-001',
  name: 'Player',
  type: 'cube',
  position: [0, 1, 0],
  rotation: [0, 0, 0],
  scale: [1, 1, 1],
  children: [],
  // ... other properties
}
```

---

## 2.3 UI Design

### 3.1 Scene Selector

Add a scene selector at the top of the Hierarchy Panel:

```
┌─────────────────────────────────┐
│ ┌─────────────────────┐ ┌───┐   │
│ │ Main Scene        ▼ │ │ + │   │  ← Scene dropdown + New button
│ └─────────────────────┘ └───┘   │
├─────────────────────────────────┤
│ 📂 Main Scene          ⭐       │  ← Main scene marker (star)
│ ├─ 🎲 Player                    │
│ ├─ 🎲 Enemies                   │
│ └─ 💡 Directional Light         │
├─────────────────────────────────┤
│ [+] Add Object                  │  ← Add Object button
└─────────────────────────────────┘
```

### 3.2 Scene Dropdown Menu Contents

Clicking the scene dropdown shows:

```
┌─────────────────────────────────┐
│ ⭐ Main Scene                   │  ← Main scene (with star)
│   Level 1                       │
│   Level 2                       │
│   UI Scene                      │
│ ─────────────────────           │  ← Separator
│ + New Scene                     │  ← Create new scene
└─────────────────────────────────┘
```

### 3.3 Scene Right-Click Menu

Right-clicking a scene item shows:

```
┌─────────────────────────────────┐
│ Rename                          │
│ Duplicate                       │
│ Set as Main Scene               │  ← Only shown for non-main scenes
│ ─────────────────────           │
│ Delete                          │  ← Main scene cannot be deleted
└─────────────────────────────────┘
```

---

## 2.4 Core Functions Implementation

### 4.1 Scene CRUD Operations

#### Create New Scene

```javascript
const handleCreateScene = useCallback(() => {
  const newId = `scene-${Date.now()}`;
  const newScene = {
    id: newId,
    name: `Scene ${scenes.length + 1}`,
    objects: [],
    isMain: false,
    createdAt: new Date().toISOString(),
    updatedAt: new Date().toISOString(),
    settings: getDefaultSceneSettings(),
  };

  setScenes((prev) => [...prev, newScene]);
  setCurrentSceneId(newId);
}, [scenes.length]);
```

#### Delete Scene

```javascript
const handleDeleteScene = useCallback(
  (sceneId) => {
    const scene = scenes.find((s) => s.id === sceneId);

    // The main scene cannot be deleted
    if (scene?.isMain) {
      showToast('Cannot delete main scene', 'error');
      return;
    }

    // Keep at least one scene
    if (scenes.length <= 1) {
      showToast('Must keep at least one scene', 'error');
      return;
    }

    setScenes((prev) => prev.filter((s) => s.id !== sceneId));

    // If the deleted scene is the current one, switch to the main scene
    if (currentSceneId === sceneId) {
      const mainScene = scenes.find((s) => s.isMain);
      setCurrentSceneId(mainScene?.id || scenes[0].id);
    }
  },
  [scenes, currentSceneId]
);
```

#### Rename Scene

```javascript
const handleRenameScene = useCallback((sceneId, newName) => {
  setScenes((prev) =>
    prev.map((s) =>
      s.id === sceneId ? { ...s, name: newName, updatedAt: new Date().toISOString() } : s
    )
  );
}, []);
```

#### Set Main Scene

```javascript
const handleSetMainScene = useCallback((sceneId) => {
  setScenes((prev) =>
    prev.map((s) => ({
      ...s,
      isMain: s.id === sceneId,
      updatedAt: s.id === sceneId ? new Date().toISOString() : s.updatedAt,
    }))
  );
}, []);
```

### 4.2 Scene Switching Logic

```javascript
const handleSwitchScene = useCallback(
  (newSceneId) => {
    // 1. Check whether the current scene has unsaved changes
    if (hasUnsavedChanges) {
      // Auto-save the current scene
      saveCurrentScene();
    }

    // 2. Switch to the new scene
    setCurrentSceneId(newSceneId);

    // 3. Clear the selection state
    setSelectedObject(null);
    setSelectedObjects([]);

    // 4. The viewport re-renders automatically (because sceneObjects changes)
  },
  [hasUnsavedChanges, currentSceneId]
);
```

### 4.3 Object Operation Adaptation

All object operations must target the current scene:

```javascript
// Add object
const handleAddObject = useCallback(
  (type) => {
    const newObject = createObject(type);

    setScenes((prev) =>
      prev.map((s) =>
        s.id === currentSceneId
          ? { ...s, objects: [...s.objects, newObject], updatedAt: new Date().toISOString() }
          : s
      )
    );
  },
  [currentSceneId]
);

// Update object
const handleUpdateObject = useCallback(
  (objectId, updates) => {
    setScenes((prev) =>
      prev.map((s) =>
        s.id === currentSceneId
          ? {
              ...s,
              objects: s.objects.map((obj) => (obj.id === objectId ? { ...obj, ...updates } : obj)),
              updatedAt: new Date().toISOString(),
            }
          : s
      )
    );
  },
  [currentSceneId]
);

// Delete object
const handleDeleteObject = useCallback(
  (objectId) => {
    setScenes((prev) =>
      prev.map((s) =>
        s.id === currentSceneId
          ? {
              ...s,
              objects: s.objects.filter((obj) => obj.id !== objectId),
              updatedAt: new Date().toISOString(),
            }
          : s
      )
    );
  },
  [currentSceneId]
);
```

---

## 2.5 Prefab System Adaptation

Prefabs are assets shared across scenes; they are not stored inside a scene:

```javascript
// Prefabs are managed independently and do not belong to any scene
const [prefabs, setPrefabs] = useState([]);

// Instantiate a prefab into the current scene
const handleInstantiatePrefab = useCallback(
  (prefabId) => {
    const prefab = prefabs.find((p) => p.id === prefabId);
    if (!prefab) return;

    const instance = createPrefabInstance(prefab);

    setScenes((prev) =>
      prev.map((s) =>
        s.id === currentSceneId
          ? { ...s, objects: [...s.objects, instance], updatedAt: new Date().toISOString() }
          : s
      )
    );
  },
  [prefabs, currentSceneId]
);
```
---

## 2.6 File Storage Format

### 6.1 Project Folder Structure

```
MyProject/
├── project.json              # Project metadata (includes mainScene field)
├── scenes/                   # Scene files directory
│   ├── main.scene           # Main scene
│   ├── level1.scene         # Level 1
│   ├── level2.scene         # Level 2
│   └── ui.scene             # UI scene
├── assets/                   # Shared assets directory
│   ├── models/
│   ├── textures/
│   └── prefabs/
└── settings.json             # Editor settings
```

### 6.2 project.json Update

```json
{
  "version": "1.0.0",
  "name": "My Game",
  "mainScene": "scene-main-001", // Main scene ID
  "scenes": [
    { "id": "scene-main-001", "file": "scenes/main.scene" },
    { "id": "scene-level1", "file": "scenes/level1.scene" },
    { "id": "scene-ui", "file": "scenes/ui.scene" }
  ],
  "createdAt": "2026-06-15T10:00:00Z",
  "updatedAt": "2026-06-15T15:30:00Z"
}
```

### 6.3 Single Scene File Format

```json
{
  "version": "1.0.0",
  "id": "scene-main-001",
  "name": "Main Scene",
  "isMain": true,
  "createdAt": "2026-06-15T10:00:00Z",
  "updatedAt": "2026-06-15T15:30:00Z",

  "settings": {
    "ambientLight": { "color": "#ffffff", "intensity": 0.5 },
    "backgroundColor": "#1a1a2e",
    "fog": { "enabled": false }
  },

  "objects": [
    { "id": "obj-001", "name": "Player", "type": "cube", ... },
    { "id": "obj-002", "name": "Enemy", "type": "sphere", ... }
  ]
}
```

---

## 2.7 Export/Import Adaptation

### 7.1 Export Project (.astra)

```javascript
async function exportProjectAsAstra(scenes, assets, projectMeta) {
  const zip = new JSZip();

  // 1. Add project metadata
  zip.file('project.json', JSON.stringify(projectMeta, null, 2));

  // 2. Add all scene files
  for (const scene of scenes) {
    const sceneData = serializeScene(scene);
    zip.file(`scenes/${scene.id}.scene`, JSON.stringify(sceneData, null, 2));
  }

  // 3. Add asset files
  for (const asset of assets) {
    // ... add asset
  }

  // 4. Generate the archive
  const blob = await zip.generateAsync({ type: 'blob', compression: 'DEFLATE' });
  return blob;
}
```

### 7.2 Import Project (.astra)

```javascript
async function importProjectFromAstra(astraFile) {
  const zip = await JSZip.loadAsync(astraFile);

  // 1. Read project metadata
  const projectMeta = JSON.parse(await zip.file('project.json').async('string'));

  // 2. Read all scenes
  const scenes = [];
  for (const sceneInfo of projectMeta.scenes) {
    const sceneData = JSON.parse(await zip.file(sceneInfo.file).async('string'));
    scenes.push(deserializeScene(sceneData));
  }

  // 3. Read assets
  const assets = [];
  // ... read assets

  return { projectMeta, scenes, assets };
}
```

---

## 2.8 Runtime Support

### 8.1 Game Startup Flow

```javascript
// Load the main scene at runtime
async function startGame(project) {
  // 1. Find the main scene
  const mainScene = project.scenes.find((s) => s.id === project.mainScene);

  // 2. Load the main scene
  await loadScene(mainScene);

  // 3. Start the game loop
  gameLoop.start();
}
```

### 8.2 Scene Switching (Runtime)

```javascript
// Switch scenes at game runtime
async function loadSceneById(sceneId) {
  // 1. Clear the current scene
  clearCurrentScene();

  // 2. Load the new scene
  const sceneData = await fetchScene(sceneId);
  await loadScene(sceneData);

  // 3. Fire the scene loaded event
  onSceneLoaded(sceneId);
}
```

---

## 2.9 Implementation Steps

### Phase 1: State Structure Refactor

1. Modify `App.jsx`, changing `sceneObjects` into a `scenes` array
2. Add the `currentSceneId` state
3. Create a computed property to get the current scene objects

### Phase 2: UI Implementation

1. Add a scene selector at the top of `HierarchyPanel.jsx`
2. Create a scene dropdown menu component
3. Implement the scene right-click menu

### Phase 3: Scene Operations

1. Implement the create new scene feature
2. Implement the delete scene feature
3. Implement the rename scene feature
4. Implement the set main scene feature
5. Implement the scene switching logic

### Phase 4: Object Operation Adaptation

1. Modify all object operation functions to target the current scene
2. Modify the Undo/Redo system to support the scene dimension
3. Modify copy/paste to be restricted to the same scene

### Phase 5: Persistence

1. Modify project export to support multiple scene files
2. Modify project import to support multiple scene files
3. Implement per-scene save/load

### Phase 6: Runtime Support

1. Modify Play mode to start from the main scene
2. Add the runtime scene switching API

---

## 2.10 Notes

### 10.1 Performance Considerations

- When switching scenes, only load the objects of the current scene
- Use lazy loading for large projects; do not load all scenes at once
- Scene switch animations are optional (fade in/out)

### 10.2 Data Safety

- Check for unsaved changes before switching scenes
- Show a confirmation prompt before deleting a scene
- The main scene cannot be deleted

### 10.3 Asset Sharing

- All scenes share the same assets library
- Prefabs do not belong to any scene and can be instantiated across scenes
- The GUID reference mechanism ensures stable asset references

---

## 2.11 Summary

The multi-scene system is the key feature that upgrades Astra 3D Engine from a single-scene editor to a complete game engine. Through reasonable UI design, data structure refactoring, and persistence support, users can easily manage multi-level games and separate UI scenes, laying the foundation for the future game runtime.
---

# Chapter 3: Project Format Design

## Overview

This document defines the storage format, file structure, and serialization mechanism for Astra 3D Engine projects. The design goals are:

- **Developer friendly**: folder structure makes editing and version control easy
- **Easy sharing**: supports exporting as a single archive file
- **Incremental save**: only save the modified parts to improve performance
- **Stable references**: references remain valid even after assets are moved

---

## 3.1 Mainstream Engine Scheme Comparison

| Engine        | Format                    | Advantages                          | Disadvantages                   |
| ------------- | ------------------------- | ----------------------------------- | ------------------------------- |
| **Unity**     | Folder + .meta files      | Git friendly, incremental save, clear asset references | Sharing requires packaging, files are scattered |
| **Godot**     | Folder + .tscn text scenes | Readable text format, easy Git conflict resolution | Sharing requires packaging, files are scattered |
| **Blender**   | Single .blend file        | Easy to share, self-contained       | Poor performance with large files, no incremental save |
| **Unreal**    | .uproject + Content/      | Powerful, complete asset management | Complex, large size              |

**Astra's choice**: use the folder structure during development, and export as a `.astra` archive when sharing.

---

## 3.2 Project Folder Structure

```
MyProject/
├── project.json              # Project metadata
├── settings.json             # Editor settings
│
├── scenes/                   # Scene files directory
│   ├── main.scene           # Main scene
│   ├── level1.scene         # Level scene
│   └── ui.scene             # UI scene
│
├── assets/                   # Asset files directory
│   ├── models/              # 3D models
│   │   ├── character.glb
│   │   └── character.glb.meta
│   │
│   ├── textures/            # Texture images
│   │   ├── wood.png
│   │   └── wood.png.meta
│   │
│   ├── materials/           # Material definitions
│   │   └── wood_mat.json
│   │
│   ├── prefabs/             # Prefabs
│   │   └── player.prefab
│   │
│   └── scripts/             # Script files
│       └── player.js
│
├── library/                  # Cache directory (not under version control)
│   ├── thumbnails/          # Preview thumbnails
│   ├── imported/            # Optimized assets after import
│   └── cache.json           # Cache index
│
└── build/                    # Build output directory
    └── web/
```

---

## 3.3 Core File Format Definitions

### 3.1 Project Metadata (project.json)

```json
{
  "version": "1.0.0",
  "engineVersion": "0.1.0",
  "name": "My Game Project",
  "description": "A sample 3D game",
  "author": "Developer Name",
  "createdAt": "2026-05-17T10:00:00Z",
  "updatedAt": "2026-05-17T15:30:00Z",
  "mainScene": "main",
  "buildSettings": {
    "target": "web",
    "resolution": [1280, 720],
    "fullscreen": false
  }
}
```

### 3.2 Editor Settings (settings.json)

```json
{
  "editor": {
    "theme": "dark",
    "language": "zh-CN",
    "autoSave": true,
    "autoSaveInterval": 300000
  },
  "viewport": {
    "gridVisible": true,
    "axesVisible": true,
    "cameraSpeed": 1.0
  },
  "layout": {
    "leftSidebarWidth": 250,
    "rightSidebarWidth": 300,
    "bottomPanelHeight": 200,
    "collapsedPanels": ["assets"]
  }
}
```

### 3.3 Scene File Format (*.scene)

```json
{
  "version": "1.0.0",
  "id": "scene-main-001",
  "name": "Main Scene",
  "description": "The main game scene",

  "settings": {
    "ambientLight": {
      "color": "#ffffff",
      "intensity": 0.5
    },
    "backgroundColor": "#1a1a2e",
    "fog": {
      "enabled": false,
      "type": "linear",
      "color": "#ffffff",
      "near": 10,
      "far": 100
    }
  },

  "objects": [
    {
      "id": "obj-001",
      "name": "Player",
      "type": "group",
      "active": true,
      "transform": {
        "position": [0, 1, 0],
        "rotation": [0, 0, 0],
        "scale": [1, 1, 1]
      },
      "children": ["obj-002", "obj-003"],
      "components": [
        {
          "type": "MeshRenderer",
          "mesh": "guid://a1b2c3d4-e5f6-7890-abcd-ef1234567890",
          "material": "guid://b2c3d4e5-f6a7-8901-bcde-f12345678901"
        },
        {
          "type": "Rigidbody",
          "mass": 1.0,
          "useGravity": true,
          "constraints": {
            "positionX": false,
            "positionY": false,
            "positionZ": false,
            "rotationX": true,
            "rotationY": false,
            "rotationZ": true
          }
        }
      ],
      "scripts": ["guid://c3d4e5f6-a7b8-9012-cdef-123456789012"]
    },
    {
      "id": "obj-002",
      "name": "Player Mesh",
      "type": "mesh",
      "transform": {
        "position": [0, 0, 0],
        "rotation": [0, 0, 0],
        "scale": [1, 1, 1]
      },
      "children": [],
      "components": []
    }
  ],

  "cameras": [
    {
      "id": "cam-001",
      "name": "Main Camera",
      "type": "perspective",
      "active": true,
      "transform": {
        "position": [0, 5, 10],
        "rotation": [-15, 0, 0],
        "scale": [1, 1, 1]
      },
      "properties": {
        "fov": 60,
        "near": 0.1,
        "far": 1000,
        "aspectRatio": "auto"
      }
    }
  ],

  "lights": [
    {
      "id": "light-001",
      "name": "Directional Light",
      "type": "directional",
      "transform": {
        "position": [0, 10, 0],
        "rotation": [-45, 30, 0],
        "scale": [1, 1, 1]
      },
      "properties": {
        "color": "#ffffff",
        "intensity": 1.0,
        "castShadow": true,
        "shadowResolution": 1024
      }
    }
  ]
}
```

### 3.4 Asset Metadata File (*.meta)

Each asset file has a corresponding `.meta` file that stores its GUID and import settings:

```json
{
  "guid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "createdAt": "2026-05-17T10:00:00Z",
  "updatedAt": "2026-05-17T15:30:00Z",
  "importSettings": {
    "scale": 1.0,
    "generateNormals": true,
    "flipUVs": false,
    "animationImport": true,
    "compressMesh": true
  },
  "preview": {
    "thumbnailPath": "library/thumbnails/a1b2c3d4.png",
    "vertexCount": 1234,
    "triangleCount": 567
  }
}
```

### 3.5 Material File Format (*.json)

```json
{
  "version": "1.0.0",
  "guid": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "name": "Wood Material",
  "type": "standard",
  "properties": {
    "albedo": {
      "type": "texture",
      "value": "guid://d4e5f6a7-b8c9-0123-def1-234567890123"
    },
    "albedoColor": "#ffffff",
    "metallic": 0.0,
    "roughness": 0.8,
    "normalMap": {
      "type": "texture",
      "value": "guid://e5f6a7b8-c9d0-1234-ef12-345678901234"
    },
    "emissive": {
      "type": "color",
      "value": "#000000"
    },
    "emissiveIntensity": 0.0
  }
}
```

### 3.6 Prefab File Format (*.prefab)

```json
{
  "version": "1.0.0",
  "guid": "f6a7b8c9-d0e1-2345-f123-456789012345",
  "name": "Player Prefab",
  "description": "Player character with physics",
  "root": {
    "id": "prefab-root",
    "name": "Player",
    "type": "group",
    "transform": {
      "position": [0, 0, 0],
      "rotation": [0, 0, 0],
      "scale": [1, 1, 1]
    },
    "children": ["prefab-mesh", "prefab-collider"],
    "components": [
      {
        "type": "Rigidbody",
        "mass": 1.0,
        "useGravity": true
      }
    ]
  },
  "variants": [
    {
      "id": ["prefab-mesh"],
      "overrides": {
        "components": [
          {
            "type": "MeshRenderer",
            "mesh": "guid://a1b2c3d4-e5f6-7890-abcd-ef1234567890"
          }
        ]
      }
    }
  ]
}
```
---

## 3.4 Asset Reference Mechanism

### 4.1 GUID Reference System

Use GUIDs (globally unique identifiers) instead of file paths to reference assets, ensuring references stay valid after assets are moved:

```
Path reference (not recommended):
"mesh": "assets/models/character.glb"

GUID reference (recommended):
"mesh": "guid://a1b2c3d4-e5f6-7890-abcd-ef1234567890"
```

### 4.2 Reference Resolution Flow

```
1. The editor loads the project
2. Scans all .meta files and builds a GUID -> path mapping table
3. When parsing scene files, resolves GUID references to actual assets
4. When an asset moves, only the .meta file path is updated; the GUID does not change
```

### 4.3 Reference Integrity Check

```javascript
class ReferenceValidator {
  validate(project) {
    const errors = [];
    const guidMap = this.buildGuidMap(project);

    for (const scene of project.scenes) {
      for (const ref of this.extractReferences(scene)) {
        if (!guidMap.has(ref.guid)) {
          errors.push({
            type: 'missing_reference',
            scene: scene.id,
            reference: ref.guid,
            message: `Missing reference: ${ref.guid} in scene ${scene.name}`,
          });
        }
      }
    }

    return errors;
  }
}
```

---

## 3.5 Archive Format (.astra)

### 5.1 Format Definition

The `.astra` file is essentially a standard ZIP archive and can be opened with any unzip tool:

```
MyProject.astra
├── project.json
├── settings.json
├── scenes/
│   ├── main.scene
│   └── level1.scene
├── assets/
│   ├── models/
│   ├── textures/
│   └── materials/
├── manifest.json        # Asset manifest and verification
└── README.txt           # Project description
```

### 5.2 Manifest File (manifest.json)

```json
{
  "version": "1.0.0",
  "createdAt": "2026-05-17T15:30:00Z",
  "files": [
    {
      "path": "project.json",
      "hash": "sha256:abc123...",
      "size": 512
    },
    {
      "path": "scenes/main.scene",
      "hash": "sha256:def456...",
      "size": 2048
    }
  ],
  "statistics": {
    "totalFiles": 25,
    "totalSize": 15728640,
    "sceneCount": 2,
    "assetCount": 15
  }
}
```

### 5.3 Compression Options

```javascript
const exportOptions = {
  compression: 'DEFLATE', // Compression algorithm
  compressionLevel: 6, // Compression level (1-9)
  includeLibrary: false, // Whether to include the cache
  includeBuild: false, // Whether to include build output
  encryptAssets: false, // Whether to encrypt assets
  password: null, // Encryption password
};
```

---

## 3.6 Save Strategy

### 6.1 Incremental Save Mechanism

| Operation          | Save Strategy                   | Performance |
| ------------------ | ------------------------------- | ----------- |
| Modify object properties | Save only the current scene file   | ~10ms       |
| Add/delete objects | Save the current scene file     | ~10ms       |
| Switch scenes      | Save the current scene, load the new scene | ~100ms |
| Import asset       | Write asset file + generate .meta | ~100ms       |
| Project settings changed | Save settings.json          | ~5ms        |

### 6.2 Auto Save

```javascript
class AutoSaveManager {
  constructor(projectManager, interval = 300000) {
    this.projectManager = projectManager;
    this.interval = interval;
    this.pendingChanges = new Set();
    this.timer = null;
  }

  markDirty(sceneId) {
    this.pendingChanges.add(sceneId);
    this.scheduleSave();
  }

  scheduleSave() {
    if (this.timer) clearTimeout(this.timer);
    this.timer = setTimeout(() => this.flush(), this.interval);
  }

  async flush() {
    for (const sceneId of this.pendingChanges) {
      await this.projectManager.saveScene(sceneId);
    }
    this.pendingChanges.clear();
  }
}
```

### 6.3 Save Queue

```javascript
class SaveQueue {
  constructor() {
    this.queue = [];
    this.saving = false;
  }

  enqueue(task) {
    this.queue.push(task);
    this.process();
  }

  async process() {
    if (this.saving || this.queue.length === 0) return;

    this.saving = true;
    const task = this.queue.shift();

    try {
      await task.execute();
    } catch (error) {
      console.error('Save failed:', error);
    }

    this.saving = false;
    this.process();
  }
}
```

---

## 3.7 Project Manager Implementation

### 7.1 Core Class Design

```javascript
class ProjectManager {
  constructor() {
    this.projectPath = null;
    this.projectMeta = null;
    this.scenes = new Map();
    this.assets = new Map();
    this.guidMap = new Map();
    this.autoSave = null;
  }

  // Create a new project
  async createProject(name, path) {
    this.projectPath = path;
    this.projectMeta = {
      version: '1.0.0',
      engineVersion: ENGINE_VERSION,
      name: name,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
      mainScene: 'main',
    };

    await this.ensureDirectory(path);
    await this.saveProjectMeta();
    await this.createDefaultScene();

    return this;
  }

  // Open a project
  async openProject(path) {
    this.projectPath = path;

    // Load project metadata
    this.projectMeta = await this.loadJson('project.json');

    // Build the GUID mapping table
    await this.buildGuidMap();

    // Load the main scene
    await this.loadScene(this.projectMeta.mainScene);

    // Start auto save
    this.autoSave = new AutoSaveManager(this);

    return this;
  }

  // Save a scene
  async saveScene(sceneId) {
    const scene = this.scenes.get(sceneId);
    if (!scene) throw new Error(`Scene not found: ${sceneId}`);

    const sceneData = this.serializeScene(scene);
    await this.writeJson(`scenes/${sceneId}.scene`, sceneData);

    scene.dirty = false;
  }

  // Export the project as an archive
  async exportProject(outputPath, options = {}) {
    const zip = new JSZip();

    // Add project files
    zip.file('project.json', JSON.stringify(this.projectMeta, null, 2));

    // Add scenes
    for (const [id, scene] of this.scenes) {
      zip.file(`scenes/${id}.scene`, JSON.stringify(scene, null, 2));
    }

    // Add assets
    for (const [guid, asset] of this.assets) {
      const content = await this.readFile(asset.path);
      zip.file(asset.relativePath, content);

      if (asset.meta) {
        zip.file(`${asset.relativePath}.meta`, JSON.stringify(asset.meta, null, 2));
      }
    }

    // Generate the manifest
    const manifest = await this.generateManifest(zip);
    zip.file('manifest.json', JSON.stringify(manifest, null, 2));

    // Generate the archive
    const blob = await zip.generateAsync({
      type: 'blob',
      compression: options.compression || 'DEFLATE',
      compressionOptions: { level: options.compressionLevel || 6 },
    });

    await saveAs(blob, outputPath);
  }

  // Import an archive project
  async importProject(astraPath, targetPath) {
    const buffer = await this.readFile(astraPath);
    const zip = await JSZip.loadAsync(buffer);

    this.projectPath = targetPath;
    await this.ensureDirectory(targetPath);

    // Unzip all files
    for (const [path, file] of Object.entries(zip.files)) {
      if (file.dir) continue;

      const content = await file.async('blob');
      await this.writeFile(path, content);
    }

    // Verify integrity
    const manifest = JSON.parse(await zip.file('manifest.json').async('string'));
    await this.validateManifest(manifest);

    // Open the project
    return this.openProject(targetPath);
  }

  // Build the GUID mapping table
  async buildGuidMap() {
    this.guidMap.clear();

    const metaFiles = await this.glob('**/*.meta');

    for (const metaPath of metaFiles) {
      const meta = await this.loadJson(metaPath);
      const assetPath = metaPath.replace('.meta', '');

      this.guidMap.set(meta.guid, {
        path: assetPath,
        meta: meta,
      });
    }
  }

  // Resolve a GUID reference
  resolveReference(ref) {
    if (typeof ref !== 'string' || !ref.startsWith('guid://')) {
      return ref;
    }

    const guid = ref.replace('guid://', '');
    const entry = this.guidMap.get(guid);

    if (!entry) {
      console.warn(`Unresolved reference: ${guid}`);
      return null;
    }

    return entry.path;
  }
}
```
---

## 3.8 Version Control Integration

### 8.1 .gitignore Configuration

```gitignore
# Cache directory
library/

# Build output
build/

# Editor temporary files
*.tmp
*.bak

# System files
.DS_Store
Thumbs.db
```

### 8.2 File Change Detection

```javascript
class FileWatcher {
  constructor(projectPath) {
    this.watcher = null;
    this.handlers = new Map();
  }

  start() {
    this.watcher = chokidar.watch(this.projectPath, {
      ignored: /(^|[\/\\])\../,
      persistent: true,
    });

    this.watcher
      .on('add', (path) => this.handleChange('add', path))
      .on('change', (path) => this.handleChange('change', path))
      .on('unlink', (path) => this.handleChange('unlink', path));
  }

  handleChange(event, path) {
    const handler = this.handlers.get(event);
    if (handler) handler(path);
  }

  on(event, handler) {
    this.handlers.set(event, handler);
  }
}
```

---

## 3.9 Error Handling and Recovery

### 9.1 Save Failure Handling

```javascript
class SaveErrorHandler {
  async handle(error, context) {
    switch (error.code) {
      case 'ENOSPC':
        return this.handleDiskFull(context);
      case 'EACCES':
        return this.handlePermissionDenied(context);
      case 'EISDIR':
        return this.handleInvalidPath(context);
      default:
        return this.handleUnknown(error, context);
    }
  }

  async handleDiskFull(context) {
    const action = await dialog.showMessageBox({
      type: 'error',
      title: 'Insufficient disk space',
      message: 'The project could not be saved because disk space is insufficient.',
      buttons: ['Clear cache', 'Cancel'],
    });

    if (action === 0) {
      await this.clearCache();
      return context.retry();
    }
  }
}
```

### 9.2 Automatic Backup

```javascript
class BackupManager {
  constructor(projectManager, maxBackups = 5) {
    this.projectManager = projectManager;
    this.maxBackups = maxBackups;
  }

  async createBackup() {
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const backupPath = `backups/${timestamp}.astra`;

    await this.projectManager.exportProject(backupPath);
    await this.cleanOldBackups();
  }

  async cleanOldBackups() {
    const backups = await this.listBackups();

    if (backups.length > this.maxBackups) {
      const toDelete = backups.slice(0, backups.length - this.maxBackups);
      for (const backup of toDelete) {
        await this.deleteFile(backup);
      }
    }
  }
}
```

---

## 3.10 Performance Optimization

### 10.1 Large Project Handling

| Strategy            | Description                              |
| ------------------- | ---------------------------------------- |
| Lazy load scenes    | Only load the scene currently being edited |
| Asset preview cache | Store thumbnails separately              |
| Incremental serialization | Only serialize changed objects      |
| Web Worker          | Save in the background without blocking the UI |

### 10.2 Asset Import Optimization

```javascript
class AssetImporter {
  async import(filePath) {
    // 1. Process in a Web Worker
    const worker = new Worker('import-worker.js');

    // 2. Generate a thumbnail
    const thumbnail = await this.generateThumbnail(filePath);

    // 3. Optimize the asset (compression, LOD, etc.)
    const optimized = await this.optimize(filePath);

    // 4. Generate the .meta file
    const meta = {
      guid: generateGuid(),
      importSettings: this.defaultSettings,
      preview: { thumbnailPath: thumbnail },
    };

    return { asset: optimized, meta };
  }
}
```

---

## 3.11 Summary

| Scenario       | Solution                              |
| -------------- | ------------------------------------- |
| **Local development** | Folder structure + JSON format     |
| **Version control** | Git + .gitignore                     |
| **Sharing projects** | Export as .astra archive             |
| **Auto save**   | Incremental save + scheduled trigger  |
| **Asset references** | GUID system                        |
| **Error recovery** | Auto backup + error handling          |

This design balances development efficiency, version control friendliness, and sharing convenience, making it well suited to the use case of a web-based 3D game engine.
---

# Chapter 4: Scripting System Design

## Overview

This document describes in detail the scripting system design for Astra 3D Engine. It uses a layered architecture so that users of different skill levels can get started easily.

---

## 4.1 Layered Architecture Design

```mermaid
graph TD
    L1["Level 1: Preset Components (zero-code drag &amp; drop)"]
    L2["Level 2: Block Programming (visual, simple)"]
    L3["Level 3: Simplified Scripts (GDScript-like)"]
    L4["Level 4: JavaScript (full, professional)"]

    L1 --> L2
    L2 --> L3
    L3 --> L4
```

---

## 4.2 Level 1: Preset Component System

### 2.1 Component Base Structure

```javascript
// Component base class
class Component {
  constructor(gameObject, config = {}) {
    this.gameObject = gameObject;
    this.enabled = true;
    this.uuid = generateUUID();

    // Initialize properties from config
    Object.assign(this, this.getDefaultConfig(), config);
  }

  // Implemented by subclasses
  getDefaultConfig() {
    return {};
  }
  start() {} // Called when the component starts
  update(deltaTime) {} // Called every frame
  onDestroy() {} // Called on destruction
}
```

### 2.2 Preset Component List

#### Movement Components

```javascript
// Linear movement component
class MoveForward extends Component {
  static displayName = 'Move Forward';
  static icon = '➡️';
  static category = 'Movement';

  getDefaultConfig() {
    return {
      speed: 5, // Movement speed
      direction: [0, 0, 1], // Movement direction
      localSpace: true, // Whether to use local coordinates
    };
  }

  static properties = [
    { name: 'speed', type: 'number', label: 'Speed', min: 0, max: 100, step: 0.1 },
    { name: 'direction', type: 'vector3', label: 'Direction' },
    { name: 'localSpace', type: 'boolean', label: 'Local Space' },
  ];

  update(deltaTime) {
    const moveVector = new THREE.Vector3(...this.direction)
      .normalize()
      .multiplyScalar(this.speed * deltaTime);

    if (this.localSpace) {
      moveVector.applyQuaternion(this.gameObject.quaternion);
    }

    this.gameObject.position.add(moveVector);
  }
}

// Keyboard movement component
class KeyboardMovement extends Component {
  static displayName = 'Keyboard Movement';
  static icon = '🎮';
  static category = 'Movement';

  getDefaultConfig() {
    return {
      forwardKey: 'W',
      backwardKey: 'S',
      leftKey: 'A',
      rightKey: 'D',
      speed: 5,
      sprintKey: 'Shift',
      sprintMultiplier: 2,
    };
  }

  static properties = [
    { name: 'forwardKey', type: 'key', label: 'Forward Key' },
    { name: 'backwardKey', type: 'key', label: 'Backward Key' },
    { name: 'leftKey', type: 'key', label: 'Left Key' },
    { name: 'rightKey', type: 'key', label: 'Right Key' },
    { name: 'speed', type: 'number', label: 'Speed', min: 0, max: 50 },
    { name: 'sprintKey', type: 'key', label: 'Sprint Key' },
    { name: 'sprintMultiplier', type: 'number', label: 'Sprint Multiplier', min: 1, max: 5 },
  ];

  update(deltaTime) {
    const input = this.gameObject.engine.input;
    let speed = this.speed;

    if (input.isKeyDown(this.sprintKey)) {
      speed *= this.sprintMultiplier;
    }

    const velocity = new THREE.Vector3();

    if (input.isKeyDown(this.forwardKey)) velocity.z -= 1;
    if (input.isKeyDown(this.backwardKey)) velocity.z += 1;
    if (input.isKeyDown(this.leftKey)) velocity.x -= 1;
    if (input.isKeyDown(this.rightKey)) velocity.x += 1;

    if (velocity.length() > 0) {
      velocity.normalize().multiplyScalar(speed * deltaTime);
      this.gameObject.position.add(velocity);
    }
  }
}

// Follow target component
class FollowTarget extends Component {
  static displayName = 'Follow Target';
  static icon = '🎯';
  static category = 'Movement';

  getDefaultConfig() {
    return {
      target: null, // Target object reference
      offset: [0, 0, 0], // Offset
      smoothSpeed: 5, // Smoothing speed
      followX: true,
      followY: true,
      followZ: true,
    };
  }

  static properties = [
    { name: 'target', type: 'gameObject', label: 'Target Object' },
    { name: 'offset', type: 'vector3', label: 'Offset' },
    { name: 'smoothSpeed', type: 'number', label: 'Smooth Speed', min: 0, max: 20 },
    { name: 'followX', type: 'boolean', label: 'Follow X Axis' },
    { name: 'followY', type: 'boolean', label: 'Follow Y Axis' },
    { name: 'followZ', type: 'boolean', label: 'Follow Z Axis' },
  ];

  update(deltaTime) {
    if (!this.target) return;

    const targetPos = this.target.position.clone().add(new THREE.Vector3(...this.offset));
    const currentPos = this.gameObject.position;

    const lerpFactor = 1 - Math.exp(-this.smoothSpeed * deltaTime);

    if (this.followX) currentPos.x = THREE.MathUtils.lerp(currentPos.x, targetPos.x, lerpFactor);
    if (this.followY) currentPos.y = THREE.MathUtils.lerp(currentPos.y, targetPos.y, lerpFactor);
    if (this.followZ) currentPos.z = THREE.MathUtils.lerp(currentPos.z, targetPos.z, lerpFactor);
  }
}
```

#### Rotation Components

```javascript
// Continuous rotation component
class RotateContinuous extends Component {
  static displayName = 'Continuous Rotation';
  static icon = '🔄';
  static category = 'Rotation';

  getDefaultConfig() {
    return {
      rotationSpeed: [0, 45, 0], // Rotation per second in degrees (x, y, z)
      localSpace: true,
    };
  }

  static properties = [
    { name: 'rotationSpeed', type: 'vector3', label: 'Rotation Speed (deg/s)' },
    { name: 'localSpace', type: 'boolean', label: 'Local Space' },
  ];

  update(deltaTime) {
    const rotation = new THREE.Euler(
      THREE.MathUtils.degToRad(this.rotationSpeed[0] * deltaTime),
      THREE.MathUtils.degToRad(this.rotationSpeed[1] * deltaTime),
      THREE.MathUtils.degToRad(this.rotationSpeed[2] * deltaTime)
    );

    if (this.localSpace) {
      this.gameObject.rotation.x += rotation.x;
      this.gameObject.rotation.y += rotation.y;
      this.gameObject.rotation.z += rotation.z;
    } else {
      // World space rotation
      const quaternion = new THREE.Quaternion().setFromEuler(rotation);
      this.gameObject.quaternion.premultiply(quaternion);
    }
  }
}

// Look at target component
class LookAtTarget extends Component {
  static displayName = 'Look At Target';
  static icon = '👁️';
  static category = 'Rotation';

  getDefaultConfig() {
    return {
      target: null,
      smoothSpeed: 5,
      lockX: false,
      lockY: false,
      lockZ: false,
    };
  }

  static properties = [
    { name: 'target', type: 'gameObject', label: 'Target Object' },
    { name: 'smoothSpeed', type: 'number', label: 'Smooth Speed', min: 0, max: 20 },
    { name: 'lockX', type: 'boolean', label: 'Lock X Axis' },
    { name: 'lockY', type: 'boolean', label: 'Lock Y Axis' },
    { name: 'lockZ', type: 'boolean', label: 'Lock Z Axis' },
  ];

  update(deltaTime) {
    if (!this.target) return;

    const direction = new THREE.Vector3().subVectors(
      this.target.position,
      this.gameObject.position
    );

    if (direction.length() < 0.001) return;

    const targetQuaternion = new THREE.Quaternion().setFromUnitVectors(
      new THREE.Vector3(0, 0, 1),
      direction.normalize()
    );

    this.gameObject.quaternion.slerp(targetQuaternion, 1 - Math.exp(-this.smoothSpeed * deltaTime));
  }
}
```

#### Physics Components

```javascript
// Simple gravity component
class SimpleGravity extends Component {
  static displayName = 'Simple Gravity';
  static icon = '⬇️';
  static category = 'Physics';

  getDefaultConfig() {
    return {
      gravity: -9.8,
      groundLevel: 0,
      bounceFactor: 0.5,
    };
  }

  static properties = [
    { name: 'gravity', type: 'number', label: 'Gravity Acceleration', min: -50, max: 0 },
    { name: 'groundLevel', type: 'number', label: 'Ground Level' },
    { name: 'bounceFactor', type: 'number', label: 'Bounce Factor', min: 0, max: 1 },
  ];

  start() {
    this.velocity = 0;
  }

  update(deltaTime) {
    this.velocity += this.gravity * deltaTime;
    this.gameObject.position.y += this.velocity * deltaTime;

    // Ground collision detection
    if (this.gameObject.position.y <= this.groundLevel) {
      this.gameObject.position.y = this.groundLevel;
      this.velocity = -this.velocity * this.bounceFactor;

      if (Math.abs(this.velocity) < 0.1) {
        this.velocity = 0;
      }
    }
  }
}

// Jump component
class JumpOnKey extends Component {
  static displayName = 'Jump On Key';
  static icon = '🦘';
  static category = 'Physics';

  getDefaultConfig() {
    return {
      jumpKey: 'Space',
      jumpForce: 10,
      groundLevel: 0,
      doubleJump: false,
    };
  }

  static properties = [
    { name: 'jumpKey', type: 'key', label: 'Jump Key' },
    { name: 'jumpForce', type: 'number', label: 'Jump Force', min: 0, max: 30 },
    { name: 'groundLevel', type: 'number', label: 'Ground Level' },
    { name: 'doubleJump', type: 'boolean', label: 'Allow Double Jump' },
  ];

  start() {
    this.velocity = 0;
    this.jumpCount = 0;
    this.maxJumps = this.doubleJump ? 2 : 1;
  }

  update(deltaTime) {
    const input = this.gameObject.engine.input;

    // Detect jump input
    if (input.isKeyJustPressed(this.jumpKey) && this.jumpCount < this.maxJumps) {
      this.velocity = this.jumpForce;
      this.jumpCount++;
    }

    // Apply gravity
    this.velocity -= 20 * deltaTime;
    this.gameObject.position.y += this.velocity * deltaTime;

    // Ground detection
    if (this.gameObject.position.y <= this.groundLevel) {
      this.gameObject.position.y = this.groundLevel;
      this.velocity = 0;
      this.jumpCount = 0;
    }
  }
}
```

#### Trigger Components

```javascript
// Area trigger
class TriggerZone extends Component {
  static displayName = 'Trigger Zone';
  static icon = '⚡';
  static category = 'Trigger';

  getDefaultConfig() {
    return {
      size: [2, 2, 2],
      onEnter: null, // Event: on enter
      onExit: null, // Event: on exit
      targetTag: '', // Detect objects with a specific tag
    };
  }

  static properties = [
    { name: 'size', type: 'vector3', label: 'Zone Size' },
    { name: 'onEnter', type: 'event', label: 'Enter Event' },
    { name: 'onExit', type: 'event', label: 'Exit Event' },
    { name: 'targetTag', type: 'string', label: 'Target Tag' },
  ];

  start() {
    this.objectsInside = new Set();
  }

  update(deltaTime) {
    const allObjects = this.gameObject.engine.sceneManager.getAllGameObjects();

    for (const obj of allObjects) {
      if (obj === this.gameObject) continue;
      if (this.targetTag && !obj.tags.includes(this.targetTag)) continue;

      const isInside = this.checkInside(obj);
      const wasInside = this.objectsInside.has(obj.id);

      if (isInside && !wasInside) {
        this.objectsInside.add(obj.id);
        this.triggerEvent('onEnter', obj);
      } else if (!isInside && wasInside) {
        this.objectsInside.delete(obj.id);
        this.triggerEvent('onExit', obj);
      }
    }
  }

  checkInside(other) {
    const halfSize = new THREE.Vector3(...this.size).multiplyScalar(0.5);
    const pos = this.gameObject.position;
    const otherPos = other.position;

    return (
      Math.abs(otherPos.x - pos.x) <= halfSize.x &&
      Math.abs(otherPos.y - pos.y) <= halfSize.y &&
      Math.abs(otherPos.z - pos.z) <= halfSize.z
    );
  }

  triggerEvent(eventName, otherObject) {
    const event = this[eventName];
    if (event && typeof event === 'function') {
      event(otherObject);
    }
  }
}
```

#### Animation Components

```javascript
// Simple animation playback
class PlayAnimation extends Component {
  static displayName = 'Play Animation';
  static icon = '🎬';
  static category = 'Animation';

  getDefaultConfig() {
    return {
      animationName: '',
      loop: true,
      speed: 1,
      autoPlay: true,
    };
  }

  static properties = [
    { name: 'animationName', type: 'animation', label: 'Animation' },
    { name: 'loop', type: 'boolean', label: 'Loop' },
    { name: 'speed', type: 'number', label: 'Speed', min: 0.1, max: 5 },
    { name: 'autoPlay', type: 'boolean', label: 'Auto Play' },
  ];

  start() {
    if (this.autoPlay) {
      this.play();
    }
  }

  play() {
    const mixer = this.gameObject.animationMixer;
    if (mixer && this.animationName) {
      const action = mixer.clipAction(this.animationName);
      action.setLoop(this.loop ? THREE.LoopRepeat : THREE.LoopOnce);
      action.timeScale = this.speed;
      action.play();
    }
  }
}

// Color pulse
class ColorPulse extends Component {
  static displayName = 'Color Pulse';
  static icon = '🌈';
  static category = 'Animation';

  getDefaultConfig() {
    return {
      color1: '#ff0000',
      color2: '#0000ff',
      speed: 1,
    };
  }

  static properties = [
    { name: 'color1', type: 'color', label: 'Color 1' },
    { name: 'color2', type: 'color', label: 'Color 2' },
    { name: 'speed', type: 'number', label: 'Speed', min: 0.1, max: 10 },
  ];

  update(deltaTime) {
    const time = this.gameObject.engine.time * this.speed;
    const t = (Math.sin(time) + 1) / 2;

    const color1 = new THREE.Color(this.color1);
    const color2 = new THREE.Color(this.color2);

    const material = this.gameObject.getComponent('MeshRenderer')?.material;
    if (material) {
      material.color.lerpColors(color1, color2, t);
    }
  }
}
```

### 2.3 Component Registration System

```javascript
// Component registry
const ComponentRegistry = {
  components: new Map(),
  categories: new Map(),

  register(componentClass) {
    const name = componentClass.name;
    this.components.set(name, componentClass);

    // Organize by category
    const category = componentClass.category || 'Other';
    if (!this.categories.has(category)) {
      this.categories.set(category, []);
    }
    this.categories.get(category).push(componentClass);
  },

  get(name) {
    return this.components.get(name);
  },

  getByCategory(category) {
    return this.categories.get(category) || [];
  },

  getAllCategories() {
    return Array.from(this.categories.keys());
  },
};

// Register all preset components
ComponentRegistry.register(MoveForward);
ComponentRegistry.register(KeyboardMovement);
ComponentRegistry.register(FollowTarget);
ComponentRegistry.register(RotateContinuous);
ComponentRegistry.register(LookAtTarget);
ComponentRegistry.register(SimpleGravity);
ComponentRegistry.register(JumpOnKey);
ComponentRegistry.register(TriggerZone);
ComponentRegistry.register(PlayAnimation);
ComponentRegistry.register(ColorPulse);
```
---

## 4.3 Level 2: Block Programming System

### 3.1 Block Types

```javascript
// Block base class
class Block {
  constructor(config = {}) {
    this.id = generateUUID();
    this.type = this.constructor.type;
    this.next = null; // Next block
    this.inputs = {}; // Input connections
    this.config = config; // Configuration parameters
  }

  // Execute the block logic
  execute(context) {
    throw new Error('Subclasses must implement the execute method');
  }
}

// Event block (trigger)
class EventBlock extends Block {
  static type = 'event';
  static category = 'Event';
}

// Condition block
class ConditionBlock extends Block {
  static type = 'condition';
  static category = 'Condition';
}

// Action block
class ActionBlock extends Block {
  static type = 'action';
  static category = 'Action';
}

// Value block
class ValueBlock extends Block {
  static type = 'value';
  static category = 'Value';
}
```

### 3.2 Preset Blocks

```javascript
// Event: game start
class OnGameStart extends EventBlock {
  static displayName = 'When the game starts';
  static icon = '▶️';

  execute(context) {
    // Trigger the next block in the chain
    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Event: key pressed
class OnKeyPress extends EventBlock {
  static displayName = 'When a key is pressed';
  static icon = '⌨️';

  constructor(config) {
    super(config);
    this.key = config.key || 'Space';
  }

  static properties = [{ name: 'key', type: 'key', label: 'Key' }];

  execute(context) {
    const input = context.engine.input;
    if (input.isKeyJustPressed(this.key)) {
      if (this.next) {
        this.next.execute(context);
      }
    }
  }
}

// Event: collision occurs
class OnCollision extends EventBlock {
  static displayName = 'When a collision occurs';
  static icon = '💥';

  constructor(config) {
    super(config);
    this.targetTag = config.targetTag || '';
  }

  static properties = [{ name: 'targetTag', type: 'string', label: 'Target Tag' }];

  execute(context) {
    // Triggered by the physics system
  }
}

// Condition: if
class IfCondition extends ConditionBlock {
  static displayName = 'If';
  static icon = '❓';

  constructor(config) {
    super(config);
    this.condition = config.condition; // Connected to a value block
    this.trueBranch = null; // The true branch
    this.falseBranch = null; // The false branch
  }

  execute(context) {
    const result = this.condition ? this.condition.execute(context) : false;

    if (result && this.trueBranch) {
      this.trueBranch.execute(context);
    } else if (!result && this.falseBranch) {
      this.falseBranch.execute(context);
    }

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: move object
class MoveObject extends ActionBlock {
  static displayName = 'Move Object';
  static icon = '➡️';

  constructor(config) {
    super(config);
    this.target = config.target;
    this.direction = config.direction;
    this.distance = config.distance;
  }

  static properties = [
    { name: 'target', type: 'gameObject', label: 'Target Object' },
    { name: 'direction', type: 'vector3', label: 'Direction' },
    { name: 'distance', type: 'number', label: 'Distance' },
  ];

  execute(context) {
    const target = this.target || context.gameObject;
    const direction = new THREE.Vector3(...this.direction).normalize();
    target.position.add(direction.multiplyScalar(this.distance));

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: set position
class SetPosition extends ActionBlock {
  static displayName = 'Set Position';
  static icon = '📍';

  constructor(config) {
    super(config);
    this.target = config.target;
    this.position = config.position;
  }

  static properties = [
    { name: 'target', type: 'gameObject', label: 'Target Object' },
    { name: 'position', type: 'vector3', label: 'Position' },
  ];

  execute(context) {
    const target = this.target || context.gameObject;
    target.position.set(...this.position);

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: play sound
class PlaySound extends ActionBlock {
  static displayName = 'Play Sound';
  static icon = '🔊';

  constructor(config) {
    super(config);
    this.sound = config.sound;
    this.volume = config.volume || 1;
  }

  static properties = [
    { name: 'sound', type: 'audio', label: 'Sound' },
    { name: 'volume', type: 'number', label: 'Volume', min: 0, max: 1 },
  ];

  execute(context) {
    context.engine.audio.play(this.sound, this.volume);

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: destroy object
class DestroyObject extends ActionBlock {
  static displayName = 'Destroy Object';
  static icon = '🗑️';

  constructor(config) {
    super(config);
    this.target = config.target;
  }

  static properties = [{ name: 'target', type: 'gameObject', label: 'Target Object' }];

  execute(context) {
    const target = this.target || context.gameObject;
    context.engine.sceneManager.destroy(target);

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: spawn object
class SpawnObject extends ActionBlock {
  static displayName = 'Spawn Object';
  static icon = '✨';

  constructor(config) {
    super(config);
    this.prefab = config.prefab;
    this.position = config.position;
  }

  static properties = [
    { name: 'prefab', type: 'prefab', label: 'Prefab' },
    { name: 'position', type: 'vector3', label: 'Position' },
  ];

  execute(context) {
    const instance = context.engine.sceneManager.instantiate(this.prefab);
    instance.position.set(...this.position);

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Value: get position
class GetPosition extends ValueBlock {
  static displayName = 'Get Position';
  static icon = '📍';

  constructor(config) {
    super(config);
    this.target = config.target;
  }

  static properties = [{ name: 'target', type: 'gameObject', label: 'Target Object' }];

  execute(context) {
    const target = this.target || context.gameObject;
    return [target.position.x, target.position.y, target.position.z];
  }
}

// Value: math operation
class MathOperation extends ValueBlock {
  static displayName = 'Math Operation';
  static icon = '🔢';

  constructor(config) {
    super(config);
    this.operation = config.operation; // "add", "subtract", "multiply", "divide"
    this.value1 = config.value1;
    this.value2 = config.value2;
  }

  static properties = [
    { name: 'operation', type: 'select', label: 'Operation', options: ['Add', 'Subtract', 'Multiply', 'Divide'] },
    { name: 'value1', type: 'number', label: 'Value 1' },
    { name: 'value2', type: 'number', label: 'Value 2' },
  ];

  execute(context) {
    const v1 = typeof this.value1 === 'object' ? this.value1.execute(context) : this.value1;
    const v2 = typeof this.value2 === 'object' ? this.value2.execute(context) : this.value2;

    switch (this.operation) {
      case 'add':
        return v1 + v2;
      case 'subtract':
        return v1 - v2;
      case 'multiply':
        return v1 * v2;
      case 'divide':
        return v2 !== 0 ? v1 / v2 : 0;
    }
  }
}
```

### 3.3 Block Programming Visual Data Structure

```javascript
// Block program structure
const blockProgram = {
  id: 'program-1',
  name: 'Player Control',
  gameObjectId: 'player-uuid',
  blocks: [
    {
      id: 'block-1',
      type: 'OnKeyPress',
      config: { key: 'W' },
      next: 'block-2',
    },
    {
      id: 'block-2',
      type: 'MoveObject',
      config: {
        target: null, // null means the current object
        direction: [0, 0, -1],
        distance: 0.5,
      },
      next: null,
    },
    {
      id: 'block-3',
      type: 'OnKeyPress',
      config: { key: 'Space' },
      next: 'block-4',
    },
    {
      id: 'block-4',
      type: 'PlaySound',
      config: {
        sound: 'jump.mp3',
        volume: 0.8,
      },
      next: 'block-5',
    },
    {
      id: 'block-5',
      type: 'MoveObject',
      config: {
        target: null,
        direction: [0, 1, 0],
        distance: 2,
      },
      next: null,
    },
  ],
};
```
---

## 4.4 Level 3: Simplified Script System

### 4.1 Script Syntax Design

```javascript
// Simplified script syntax example
const scriptExample = `
// Player controller script
extends GameObject

// Property definitions (editable in the Inspector)
property speed = 5
property jumpForce = 10
property groundTag = "Ground"

// Internal variables
var velocity = Vector3(0, 0, 0)
var isGrounded = false

// Lifecycle functions
func start():
    print("Player initialized")
    position = Vector3(0, 5, 0)

func update(delta):
    # Movement controls
    if Input.is_key_pressed("W"):
        move_forward(speed * delta)
    if Input.is_key_pressed("S"):
        move_backward(speed * delta)
    if Input.is_key_pressed("A"):
        move_left(speed * delta)
    if Input.is_key_pressed("D"):
        move_right(speed * delta)
    
    # Jump
    if Input.is_key_just_pressed("Space") and isGrounded:
        velocity.y = jumpForce
        isGrounded = false
    
    # Apply gravity
    velocity.y -= 20 * delta
    position += velocity * delta
    
    # Ground detection
    if position.y <= 0:
        position.y = 0
        velocity.y = 0
        isGrounded = true

func on_collision_enter(other):
    if other.has_tag("Coin"):
        other.destroy()
        print("Coin collected!")
`;
```

### 4.2 Script Parser

```javascript
class ScriptParser {
  constructor() {
    this.keywords = [
      'extends',
      'property',
      'var',
      'func',
      'if',
      'else',
      'for',
      'while',
      'return',
      'and',
      'or',
      'not',
    ];
  }

  parse(source) {
    const lines = source
      .split('\n')
      .map((l) => l.trim())
      .filter((l) => l && !l.startsWith('#'));
    const ast = {
      extends: null,
      properties: [],
      variables: [],
      functions: [],
    };

    let currentFunction = null;

    for (const line of lines) {
      // Parse "extends"
      if (line.startsWith('extends ')) {
        ast.extends = line.substring(8).trim();
      }
      // Parse "property"
      else if (line.startsWith('property ')) {
        const match = line.match(/property\s+(\w+)\s*=\s*(.+)/);
        if (match) {
          ast.properties.push({
            name: match[1],
            value: this.parseValue(match[2]),
          });
        }
      }
      // Parse "var"
      else if (line.startsWith('var ')) {
        const match = line.match(/var\s+(\w+)\s*=\s*(.+)/);
        if (match) {
          ast.variables.push({
            name: match[1],
            value: this.parseValue(match[2]),
          });
        }
      }
      // Parse "func"
      else if (line.startsWith('func ')) {
        const match = line.match(/func\s+(\w+)\s*\(([^)]*)\)\s*:?/);
        if (match) {
          currentFunction = {
            name: match[1],
            params: match[2]
              .split(',')
              .map((p) => p.trim())
              .filter((p) => p),
            body: [],
          };
          ast.functions.push(currentFunction);
        }
      }
      // Parse the function body
      else if (currentFunction) {
        currentFunction.body.push(this.parseStatement(line));
      }
    }

    return ast;
  }

  parseValue(valueStr) {
    valueStr = valueStr.trim();

    // Number
    if (/^-?\d+(\.\d+)?$/.test(valueStr)) {
      return parseFloat(valueStr);
    }
    // String
    if (valueStr.startsWith('"') && valueStr.endsWith('"')) {
      return valueStr.slice(1, -1);
    }
    // Vector3
    if (valueStr.startsWith('Vector3(')) {
      const match = valueStr.match(/Vector3\(([^)]+)\)/);
      if (match) {
        const values = match[1].split(',').map((v) => parseFloat(v.trim()));
        return { type: 'Vector3', values };
      }
    }
    // Boolean
    if (valueStr === 'true') return true;
    if (valueStr === 'false') return false;

    return valueStr; // Variable name or other
  }

  parseStatement(line) {
    // Simplified statement parsing
    return { raw: line };
  }
}
```

### 4.3 Script Runtime

```javascript
class ScriptRuntime {
  constructor(gameObject, ast) {
    this.gameObject = gameObject;
    this.ast = ast;
    this.variables = {};

    // Initialize variables
    for (const prop of ast.properties) {
      this.variables[prop.name] = this.evaluateValue(prop.value);
    }
    for (const variable of ast.variables) {
      this.variables[variable.name] = this.evaluateValue(variable.value);
    }
  }

  evaluateValue(value) {
    if (typeof value === 'object' && value.type === 'Vector3') {
      return new THREE.Vector3(...value.values);
    }
    return value;
  }

  callFunction(name, ...args) {
    const func = this.ast.functions.find((f) => f.name === name);
    if (!func) return;

    // Create a local scope
    const localScope = { ...this.variables };

    // Bind parameters
    func.params.forEach((param, i) => {
      localScope[param] = args[i];
    });

    // Execute the function body
    for (const statement of func.body) {
      this.executeStatement(statement, localScope);
    }
  }

  executeStatement(statement, scope) {
    const line = statement.raw;

    // Parse and execute the statement
    // A more complete interpreter implementation is needed here
    // The simplified version only handles basic statements

    // position = Vector3(...)
    if (line.includes('position =')) {
      const match = line.match(/position\s*=\s*Vector3\(([^)]+)\)/);
      if (match) {
        const values = match[1].split(',').map((v) => this.evaluateExpression(v.trim(), scope));
        this.gameObject.position.set(...values);
      }
    }

    // move_forward(...)
    if (line.includes('move_forward(')) {
      const match = line.match(/move_forward\(([^)]+)\)/);
      if (match) {
        const distance = this.evaluateExpression(match[1], scope);
        const forward = new THREE.Vector3(0, 0, -1);
        forward.applyQuaternion(this.gameObject.quaternion);
        this.gameObject.position.add(forward.multiplyScalar(distance));
      }
    }

    // print(...)
    if (line.includes('print(')) {
      const match = line.match(/print\(([^)]+)\)/);
      if (match) {
        console.log(this.evaluateExpression(match[1], scope));
      }
    }
  }

  evaluateExpression(expr, scope) {
    expr = expr.trim();

    // Number
    if (/^-?\d+(\.\d+)?$/.test(expr)) {
      return parseFloat(expr);
    }

    // Variable
    if (scope[expr] !== undefined) {
      return scope[expr];
    }

    // Simple multiplication (speed * delta)
    if (expr.includes('*')) {
      const parts = expr.split('*').map((p) => this.evaluateExpression(p.trim(), scope));
      return parts.reduce((a, b) => a * b, 1);
    }

    return expr;
  }
}
```
---

## 4.5 Level 4: JavaScript Script System

### 5.1 Script Component Structure

```javascript
// User-written JavaScript script
class PlayerController extends ScriptComponent {
  // Properties displayed in the Inspector
  static properties = {
    speed: { type: 'number', default: 5, min: 0, max: 20 },
    jumpForce: { type: 'number', default: 10 },
    mouseSensitivity: { type: 'number', default: 0.1 },
  };

  // Initialization
  start() {
    this.velocity = new THREE.Vector3();
    this.isGrounded = false;

    // Get references to other components
    this.rigidbody = this.getComponent('Rigidbody');
    this.camera = this.findObjectByName('MainCamera');
  }

  // Update every frame
  update(deltaTime) {
    this.handleMovement(deltaTime);
    this.handleJump();
    this.handleMouseLook();
  }

  handleMovement(deltaTime) {
    const input = this.engine.input;
    const moveDir = new THREE.Vector3();

    if (input.isKeyDown('W')) moveDir.z -= 1;
    if (input.isKeyDown('S')) moveDir.z += 1;
    if (input.isKeyDown('A')) moveDir.x -= 1;
    if (input.isKeyDown('D')) moveDir.x += 1;

    if (moveDir.length() > 0) {
      moveDir.normalize();
      moveDir.applyQuaternion(this.gameObject.quaternion);
      this.gameObject.position.add(moveDir.multiplyScalar(this.speed * deltaTime));
    }
  }

  handleJump() {
    const input = this.engine.input;

    if (input.isKeyJustPressed('Space') && this.isGrounded) {
      this.velocity.y = this.jumpForce;
      this.isGrounded = false;
    }
  }

  handleMouseLook() {
    const input = this.engine.input;
    const mouseDelta = input.getMouseDelta();

    this.gameObject.rotation.y -= mouseDelta.x * this.mouseSensitivity;
  }

  // Collision callback
  onCollisionEnter(other) {
    if (other.hasTag('Ground')) {
      this.isGrounded = true;
    }
  }

  // Trigger callback
  onTriggerEnter(other) {
    if (other.hasTag('Coin')) {
      other.destroy();
      this.engine.emit('coinCollected');
    }
  }
}
```

### 5.2 Script Loading System

```javascript
class ScriptLoader {
  constructor(engine) {
    this.engine = engine;
    this.loadedScripts = new Map();
  }

  // Load a script from text
  loadFromSource(source, className) {
    try {
      // Create a safe execution environment
      const sandbox = this.createSandbox();

      // Execute the script
      const script = new Function(
        'THREE',
        'GameObject',
        'Component',
        'Vector3',
        'Input',
        'Time',
        `${source}\n return ${className};`
      )(
        sandbox.THREE,
        sandbox.GameObject,
        sandbox.Component,
        sandbox.Vector3,
        sandbox.Input,
        sandbox.Time
      );

      this.loadedScripts.set(className, script);
      return script;
    } catch (error) {
      console.error(`Script failed to load: ${error.message}`);
      return null;
    }
  }

  // Create a sandbox environment
  createSandbox() {
    return {
      THREE: THREE,
      GameObject: GameObject,
      Component: Component,
      Vector3: THREE.Vector3,
      Input: this.engine.input.createProxy(),
      Time: {
        deltaTime: () => this.engine.deltaTime,
        time: () => this.engine.time,
      },
    };
  }

  // Instantiate a script component
  instantiate(className, gameObject, config = {}) {
    const ScriptClass = this.loadedScripts.get(className);
    if (!ScriptClass) {
      console.error(`Script not found: ${className}`);
      return null;
    }

    const instance = new ScriptClass(gameObject, config);
    return instance;
  }
}
```

---

## 4.6 Event System Design

### 6.1 Event Manager

```javascript
class EventManager {
  constructor() {
    this.listeners = new Map();
  }

  // Subscribe to an event
  on(eventName, callback, context = null) {
    if (!this.listeners.has(eventName)) {
      this.listeners.set(eventName, []);
    }

    this.listeners.get(eventName).push({
      callback,
      context,
      once: false,
    });
  }

  // Subscribe to a one-time event
  once(eventName, callback, context = null) {
    if (!this.listeners.has(eventName)) {
      this.listeners.set(eventName, []);
    }

    this.listeners.get(eventName).push({
      callback,
      context,
      once: true,
    });
  }

  // Unsubscribe
  off(eventName, callback) {
    if (!this.listeners.has(eventName)) return;

    const listeners = this.listeners.get(eventName);
    const index = listeners.findIndex((l) => l.callback === callback);

    if (index !== -1) {
      listeners.splice(index, 1);
    }
  }

  // Emit an event
  emit(eventName, ...args) {
    if (!this.listeners.has(eventName)) return;

    const listeners = this.listeners.get(eventName);
    const toRemove = [];

    for (const listener of listeners) {
      if (listener.context) {
        listener.callback.call(listener.context, ...args);
      } else {
        listener.callback(...args);
      }

      if (listener.once) {
        toRemove.push(listener);
      }
    }

    // Remove one-time listeners
    for (const listener of toRemove) {
      listeners.splice(listeners.indexOf(listener), 1);
    }
  }
}
```

### 6.2 Predefined Events

```javascript
// Built-in engine events
const EngineEvents = {
  // Lifecycle events
  GAME_START: 'game:start',
  GAME_PAUSE: 'game:pause',
  GAME_RESUME: 'game:resume',
  GAME_STOP: 'game:stop',

  // Scene events
  SCENE_LOADED: 'scene:loaded',
  SCENE_UNLOADED: 'scene:unloaded',
  OBJECT_CREATED: 'object:created',
  OBJECT_DESTROYED: 'object:destroyed',

  // Physics events
  COLLISION_ENTER: 'physics:collisionEnter',
  COLLISION_EXIT: 'physics:collisionExit',
  TRIGGER_ENTER: 'physics:triggerEnter',
  TRIGGER_EXIT: 'physics:triggerExit',

  // Input events
  KEY_DOWN: 'input:keyDown',
  KEY_UP: 'input:keyUp',
  MOUSE_DOWN: 'input:mouseDown',
  MOUSE_UP: 'input:mouseUp',
  MOUSE_MOVE: 'input:mouseMove',

  // Custom events
  CUSTOM: 'custom',
};
```

---

## 4.7 Inspector Panel Integration

### 7.1 Property Editor Component

```jsx
// Component editing section in InspectorPanel.jsx
function ComponentEditor({ component, onUpdate }) {
  const properties = component.constructor.properties || [];

  return (
    <div className="component-editor">
      <div className="component-header">
        <span className="component-icon">{component.constructor.icon}</span>
        <span className="component-name">{component.constructor.displayName}</span>
        <button className="remove-btn" onClick={() => onRemove(component)}>
          ×
        </button>
      </div>

      <div className="component-properties">
        {properties.map((prop) => (
          <PropertyField
            key={prop.name}
            property={prop}
            value={component[prop.name]}
            onChange={(value) => onUpdate(component, prop.name, value)}
          />
        ))}
      </div>
    </div>
  );
}

function PropertyField({ property, value, onChange }) {
  switch (property.type) {
    case 'number':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <input
            type="number"
            value={value}
            min={property.min}
            max={property.max}
            step={property.step || 1}
            onChange={(e) => onChange(parseFloat(e.target.value))}
          />
        </div>
      );

    case 'vector3':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <div className="vector-inputs">
            <input
              type="number"
              value={value[0]}
              step="0.1"
              onChange={(e) => onChange([parseFloat(e.target.value), value[1], value[2]])}
            />
            <input
              type="number"
              value={value[1]}
              step="0.1"
              onChange={(e) => onChange([value[0], parseFloat(e.target.value), value[2]])}
            />
            <input
              type="number"
              value={value[2]}
              step="0.1"
              onChange={(e) => onChange([value[0], value[1], parseFloat(e.target.value)])}
            />
          </div>
        </div>
      );

    case 'boolean':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <input type="checkbox" checked={value} onChange={(e) => onChange(e.target.checked)} />
        </div>
      );

    case 'color':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <input type="color" value={value} onChange={(e) => onChange(e.target.value)} />
        </div>
      );

    case 'key':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <KeyInput value={value} onChange={onChange} />
        </div>
      );

    case 'gameObject':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <GameObjectSelector value={value} onChange={onChange} />
        </div>
      );

    case 'event':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <EventEditor value={value} onChange={onChange} />
        </div>
      );

    default:
      return null;
  }
}
```

### 7.2 Add Component Panel

```jsx
function AddComponentPanel({ onAdd, onClose }) {
  const categories = ComponentRegistry.getAllCategories();
  const [selectedCategory, setSelectedCategory] = useState(categories[0]);

  return (
    <div className="add-component-panel">
      <div className="panel-header">
        <h3>Add Component</h3>
        <button onClick={onClose}>×</button>
      </div>

      <div className="category-tabs">
        {categories.map((cat) => (
          <button
            key={cat}
            className={cat === selectedCategory ? 'active' : ''}
            onClick={() => setSelectedCategory(cat)}
          >
            {cat}
          </button>
        ))}
      </div>

      <div className="component-list">
        {ComponentRegistry.getByCategory(selectedCategory).map((comp) => (
          <div key={comp.name} className="component-item" onClick={() => onAdd(comp.name)}>
            <span className="icon">{comp.icon}</span>
            <span className="name">{comp.displayName}</span>
            <span className="description">{comp.description || ''}</span>
          </div>
        ))}
      </div>
    </div>
  );
}
```
---

## 4.8 Data Serialization

### 8.1 Scene Save Format

```javascript
// Scene data structure
const sceneData = {
  version: '1.0',
  name: 'MyScene',

  // GameObject list
  objects: [
    {
      id: 'obj-1',
      name: 'Player',
      tags: ['Player'],

      // Transform
      transform: {
        position: [0, 1, 0],
        rotation: [0, 0, 0],
        scale: [1, 1, 1],
      },

      // Rendering
      mesh: {
        type: 'cube', // or "sphere", "plane", "model:uuid"
        material: {
          color: '#4a90d9',
          metalness: 0.3,
          roughness: 0.7,
        },
      },

      // Components
      components: [
        {
          type: 'KeyboardMovement',
          config: {
            forwardKey: 'W',
            backwardKey: 'S',
            leftKey: 'A',
            rightKey: 'D',
            speed: 5,
          },
        },
        {
          type: 'JumpOnKey',
          config: {
            jumpKey: 'Space',
            jumpForce: 10,
            doubleJump: true,
          },
        },
      ],

      // Block programs
      blockPrograms: [
        {
          id: 'bp-1',
          name: 'Collect Coins',
          blocks: [
            { id: 'b1', type: 'OnTriggerEnter', config: { targetTag: 'Coin' }, next: 'b2' },
            { id: 'b2', type: 'DestroyObject', config: { target: 'other' }, next: 'b3' },
            { id: 'b3', type: 'PlaySound', config: { sound: 'coin.mp3' }, next: null },
          ],
        },
      ],

      // Child objects
      children: [],
    },
  ],

  // Asset references
  assets: [
    { id: 'asset-1', type: 'model', path: 'models/character.glb' },
    { id: 'asset-2', type: 'audio', path: 'sounds/jump.mp3' },
  ],
};
```

### 8.2 Export to Runtime Format

```javascript
class SceneExporter {
  export(scene) {
    const runtimeScene = {
      objects: [],
    };

    for (const obj of scene.objects) {
      const runtimeObj = {
        id: obj.id,
        transform: obj.transform,
        mesh: obj.mesh,
        scripts: [],
      };

      // Convert components to runtime scripts
      for (const comp of obj.components) {
        runtimeObj.scripts.push({
          type: 'component',
          name: comp.type,
          config: comp.config,
        });
      }

      // Convert block programs to runtime scripts
      for (const program of obj.blockPrograms) {
        runtimeObj.scripts.push({
          type: 'blocks',
          program: program,
        });
      }

      runtimeScene.objects.push(runtimeObj);
    }

    return JSON.stringify(runtimeScene, null, 2);
  }
}
```

---

## 4.9 Implementation Priority

### Phase 1 (MVP)

1. ✅ Component base class and registration system
2. ✅ Basic preset components (movement, rotation, jumping)
3. ✅ Inspector panel component editing
4. ✅ Event system basics

### Phase 2

1. Block programming visual editor
2. Block execution engine
3. More preset components

### Phase 3

1. Simplified script parser
2. Script runtime
3. Script editor UI

### Phase 4

1. JavaScript script support
2. Script hot reload
3. Debugging tools

---

## 4.10 Summary

This scripting system uses a layered design, from zero-code preset components to full JavaScript support, meeting the needs of users at different levels:

| Level   | Target Users    | Learning Cost | Flexibility |
| ------- | --------------- | ------------- | ----------- |
| Level 1 | Complete beginners | None          | Low         |
| Level 2 | Beginners       | Low           | Medium      |
| Level 3 | Advanced users  | Medium        | High        |
| Level 4 | Professional developers | High    | Full        |

It is recommended to start implementing from Level 1 and expand upward step by step, allowing users to transition naturally to higher levels as their skills improve.
---

# Chapter 5: Voxel Editor and Skeletal Animation Engine

> Version: v1.0 | Date: 2026-06-04
> Status: Planning

---

## 5.1 Vision and Positioning

Astra3DEngine (hereinafter referred to as **A3DE**) will evolve from the current 3D scene editor into a complete workbench that includes a **model creation tool + skeletal animation engine**. Users can complete the entire pipeline from "creating an object" to "making it move" within the same ecosystem.

### Core Goals

1. Built-in **Voxel Editor**: build GLTF models from fixed-size blocks, running as a standalone interface
2. Built-in **Animation Engine**: integrated inside the A3DE main editor, supporting bone creation, keyframe editing, animation playback and blending
3. Establish a **HOME Workbench**: a unified entry for managing projects, the asset library, and switching between tool interfaces
4. Establish a **global asset library**: a cross-project shared asset center where editor outputs are stored for reference by all projects

---

## 5.2 Overall Architecture

```mermaid
graph TD
    HOME["HOME Workbench"]
    A3DE["A3DE Editor (scene editing + animation engine)"]
    VOX["Voxel Editor (model creation)"]
    RECENT["Recent Projects List"]
    RES["Personal Asset Library (global)"]
    MODELS["Models (.glb / .avox)"]
    MATS["Materials"]
    TEX["Textures"]
    ANIM["Animations (.anim)"]

    HOME --> RECENT
    HOME --> A3DE
    HOME --> VOX
    HOME --> RES
    RES --> MODELS
    RES --> MATS
    RES --> TEX
    RES --> ANIM
```

### Architecture Principles

| Principle              | Description                                                                 |
| ---------------------- | ---------------------------------------------------------------------------- |
| **HOME is a container** | Like the VS Code Activity Bar or Unity Hub, it provides project management and tool entry |
| **A3DE and Voxel Editor are peer-level** | Both are first-level interfaces under HOME, each running independently        |
| **Globally shared asset library** | Models produced by the Voxel Editor are stored in the asset library, referenceable by any project |
| **Projects only store references** | Project files record resource paths/IDs without copying the resources themselves |

### Data Flow

```mermaid
sequenceDiagram
    participant V as "Voxel Editor (standalone)"
    participant A as "Global Asset Library"
    participant E as "A3DE Editor (built-in)"

    V->>A: Create model character.glb
    A->>E: character.glb
    Note over E: Drag into scene, bind bones / create skeleton, edit keyframe animation
    E->>A: animation.anim (optional export)
```

---

## 5.3 Module A: Voxel Editor

### 3.1 Positioning

- **Standalone interface**: not a popup inside A3DE, but a peer-level page under HOME
- **Asset creation tool**: voxel modeling experience similar to Blockbench / MagicaVoxel
- **Output**: GLTF/GLB models → stored into the global asset library

### 3.2 Technical Approach

#### Rendering Core: InstancedMesh

This is the critical performance decision. Three.js `InstancedMesh` is used to render tens of thousands of blocks smoothly:

| Comparison           | Option A: One Mesh per Block | Option B: InstancedMesh (chosen) | Option C: Merged geometry |
| -------------------- | ---------------------------- | -------------------------------- | ------------------------- |
| Draw Calls           | N (once per block)           | **1 (all)**                      | 1                         |
| 10000 blocks FPS     | ~5                           | **60+**                          | 60+                       |
| Individual picking   | Natively supported           | Requires extra implementation    | Difficult                 |
| Dynamic add/remove   | Natively supported           | Requires updating matrix array   | Requires rebuilding geometry |
| Suitable scenarios   | Few blocks                   | **Large numbers of dynamic blocks** | Static models          |

```javascript
// Core rendering architecture sketch
class VoxelRenderer {
  constructor(scene, maxVoxels = 65536) {
    this.geometry = new THREE.BoxGeometry(1, 1, 1);
    this.material = new THREE.MeshStandardMaterial({ vertexColors: true });
    this.mesh = new THREE.InstancedMesh(this.geometry, this.material, maxVoxels);
    this.mesh.instanceMatrix = new THREE.InstancedBufferAttribute(
      new Float32Array(maxVoxels * 16),
      16 // 4x4 matrix
    );
    this.mesh.instanceColor = new THREE.InstancedBufferAttribute(
      new Float32Array(maxVoxels * 4),
      4 // RGBA
    );
    this.count = 0; // Current number of active blocks
    scene.add(this.mesh);
  }

  // Update the position and color of a single block
  updateVoxel(index, position, color) {
    const matrix = new THREE.Matrix4().setPosition(position);
    this.mesh.setMatrixAt(index, matrix);
    this.mesh.setColorAt(index, color);
    this.mesh.instanceMatrix.needsUpdate = true;
    if (this.mesh.instanceColor) this.mesh.instanceColor.needsUpdate = true;
  }
}
```

#### Picking Approach (Raycasting)

Because InstancedMesh does not directly support per-instance raycasting, the following strategy is used:

```javascript
// Option: virtual grid + Raycaster
// 1. Maintain an invisible grid helper layer (or spatial hashing)
// 2. Query the nearest block position during Raycaster ray testing
// 3. Or use a GPU Picker (render each instance as a unique color, then read back pixels)
```

### 3.3 Data Structure

```typescript
// Project data format (.avox)
interface VoxelProject {
  name: string;
  version: string;

  // Grid configuration
  voxelSize: number; // Unit size of a block (defaults to 1)
  gridSize: { x: number; y: number; z: number }; // Grid extent

  // Block data
  voxels: Voxel[];

  // Groups/layers (correspond to future bone binding)
  groups: VoxelGroup[];

  // Palette
  palette: string[]; // HEX color array

  // Metadata
  meta: {
    created: string;
    modified: string;
    author?: string;
  };
}

interface Voxel {
  id: string; // Unique identifier
  position: [number, number, number]; // Grid coordinates (integers)
  colorIndex: number; // Palette index
  groupId: string; // ID of the group it belongs to
}

interface VoxelGroup {
  id: string;
  name: string; // e.g. "Head", "Body", "LeftArm"
  parentId: string | null; // Parent group ID (null = root node)
  pivot: [number, number, number]; // Group origin (used as rotation pivot)
  transform: {
    position: [number, number, number];
    rotation: [number, number, number]; // Euler angles (degrees)
    scale: [number, number, number];
  };
}
```

### 3.4 Feature Planning

#### Phase 1 — Core Modeling (MVP)

| Feature           | Description                                        | Priority |
| ----------------- | -------------------------------------------------- | -------- |
| **3D viewport**   | OrbitControls rotate/zoom/pan, grid ground reference | P0       |
| **Brush tool**    | Click a grid face to add a block, hold and drag to paint continuously | P0 |
| **Eraser tool**   | Click/drag to delete blocks                         | P0       |
| **Select tool**   | Click to select a single block, box-select multiple blocks | P0 |
| **Move tool**     | TransformControls Gizmo to move selected blocks     | P0       |
| **Palette**       | Preset color panel + custom color picker            | P0       |
| **Undo/Redo**     | Action history stack (at least 50 steps)            | P0       |
| **Layers/Groups** | Tree hierarchy panel, supports nested groups        | P1       |
| **Mirrored painting** | X/Y/Z axis symmetric painting mode               | P1       |
| **Shortcuts**     | G (move)/R (rotate)/S (scale)/Delete/Ctrl+Z, etc.   | P1       |

#### Phase 2 — Export / Import

| Feature              | Description                                        | Priority |
| -------------------- | -------------------------------------------------- | -------- |
| **Export GLTF/GLB**  | Merge blocks into a single Mesh, export with GLTFExporter | P0 |
| **Save/Open project** | Custom JSON format (.avox), including the full editing state | P0 |
| **Import GLTF**      | Load external models into the scene as reference    | P1       |
| **Import VOX**      | Compatible with the MagicaVoxel format (optional)   | P2       |

#### Phase 3 — Advanced Features

| Feature         | Description                                        | Priority |
| --------------- | -------------------------------------------------- | -------- |
| **Multi-view**  | Orthographic three-view (top/front/side) + perspective view | P1 |
| **Material system** | Basic PBR (roughness/metalness/normals)           | P2       |
| **Texture painting** | UV-unwrapped texture painting mode (Blockbench-like) | P2 |
| **Batch operations** | Copy/paste/array/mirror array                     | P2       |

### 3.5 UI Layout

```
┌──────────────────────────────────────────────────────────┐
│ Toolbar: [Select][Brush][Eraser][Move][Rotate][Scale] [Mirror] [Undo][Redo] │
├────────────┬─────────────────────────────┬───────────────┤
│ Layer Panel│      3D Viewport             │  Property Panel│
│ ▼ Root     │                             │               │
│  ├ Head    │     ┌────┐                  │  Position: x y z│
│  │  ■■■   │     │■■■│ ← Block model     │  Scale: x y z  │
│  │  ■■■   │     │■■■│                   │  Rotation: x y z│
│  └          │     └────┘                  │  Color: #ff0000 │
│  ├ Body    │                             │               │
│  └          │                             │  Group: Head   │
│             │                             │               │
├────────────┴─────────────────────────────┴───────────────┤
│ Palette: [#ff0000] [#00ff00] [#0000ff] [...] [+ Custom]  │
└──────────────────────────────────────────────────────────┘
```

### 3.6 Performance Safeguards

| Problem                             | Countermeasure                                                    |
| ----------------------------------- | ----------------------------------------------------------------- |
| Lag with large numbers of blocks    | InstancedMesh single draw call; Web Worker handles data computation |
| Undo/redo memory bloat              | Command Pattern + snapshot compression; limit history steps       |
| Long export time for large models   | Geometry merge + GLTF export executed in a Web Worker             |
| Picking latency                     | Spatial hashing speeds up raycasting; or GPU Picker approach      |
---

## 5.4 Module B: Animation Engine

### 4.1 Positioning

- **Built into the A3DE main editor**: not a standalone interface, but one of A3DE's feature panels
- **Complete animation pipeline**: from bone creation to keyframe editing to runtime playback
- **Blueprint reference**: the mature architecture of [Astral3D's animation system](../Astral3D/packages/sdk/lib/core/animation/)

### 4.2 Architecture Design (Improved Based on the Astral3D Blueprint)

```mermaid
graph TD
    subgraph A3DE["A3DE Editor"]
        HI["Hierarchy Panel"]
        INSP["Inspector Panel"]
        ASSET["Asset Panel"]
        ANIM["Animation Panel"]
        VIEW["3D Viewport (scene objects + real-time preview)"]
    end

    subgraph UI_Layer["Animation Engine: UI Layer (React)"]
        AP["AnimationPanel (main container)"]
        AT["AnimationToolbar (playback)"]
        TL["AnimationTimeline (editor)"]
        TT["TrackTree (bones / properties)"]
        AL["AnimationList (clip selector)"]
        SE["SkeletonEditor (bone hierarchy)"]
        KB["KeyframeButton (shortcut)"]
    end

    subgraph State_Layer["State Layer (Zustand / Context)"]
        ST["animationStore (list / current / trackTree)"]
        ST1["currentTime / duration / timeScale"]
        ST2["play() / pause() / stop() / addKeyframe()"]
        ST3["skeleton bones tree"]
    end

    subgraph Core_Layer["Core Layer"]
        AM1["AnimationManager"]
        AM2["KeyframeTrackFactory()"]
        TC["TimelineController (Canvas render, keyframe CRUD, drag &amp; snap, playhead sync)"]
        SM["SkeletonManager (CRUD, auto bones from Group, SkinnedMesh binding)"]
    end

    A3DE --> UI_Layer
    UI_Layer --> State_Layer
    State_Layer --> Core_Layer
```

### 4.3 Core Modules in Detail

#### 4.3.1 AnimationManager (Animation Mixer Management)

References Astral3D [`AnimationManager.ts`](../Astral3D/packages/sdk/lib/core/animation/AnimationManager.ts):

```typescript
class AnimationManager {
  // One Mixer per Object3D (indexed by UUID)
  private mixerMap: Map<string, THREE.AnimationMixer>;

  // Each AnimationClip.uuid → AnimationAction
  private actionMap: Map<string, THREE.AnimationAction>;

  /** Creates an empty animation clip for the given object */
  createEmptyAnimation(name: string, object: THREE.Object3D): AnimationAction;

  /** Rebuilds the Action after modifying keyframes (to keep data consistent) */
  reClipAction(action: AnimationAction, currentTime?: number): AnimationAction;

  /** Updates all active Mixers every frame */
  update(delta: number): boolean;

  /** Cleans up all animations for the given object */
  dispose(object: THREE.Object3D): void;
}
```

**Key design decisions (from Astral3D experience):**

- The dual-Map structure (`mixerMap` + `actionMap`) indexes by UUID, which is clear and efficient
- `reClipAction()` is **mandatory** after modifying keyframes; otherwise the AnimationMixer's internal cache will not be updated
- Each frame only updates the Mixers that have active Actions, avoiding unnecessary overhead

#### 4.3.2 KeyframeTrackFactory (Track-Type Factory)

References the function of the same name in Astral3D, which automatically infers the track type from the property name:

```typescript
function KeyframeTrackFactory(
  name: string,
  times: number[],
  values: number[],
  interpolation?: InterpolationModes
): KeyframeTrack {
  const attr = extractAttributeName(name);

  switch (attr) {
    case 'position':
      return new VectorKeyframeTrack(name, times, values);
    case 'rotation':
      return new VectorKeyframeTrack(name, times, values);
    case 'scale':
      return new VectorKeyframeTrack(name, times, values);
    case 'quaternion':
      return new QuaternionKeyframeTrack(name, times, values);
    case 'color':
    case 'emissive':
      return new ColorKeyframeTrack(name, times, values);
    case 'opacity':
    case 'intensity':
    case 'roughness':
    case 'metalness':
      return new NumberKeyframeTrack(name, times, values);
    case 'visible':
    case 'wireframe':
      return new BooleanKeyframeTrack(name, times, values);
    default:
      return new KeyframeTrack(name, times, values);
  }
}
```

#### 4.3.3 TimelineController (Timeline Controller)

References Astral3D [`TimelineTrack.ts`](../Astral3D/packages/sdk/lib/core/animation/TimelineTrack.ts):

```typescript
class TimelineController extends EventDispatcher {
  // Underlying timeline (Canvas rendered)
  private timeline: Timeline;

  // Currently bound animation Action
  bindAction: AnimationAction | null;

  // Data model
  model: ITimelineModel; // { rows: ITimelineRow[] }

  /** Sets the track rows (the only entry point for changes) */
  setRows(rows: ITimelineRow[]): void;

  /** Adds a keyframe at the current time */
  addKeyframe(attr: string): void;

  /** Deletes the selected keyframes */
  deleteSelectedKeyframes(): void;

  /** Callback when a keyframe is dragged (debounced by 100ms) */
  onKeyframeChanged(event): void;

  /** Playback controls */
  play(): void;
  pause(): void;
  stop(): void;
}
```

**Key mechanisms (from Astral3D experience):**

- **Two-way binding**: UI keyframes ↔ Three.js KeyframeTrack are synchronized in real time
- **Debounced updates**: when dragging keyframes, the Track is rebuilt 100ms after the debounce to avoid frequent rebuilds
- **Auto-following playhead**: when the Mixer updates, if the playhead moves out of the visible area it scrolls automatically
- **Canvas rendering**: the timeline is drawn with Canvas; DOM-based approaches are underperforming with large numbers of keyframes

#### 4.3.4 SkeletonManager (Bone Manager — New in A3DE)

This is a part that Astral3D does not cover; A3DE must add it:

```typescript
interface BoneData {
  id: string;
  name: string;
  parentId: string | null;
  position: [number, number, number];
  rotation: [number, number, number]; // Euler angles (degrees)
  length: number; // Display length
}

class SkeletonManager {
  /** Creates a bone */
  createBone(data: BoneData): THREE.Bone;

  /** Deletes a bone and its child bones */
  removeBone(boneId: string): void;

  /** Sets the parent-child relationship of a bone */
  setParent(boneId: string, parentId: string | null): void;

  /** Auto-generates bones from the Group structure of a voxel model */
  generateFromGroups(groups: VoxelGroup[]): THREE.Skeleton;

  /** Creates a SkinnedMesh and binds it to the skeleton */
  createSkinnedMesh(geometry, material, skeleton): THREE.SkinnedMesh;

  /** Automatically computes skin weights (distance decay) */
  autoSkin(skinnedMesh: THREE.SkinnedMesh, skeleton: THREE.Skeleton): void;

  /** Visualizes the skeleton */
  createSkeletonHelper(skeleton: THREE.Skeleton): THREE.SkeletonHelper;
}
```

### 4.4 Timeline UI Design

```
┌─────────────────────────────────────────────────────────┐
│ Animation Editor                                         │
│                                                         │
│ [▼ idle_run ▾] [+] [🔓]                                  │ ← Animation selector + New + Lock
│                                                         │
│ ┌──────────────┬─────────────────────────────────────┐  │
│ │ Bone/Prop Tree│  Timeline (Canvas)                  │  │
│ │              │                                      │  │
│ │ ▼ Character  │  0    5    10   15   20   25   30 frames│  │
│ │  ├ Spine     │  │━━━━━●━━━━━━━━━━━━━●━━━━━━━━━━━━│  │
│ │  ├ Head      │  │   ●──────────────────●          │  │
│ │  ├ L_Arm     │  │   ●────●                          │  │
│ │  ├ R_Arm     │  │   ●────●                          │  │
│ │  ├ L_Leg     │  │ ●────●       ●                    │  │
│ │  └ R_Leg     │  │ ●────●       ●                    │  │
│ │              │                                      │  │
│ │  ├ material  │  │                                    │  │
│ │   └ opacity  │  │ ●──────────────────●              │  │
│ │              │                                      │  │
│ │              │  ━━━━━━━━━▶ Playhead                   │  │
│ └──────────────┴─────────────────────────────────────┘  │
│                                                         │
│ [⏮] [▶ Play] [⏸ Pause] [⏹ Stop] [⏭]  00:05 / 00:30   │
│ Speed: [1.0x    ]  Loop: [✓]                            │
└─────────────────────────────────────────────────────────┘
```

**Interaction capabilities:**

| Operation                | Description                                      |
| ------------------------ | ------------------------------------------------ |
| Click an empty area      | Move the playhead                                |
| Drag the playhead        | Jump to a time; the viewport previews that frame's pose in real time |
| Drag a keyframe          | Move the keyframe's time position (debounced update) |
| Right-click a keyframe   | Delete the keyframe                              |
| Click the ◆ button next to a property row | Add a keyframe for that property at the current time |
| Mouse wheel              | Zoom the timeline                                |
| Drag the timeline background | Pan the timeline                              |
| Expand/collapse tree nodes | Show/hide the corresponding track rows         |

### 4.5 Animation Runtime API

```typescript
class AnimationRuntime {
  private manager: AnimationManager;

  /** Loads an animation clip */
  loadClip(object: THREE.Object3D, clip: AnimationClip): AnimationAction;

  /** Plays (supports crossfade transitions) */
  play(action: AnimationAction, fadeDuration?: number): void;

  /** Pause/resume */
  pause(action: AnimationAction): void;

  /** Stops */
  stop(action: AnimationAction): void;

  /** Sets the playback speed */
  setTimeScale(scale: number): void;

  /** Multi-layer animation blending */
  blend(layers: Array<{ action: AnimationAction; weight: number }>): void;

  /** Called every frame */
  update(delta: number): void;
}
```

### 4.6 Workflow from a Voxel Model to Animation

```
Step 1: Build the model in the Voxel Editor
         Define Group groups (Head, Body, Arms, Legs...)
        ↓
Step 2: Export as GLB → store into the global asset library
        ↓
Step 3: In A3DE, drag the model from the asset library into the scene
        ↓
Step 4: Select the model → open the animation panel
        ↓
Step 5a: If the model already has skeletal animation (imported externally)
        → directly show the animation list and tracks; can edit/play

Step 5b: If it is a static model produced by the Voxel Editor
        → use SkeletonManager to auto-generate bones from the Groups
        → auto-bind the SkinnedMesh + compute skin weights
        ↓
Step 6: In the timeline, select a bone property → move/rotate the bone → add keyframes
        ↓
Step 7: Play preview → fine-tune → save
        The animation can be saved with the project, or exported separately to the asset library
```

### 4.7 Feature Planning

#### Phase 1 — Animation Playback and Basic Editing

| Feature                  | Description                                      | Priority |
| ------------------------ | ------------------------------------------------ | -------- |
| **Animation list display** | Show the AnimationClip list of the selected animated object | P0 |
| **Playback controls**    | Play/pause/stop/jump to start and end             | P0       |
| **Timeline Dope Sheet**  | Canvas-rendered timeline showing keyframes        | P0       |
| **Track tree**           | Parse Clip.tracks into a tree structure           | P0       |
| **Add keyframe**         | Insert a keyframe at the current time for the selected property | P0 |
| **Delete keyframe**      | Delete after selecting keyframes                  | P0       |
| **Drag keyframe**        | Move the keyframe's time position                 | P0       |
| **Playback speed adjustment** | Controlled by timeScale                         | P0       |
| **Time formatting**      | Displayed in 00:00:00 format                      | P0       |

#### Phase 2 — Skeleton System

| Feature                  | Description                          | Priority |
| ------------------------ | ------------------------------------ | -------- |
| **Bone creation panel**  | Create/edit bone hierarchies in the UI | P0       |
| **Bone visualization**   | Use SkeletonHelper to show bone wireframes | P0 |
| **Generate bones from Groups** | Map voxel model Groups to bones automatically | P0 |
| **SkinnedMesh binding**  | Bind geometry to the skeleton         | P0       |
| **Automatic skin weights** | Automatic weight assignment based on distance decay | P1 |
| **Bone transform Gizmo** | Use a Gizmo to adjust poses after selecting a bone | P1 |

#### Phase 3 — Advanced Animation Features

| Feature                   | Description                                 | Priority |
| ------------------------- | ------------------------------------------- | -------- |
| **Curve editor**          | Bezier interpolation curve view (expandable) | P1       |
| **Animation transitions/crossfade** | Smooth transitions between two animations | P1 |
| **Animation blending**    | Play multiple animation layers simultaneously (e.g., idle + wave) | P1 |
| **Loop modes**            | Once/Loop/PingPong/Clamp                     | P1       |
| **Animation event frames** | Trigger callbacks/scripts at specific times  | P2       |
| **IK/FK switching**       | Forward/inverse kinematics (optional)         | P2       |
| **Export animation**      | Export an AnimationClip separately as a .anim file | P2 |
---

## 5.5 HOME Workbench

### 5.1 Page Structure

```
HOME (route: / )
│
├── /editor          → A3DE Editor (current main interface)
│
├── /voxel-editor   → Voxel Editor (new standalone interface)
│
├── /settings        → Settings Center
│
└── /resources       → Asset Library Manager (optional standalone page)
```

### 5.2 Technical Implementation

Two optional approaches:

| Approach                         | Implementation                                                | Pros and cons                                                       |
| -------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------- |
| **A: React Router multi-page**   | Use react-router-dom; HOME acts as the layout, sub-routes switch between different interfaces | Cleaner, standard SPA approach; but must handle the mount/unmount lifecycle of the Three.js Scene |
| **B: Tab switching**             | HOME has a top Tab bar; switching shows/hides different components | All interfaces stay in memory, no rebuild cost when switching; but memory usage is higher |

**Recommended approach A (Router)**:

- Better independence between interfaces, avoids global state pollution
- The state of inactive interfaces can be preserved via `keepalive` or state hoisting
- Consistent with the VS Code / Unity Hub user experience

### 5.3 Global Asset Library

#### Storage Path

```
~/Documents/Astra3DEngine/Resources/
├── models/
│   ├── character.glb
│   ├── tree.avox
│   └── ...
├── materials/
├── textures/
├── animations/
│   └── walk.anim
└── index.json           // Asset index (name/type/tags/thumbnail)
```

#### Asset Index Format

```typescript
interface ResourceIndex {
  version: string;
  resources: ResourceEntry[];
}

interface ResourceEntry {
  id: string; // UUID
  name: string;
  type: 'model' | 'material' | 'texture' | 'animation';
  format: string; // 'glb' | 'avox' | 'png' | 'anim'
  filePath: string; // Relative path
  thumbnail?: string; // Thumbnail path
  tags: string[];
  createdAt: string;
  updatedAt: string;
  meta: Record<string, any>; // Extended metadata
}
```

---

## 5.6 Technology Selection Summary Table

| Technology           | Selection                             | Purpose                | Source/Rationale                |
| -------------------- | ------------------------------------- | ---------------------- | ------------------------------- |
| **3D rendering**     | Three.js                              | Rendering all 3D content | Existing dependency             |
| **Voxel rendering**  | `InstancedMesh`                       | High-performance rendering of tens of thousands of blocks | Built into Three.js |
| **Timeline rendering** | Canvas 2D (custom or `astral-timeline`) | Timeline/Dope Sheet    | Verified by Astral3D; higher performance than DOM |
| **Transform controls** | `TransformControls`                  | Move/rotate/scale Gizmo | Built into Three.js (examples/jsm/) |
| **Bone visualization** | `SkeletonHelper`                     | Bone wireframe display | Built into Three.js             |
| **GLTF export**      | `GLTFExporter`                        | Model export           | Built into Three.js             |
| **GLTF import**      | `GLTFLoader`                          | Model loading          | Built into Three.js             |
| **Animation mixer**  | `AnimationMixer`                      | Runtime animation playback | Built into Three.js             |
| **State management** | Zustand / React Context               | Animation state management | Consistent with the existing architecture |
| **Undo/redo**        | Command Pattern + Immer               | Operation history      | Lightweight immutable approach  |
| **Routing**          | react-router-dom v6                   | HOME multi-page switching | Standard SPA approach           |
| **UI components**    | Existing component system             | Panels/buttons/Modal, etc. | Reuse existing                  |

---

## 5.7 Development Phase Planning

### Phase 1: Foundation Architecture

| Task                 | Description                        | Dependency       |
| -------------------- | ---------------------------------- | ---------------- |
| HOME Workbench framework | Router layout + page switching + project entry | None             |
| Global asset library skeleton | Storage directory + index file + basic CRUD API | HOME framework   |
| A3DE route migration | Embed the current A3DE main interface under the /editor route | HOME framework   |

### Phase 2: Voxel Editor MVP

| Task                 | Description                        | Dependency       |
| -------------------- | ---------------------------------- | ---------------- |
| Editor page framework | Standalone Three.js Scene + basic layout | HOME framework   |
| InstancedMesh renderer | Block rendering + picking          | None             |
| Brush/eraser tools   | Basic drawing interaction          | Renderer         |
| Select + transform tools | Select + TransformControls       | Renderer         |
| Palette              | Color picker UI                    | None             |
| Undo/redo            | History stack                      | Data layer       |
| Layers/groups        | Tree panel + Group management      | Data layer       |
| GLTF export          | Merge geometry + export            | Renderer         |
| Project save/open    | .avox format read/write            | Data layer       |

### Phase 3: Skeletal Animation Engine — Playback and Editing

| Task                  | Description                        | Dependency        |
| --------------------- | ---------------------------------- | ----------------- |
| AnimationManager core | mixerMap/actionMap + factory methods | None              |
| Animation panel UI    | Playback control bar + animation list | Manager core     |
| Timeline Canvas       | Dope Sheet rendering + interaction | None              |
| Track tree parsing    | Clip.tracks → tree structure       | Manager core      |
| Keyframe CRUD         | Add/delete/drag + two-way binding  | Timeline + Manager |
| Playhead sync         | Mixer update → playhead scroll     | All of the above  |

### Phase 4: Skeleton System

| Task              | Description                      | Dependency        |
| ----------------- | -------------------------------- | ----------------- |
| SkeletonManager   | Bone CRUD + hierarchy management | None              |
| Bone visualization | SkeletonHelper + editing panel   | SkeletonManager   |
| Generate bones from Groups | Editor Groups → Bone hierarchy | SkeletonManager   |
| SkinnedMesh binding | Geometry + bones + weights      | SkeletonManager   |
| Automatic skin weights | Distance decay algorithm       | SkinnedMesh binding |
| Bone transform Gizmo | Pose adjustment for selected bones | Bone visualization |

### Phase 5: Polish and Advanced Features

| Task          | Description                    | Dependency      |
| ------------- | ------------------------------ | --------------- |
| Curve editor  | Bezier interpolation visualization | Timeline     |
| Animation blending/transitions | crossfade + layer blend | Runtime         |
| Editor multi-view | Orthographic three-view        | Voxel Editor MVP |
| Performance optimization | Web Worker + GPU Picker       | Global          |
| Asset library improvements | Thumbnails/tags/search       | Asset library skeleton |
---

## 5.8 Risks and Mitigations

| Risk                               | Impact          | Mitigation Strategy                         |
| ---------------------------------- | --------------- | ------------------------------------------ |
| InstancedMesh per-instance picking is complex | Affects the editing experience | Spatial hashing to accelerate + GPU Picker as a backup |
| Editing operations lag with tens of thousands of blocks | Affects responsiveness | Web Worker offloads computation + incremental updates |
| Large development effort for the timeline Canvas | Extends the development cycle | Prioritize implementing a simplified version (linear interpolation), iterate later |
| Bone skin weights look unnatural   | Poor animation quality | Auto-binding initially + manual weight painting later |
| Three.js Context conflicts between multiple pages | Rendering errors | Each page uses an independent Scene/Renderer/Camera |
| Concurrent write conflicts in the asset library files | Data corruption | Write locks + queued writes |
| High memory usage (multiple resident interfaces) | Lag                   | Router approach mounts/unmounts on demand; lazy-load large models |

---

## 5.9 Appendix: Astral3D Blueprint Reference Files

| File             | Path                                                                                         | Content                                  |
| ---------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------- |
| AnimationManager | `Astral3D/packages/sdk/lib/core/animation/AnimationManager.ts`                               | Animation mixer management + track factory |
| TimelineTrack    | `Astral3D/packages/sdk/lib/core/animation/TimelineTrack.ts`                                  | Timeline core logic                      |
| Animation Store  | `Astral3D/packages/editor/src/store/modules/animation.ts`                                    | Pinia state management                   |
| Animation panel container | `Astral3D/packages/editor/src/views/editor/components/extraPane/animation/index.vue`         | Playback control bar                     |
| Timeline main body | `Astral3D/packages/editor/src/views/editor/components/extraPane/animation/Animation.vue`     | Track tree + Canvas timeline             |
| Animation list   | `Astral3D/packages/editor/src/views/editor/components/extraPane/animation/AnimationList.vue` | Clip selection dropdown                  |
| Sidebar animation panel | `Astral3D/packages/editor/src/views/editor/layouts/sidebar/SidebarAnimations.vue`            | Animation list + time scaling            |
| Keyframe button  | `Astral3D/packages/editor/src/components/es/EsKeyFrame.vue`                                  | Keyframe-add button next to properties   |
