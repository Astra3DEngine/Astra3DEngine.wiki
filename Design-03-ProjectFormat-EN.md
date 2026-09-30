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
