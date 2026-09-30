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
