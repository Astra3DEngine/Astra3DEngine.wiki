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

```text
┌────────────────────────────────────────────────────────────────────────┐
│Toolbar: [Select] [Brush] [Eraser] [Move] [Rotate] [Scale] [Undo] [Redo]│
├──────────────┬──────────────────────────────────────┬──────────────────┤
│Layers        │3D Viewport                           │Properties        │
│[*] Root      │     ┌────┐                           │Position:         │
│  |-- Head    │     │ ## │   <- block model          │  X / Y / Z       │
│  |   ###     │     │ ## │                           │Scale:            │
│  `-- Body    │     └────┘                           │  X / Y / Z       │
│              │                                      │                  │
│              │                                      │Color: #ff0000    │
│              │                                      │Group: Head       │
├──────────────┬──────────────────────────────────────┬──────────────────┤
│Palette: [#ff0000] [#00ff00] [#0000ff] ... [+ Custom]                   │
└────────────────────────────────────────────────────────────────────────┘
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

```text
┌───────────────────────────────────────────────────────┐
│[|<] [> Play] [|| Pause] [X Stop] [>|] 00:05 / 00:30   │
│[v] idle_run  [+]  [Lock]                              │   <- selector + New + Lock
│                                                       │
├──────────────────┬────────────────────────────────────┤
│                  │Track        0 5 10 15 20 25 30     │
│v Character       │                                    │
│  |-- Spine       │====o........o..........o.....      │
│  |-- Head        │    o--------------------o          │
│  |-- L_Arm       │    o----o                          │
│  |-- R_Arm       │    o----o                          │
│  |-- L_Leg       │  o----o       o                    │
│  `-- R_Leg       │  o----o       o                    │
│  |-- material    │     o--------------------------o   │
│    `-- opacity   │                                    │
│                  │<<<<<<<<<<< Playhead                │
├──────────────────┴────────────────────────────────────┤
│[v] loop   Speed: [1.0x]                               │
└───────────────────────────────────────────────────────┘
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
├── /editor          -> A3DE Editor (current main interface)
├── /voxel-editor    -> Voxel Editor (new standalone interface)
├── /settings        -> Settings Center
└── /resources       -> Asset Library Manager (optional standalone page)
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
