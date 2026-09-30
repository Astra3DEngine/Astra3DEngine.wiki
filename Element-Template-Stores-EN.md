# Component Template - State Management

## 3. State Management (zustand store)

### 3.1 Store Conventions

- All stores use `create((set, get) => ...)`.
- Components **must subscribe with a selector**: `useXStore((s) => s.field)`. Subscribing to the whole store (`const store = useXStore()`) is forbidden.
- Actions call each other internally using the local `get()`; cross-store coordination uses `useXStore.getState()`. `getState()` is only for cross-store coordination or event callbacks.

```js
import { create } from 'zustand';

export const useExampleStore = create((set, get) => ({
  data: [],
  addItem: (item) => set((s) => ({ data: [...s.data, item] })),
}));
```

On the component side:

```jsx
const data = useExampleStore((s) => s.data); // ✅ selector
const addItem = useExampleStore((s) => s.addItem);
```

### 3.2 Persistence Conventions

UI state (sidebar, tabs, dock, bottom panel, etc.) always goes through `utils/localstorage.js`:

```js
import {
  readRawLocalStorage,
  writeRawLocalStorage,
  readLocalStorage,
  setItemToLocalStorage,
} from '../utils/localstorage.js';

// Raw string (UI toggles/values)
const v = readRawLocalStorage('astra-active-tab', 'preview');
writeRawLocalStorage('astra-active-tab', 'code');

// JSON object
const obj = readLocalStorage('my-key'); // Returns null on parse failure
setItemToLocalStorage('my-key', { a: 1 });
```

Bare `localStorage.getItem/setItem` calls are forbidden (except for business data; see the table in 3.4).

### 3.3 Undo/Redo (createHistorySlice)

`src/stores/history.js` provides a history slice that can be wired into any zustand store:

```js
import { createHistorySlice } from './history.js';

export const useXStore = create((set, get) => {
  const history = createHistorySlice(set, get, [], 'scenes', ['currentSceneId']);
  return {
    scenes: [],
    currentSceneId: null,
    ...history,
    setState: (next, record = true) => history.setState(next, record), // Overrides the default
    undo: () => {
      history.undo(); /* Clean up downstream state */
    },
    redo: () => {
      history.redo();
    },
  };
});
```

Key points:

- `field`: the primary field the history operates on (e.g. `scenes`).
- `snapshotFields`: additional fields to be snapshotted/restored together with the history (e.g. `currentSceneId`).
- `setState` records history by default; for high-frequency scenarios like dragging, call `recordCurrentState()` once when finished.
- After `undo/redo`, other stores that depend on this state should be cleaned up (typically `useSelectionStore.clearSelection()`) to prevent dangling references.

### 3.4 Store Overview

| store                   | Responsibility                                                            | Persistence key           | History                  |
| ----------------------- | ------------------------------------------------------------------------- | ------------------------- | ------------------------ |
| `useScenesStore`        | Scene array / current scene / object CRUD / clipboard                     | None (handled by the file service) | ✅ createHistorySlice    |
| `useSelectionStore`     | Single-selection `selectedObject` + multi-selection `selectedObjects` (same source) | None                      | —                        |
| `useAssetsStore`        | Asset library + import (incl. GLTF parsing)                               | None                      | —                        |
| `usePrefabsStore`       | Prefab library                                                            | None                      | —                        |
| `useProjectStore`       | Project filename / unsaved flag                                           | None                      | —                        |
| `useEditorStore`        | Editor state: tool / play / light rendering, etc.                         | None                      | —                        |
| `useUIStore`            | Sidebar active view / collapse                                            | `astra-sidebar-*`         | —                        |
| `useWorkspaceTabsStore` | Top tabs (preview/code)                                                   | `astra-active-tab`        | —                        |
| `useDockStore`          | Panel docking zones (left/bottom)                                         | `astra-dock-*`            | —                        |
| `useBottomPanelStore`   | Bottom panel height / collapse                                            | `astra-bottom-panel-*`    | —                        |

Cross-scene/object operations link to `useSelectionStore` (clearing/syncing selections); just coordinate directly with `getState()` inside stores — no need for a separate coordinator.
