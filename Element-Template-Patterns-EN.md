# Component Template - Decomposition & Rules

## 7. Large Component Decomposition Patterns

### 7.1 Subdirectory Splitting

Large components are split into **subdirectories**: the main file composes subcomponents and holds state and callbacks; subcomponents receive data and callbacks via **explicit prop injection** rather than closure capture, making them easier to reuse and test.

```
src/components/InspectorPanel.jsx      # Main file
src/components/inspector/
  ├── ObjectSection.jsx                # Basic properties (prefab/name/type/parent/color)
  ├── LightSection.jsx                 # Light properties
  ├── TextureSection.jsx               # Texture/UV
  ├── TransformSection.jsx             # Transform + relative transform
  └── Vector2Field.jsx                 # UV two-axis input
```

Existing splits:

| Component           | Subdirectory              | Description                                    |
| ------------------- | ------------------------- | --------------------------------------------- |
| `InspectorPanel`    | `components/inspector/`   | Property sections extracted as components     |
| `FileBrowserDialog` | `components/fileBrowser/` | Toolbar/Sidebar/List/Footer/FileIcons         |
| `HierarchyPanel`    | `components/hierarchy/`   | `HierarchyItem.jsx` recursive tree nodes      |
| `AssetsPanel`       | `components/assets/`      | `AssetItem.jsx` grid items                    |
| `Toolbar`           | `components/toolbar/`     | `WindowControls.jsx` + `menuItems.jsx` (builder) |

### 7.2 Viewport Hook Splitting (Engine Layer Isolation)

Viewport-specific logic lives in `src/hooks/`, receiving refs + props through **explicit parameter injection**:

```js
// src/hooks/useXxx.js
import { useEffect } from 'react';

export function useXxx(
  { containerRef, rendererRef /* refs */ },
  { objects, currentTool /* data & callbacks */ }
) {
  useEffect(
    () => {
      /* logic */
    },
    [/* deps */]
  );
}
```

Existing hooks:

| Hook                  | Responsibility                                                                     |
| --------------------- | ---------------------------------------------------------------------------------- |
| `useViewportPick`     | Ray-picking selection + play rotation animation                                    |
| `useSelectionOutline` | Selection highlight + pivot snapping                                               |
| `useViewCubeMount`    | ViewCube mounting                                                                  |
| `useSceneObjectSync`  | Object array ↔ three mesh diff (exports `CUBE_FACE_NAMES`/`FALLBACK_FACE_TEXTURES`) |
| `usePanelSearch`      | Panel search (ref/text/visibility)                                                 |
| `useRecentProjects`   | Recent projects (IndexedDB)                                                        |
| `useAutoSave`         | Auto-save timer                                                                    |
| `useDialog`           | alert/confirm/prompt Provider + Hook                                               |
| `useDropdownMenu`     | Menu state Hook                                                                    |

---

## 8. Engine Layer (src/engine)

A pure three.js logic layer; **React is forbidden here**. Relative transforms, materials, lights, and model construction all belong here and must not be written into components.

| Module              | Exports                                                                                                                                                                                                                                                                                                                  | Purpose                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------- |
| `TreeMath.js`       | `getAllDescendants` / `getAllDescendantIds` / `computeRelativeTransform` / `computeWorldTransformFromRelative` / `computeRelativeTransformData` / `computeWorldTransformFromRelativeData` / `collectDescendantRelativeTransforms` / `applyTransformToDescendants` / `applyTransformToObject3D` / `extractTransformFromObject3D` | Hierarchy tree relative transforms/descendant propagation (incl. data-version array coordinates) |
| `ObjectFactory.js`  | `createObject` / `createXxxObject` / `createObjectDefaults` / `createDefaultScene`                                                                                                                                                                                                                                        | Object/scene templates                          |
| `materials.js`      | `createPrimitiveMaterial` / `cloneTexture` / `ensureStandardMaterial` etc.                                                                                                                                                                                                                                                 | Materials                                       |
| `lights.js`         | `createLightFromObject` / `createDefaultDirectionalLight` / `updateLightTargetFromObject`                                                                                                                                                                                                                                | Lights                                          |
| `ModelLoader.js`    | `buildModelGroup` / `buildMeshPart` / `findMeshByPath`                                                                                                                                                                                                                                                                    | Model construction                              |
| `ViewCube.js`       | `ViewCube` / `animateCameraToDirection`                                                                                                                                                                                                                                                                                   | View cube                                       |

---

## 9. General Rules Checklist

1. **Zero hand-rolling**: any new menu uses `useDropdownMenu` + `DropdownMenu`; new modals use `modal.open()` + `Modal`; new notifications use `Toast`; new confirmations/inputs use `useDialog`. Don't re-implement with `useState` + `useRef` + `useEffect`.
2. **store selector**: components subscribe with `useXStore((s) => s.field)`; subscribing to the whole store is forbidden.
3. **localStorage**: always go through `utils/localstorage.js`; bare `getItem/setItem` reads are forbidden.
4. **i18n**: all UI text goes through `msg()`; sync new keys across the 5 languages.
5. **Styles**: colors use only the CSS variables in `variables.css`; buttons use `buttons.css` (`.btn`/`.btn-primary`, etc.); menu styles live in `dropdown.css`; icons uniformly use `className="dropdown-icon"` — hardcoded color values/legacy class names are forbidden.
6. **Engine logic**: pure three logic goes in `src/engine/`; Viewport logic is split into `src/hooks/`.
7. **Utility consolidation**: ID/path/import logic is consolidated into `utils/`; no copy-pasting.
8. **Large components**: components over 400 lines are split by subdirectory per 7.1, with subcomponent props explicitly injected.
9. **Code hygiene**: zero ESLint warnings (`--max-warnings=0`), no `console.log`; no unnecessary comments (preserve the existing "meow"-style comments).
10. **Testing**: engine pure logic, stores, and utils must have tests; Viewport hooks have tests (real three math + mocks).
