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

```text
┌────────────────────────────────────┐
│  ┌──────────────────────┐  ┌────┐  │   <- Scene dropdown + New button
│  │ Main Scene     v     │  │New │  │
│  └──────────────────────┘  └────┘  │
│                                    │
│ [*] Main Scene                     │
│    |-- Player                      │
│    |-- Enemies                     │
│    `-- Directional Light           │
│                                    │
│ [+] Add Object                     │
└────────────────────────────────────┘
```


### 3.2 Scene Dropdown Menu Contents

Clicking the scene dropdown shows:

```text
┌──────────────────────────┐
│[*] Main Scene            │   <- Main scene (star)
│   Level 1                │
│   Level 2                │
│   UI Scene               │
│  ──────────────────      │   <- Separator
│+ New Scene               │   <- Create new scene
└──────────────────────────┘
```


### 3.3 Scene Right-Click Menu

Right-clicking a scene item shows:

```text
┌──────────────────────────┐
│Rename                    │
│Duplicate                 │
│Set as Main Scene         │   <- non-main scenes
│  ──────────────────      │   <- Separator
│Delete                    │   <- main cannot be deleted
└──────────────────────────┘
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
