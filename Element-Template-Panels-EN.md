# Component Template - Panels & i18n

## 5. Panel / Layout System

### 5.1 Panel Registry (panelMeta)

`src/components/panels/panelMeta.js` — merges the sidebar views and dock panels metadata (icon/title/component), shared by ActivityBar / Sidebar / Dock.

```js
import { PANEL_META } from './components/panels/panelMeta.js';
// PANEL_META = { ...SIDEBAR_VIEWS, ...DOCK_PANELS }
```

### 5.2 ActivityBar / Sidebar / sidebarViews

`src/components/sidebar/sidebarViews.js` — VSCode activity-bar model registry; **components are injected during App assembly** (to avoid circular dependencies):

```js
// sidebarViews.js
export const SIDEBAR_VIEWS = {
  hierarchy: { id: 'hierarchy', icon: IconList, titleKey: 'hierarchy.title', Component: null },
  scene: { id: 'scene', icon: IconScene, titleKey: 'scene.panelTitle', Component: null },
  prefabs: { id: 'prefabs', icon: IconPrefab, titleKey: 'prefabs.title', Component: null },
};
export function registerSidebarViews(views) {
  for (const [id, def] of Object.entries(views)) {
    if (SIDEBAR_VIEWS[id]) SIDEBAR_VIEWS[id].Component = def;
  }
}
```

App.jsx assembly:

```js
registerSidebarViews({
  hierarchy: HierarchyPanel,
  scene: ScenePanel,
  prefabs: PrefabsPanel,
});
```

### 5.3 Dock / dockPanels / BottomPanel

`src/components/dock/dockPanels.js` — dockable panel registry (shared by bottom/sidebar); components are likewise injected by App:

```js
export const DOCK_PANELS = {
  assets: { id: 'assets', icon: IconImage, titleKey: 'assets.title', Component: null },
  terminal: { id: 'terminal', icon: IconCode, titleKey: 'dock.terminal', Component: null },
};
export function registerDockPanels(views) {
  /* ... */
}
```

- `Dock.jsx`: horizontal bottom tab bar + the current panel; tabs can be dragged to the ActivityBar (drag out), and sidebar titles can be dragged back (drag in).
- `BottomPanel.jsx`: VSCode-style bottom panel; state consolidated in `useBottomPanelStore` (collapsed/height). Drag all the way down to collapse; after being hidden, expand again from the status-bar handle.
- `TerminalPlaceholder.jsx`: terminal placeholder.

### 5.4 EditorTabBar / workspaceTabs

`src/components/tabs/EditorTabBar.jsx` — top editor tabs (preview/code switching); data lives in `useWorkspaceTabsStore` (`WORKSPACE_TABS` + `activeTab`).---

## 6. Internationalization / Utilities / Constants

### 6.1 i18n (msg / setLocale)

`src/i18n/index.js` — all user-visible text must go through `msg('key')`; hardcoding Chinese or English is forbidden.

```js
import { msg, getLocale, setLocale, toggleLocale, languages } from '../i18n/index.js';

msg('inspector.name'); // Get the text
msg('status.objects', { count: 5 }); // Interpolation {count} (placeholder substitution)
setLocale('en'); // zh/en/ja/ru/la
```

- Interpolation format: `msg(key, { param })` replaces `{param}` in the text.
- Tooltips use `tip(msg('key'))`; Toasts/dialogs use `msg('key', { param })`.
- New keys must be synced across all 5 language files (zh/en/ja/ru/la, strictly aligned keys); run `pnpm test` (i18n tests) after changes.
- i18n is the single source of truth for language (don't read `language` from Settings; that key has been removed).

### 6.2 Utility Functions

| Module                      | Exports                                                                                                          | Purpose                                 |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| `utils/id.js`               | `generateGUID()` / `generateId()` / `generatePrefixedId(prefix)` / `getBasename(path)`                           | Unified ID generation and path basenames |
| `utils/localstorage.js`     | `readRawLocalStorage(key, fb)` / `writeRawLocalStorage(key, v)` / `readLocalStorage` / `setItemToLocalStorage`   | Safe localStorage read/write (try/catch) |
| `utils/names.js`            | `generateUniqueName(base, objects, excludeId?)`                                                                  | Unique naming within a scene             |
| `utils/pathUtils.js`        | `normalizePath` / `formatSize` / `formatDate` / `splitPathParts`                                                 | Path normalization and formatting       |
| `utils/fileImport.js`       | `getMimeType` / `collectDirectoryInto` / `importFileCollection`                                                   | Asset import logic (GLTF resource packaging) |
| `utils/projectSchema.js`    | `editorObjectToEngineObject` / `engineObjectToEditorObject`                                                      | Editor ↔ engine object conversion       |
| `utils/projectExporter.js`  | `exportProjectAsAstra` / `importProjectFromAstra`                                                                | .astra import/export (ZIP)              |
| `utils/themeManager.js`     | `applyTheme(theme)`                                                                                              | Theme application                        |
| `utils/recentProjectsDB.js` | —                                                                                                                | Recent projects (IndexedDB)              |

> When a duplicate implementation is found, consolidate it into `utils/` instead of copy-pasting (historical lesson: ID/path/import logic was once scattered).

### 6.3 meta.js Single Source of Truth

`src/meta.js` — version numbers use `package.json` as the single source of truth:

```js
import { ENGINE_VERSION, PROJECT_FORMAT_VERSION, ENGINE_META } from './meta.js';
```
