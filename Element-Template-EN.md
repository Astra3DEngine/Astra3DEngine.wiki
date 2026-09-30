# Component Template Usage Guide

**Language:** [中文](../wiki/Element-Template) | [English](../wiki/Element-Template-EN)

> Quick reference for the Astra 3D Engine's reusable elements and code patterns. Before writing a new component, consult this document first: whenever a global host / service / component / Hook can be reused, don't hand-roll `useState` + `useRef` + `useEffect`.

## Table of Contents

- [1. Global Hosts (Mounted Once in App.jsx)](#1-global-hosts-mounted-once-in-appjsx)
  - [1.1 ModalHost (Modal Host)](#11-modalhost-modal-host)
  - [1.2 ToastHost (Notification Host)](#12-toasthost-notification-host)
  - [1.3 TooltipHost (Tooltip Host)](#13-tooltiphost-tooltip-host)
  - [1.4 DialogProvider (Confirm/Input Dialogs)](#14-dialogprovider-confirminput-dialogs)
- [2. Services / Singletons](#2-services--singletons)
  - [2.1 ModalManager (Modal Dispatch)](#21-modalmanager-modal-dispatch)
  - [2.2 ToastManager (Notification List)](#22-toastmanager-notification-list)
  - [2.3 ShortcutManager (Keyboard Shortcuts)](#23-shortcutmanager-keyboard-shortcuts)
  - [2.4 tooltip.tip() (Tooltip Declaration)](#24-tooltiptip-tooltip-declaration)
  - [2.5 SettingsRegistry (Settings)](#25-settingsregistry-settings)
- [3. State Management (zustand store)](#3-state-management-zustand-store)
  - [3.1 Store Conventions](#31-store-conventions)
  - [3.2 Persistence Conventions](#32-persistence-conventions)
  - [3.3 Undo/Redo (createHistorySlice)](#33-undoredo-createhistoryslice)
  - [3.4 Store Overview](#34-store-overview)
- [4. Common Components](#4-common-components)
  - [4.1 Modal (Modal Shell / react-rnd)](#41-modal-modal-shell--react-rnd)
  - [4.2 DropdownMenu (Dropdown / Context Menu)](#42-dropdownmenu-dropdown--context-menu)
  - [4.3 useDropdownMenu (Menu State Hook)](#43-usedropdownmenu-menu-state-hook)
  - [4.4 Dialog Component (Alert/Confirm/Prompt)](#44-dialog-component-alertconfirmprompt)
  - [4.5 ColorPicker](#45-colorpicker)
  - [4.6 RenameInput (Inline Rename)](#46-renameinput-inline-rename)
  - [4.7 Toast (Notification Item)](#47-toast-notification-item)
  - [4.8 ResizablePanel (Resizable Panel)](#48-resizablepanel-resizable-panel)
- [5. Panel / Layout System](#5-panel--layout-system)
  - [5.1 Panel Registry (panelMeta)](#51-panel-registry-panelmeta)
  - [5.2 ActivityBar / Sidebar / sidebarViews](#52-activitybar--sidebar--sidebarviews)
  - [5.3 Dock / dockPanels / BottomPanel](#53-dock--dockpanels--bottompanel)
  - [5.4 EditorTabBar / workspaceTabs](#54-editortabbar--workspacetabs)
- [6. Internationalization / Utilities / Constants](#6-internationalization--utilities--constants)
  - [6.1 i18n (msg / setLocale)](#61-i18nmsg--setlocale)
  - [6.2 Utility Functions](#62-utility-functions)
  - [6.3 meta.js Single Source of Truth](#63-metajs-single-source-of-truth)
- [7. Large Component Decomposition Patterns](#7-large-component-decomposition-patterns)
  - [7.1 Subdirectory Splitting](#71-subdirectory-splitting)
  - [7.2 Viewport Hook Splitting (Engine Layer Isolation)](#72-viewport-hook-splitting-engine-layer-isolation)
- [8. Engine Layer (src/engine)](#8-engine-layer-srcengine)
- [9. General Rules Checklist](#9-general-rules-checklist)

---

## 1. Global Hosts (Mounted Once in App.jsx)

All global hosts are mounted once at the root of App; business code only calls the services and never renders these hosts manually.

### 1.1 ModalHost (Modal Host)

`src/components/modal/ModalHost.jsx`

Subscribes to the `ModalManager` singleton and renders all modals currently in the stack.

```jsx
import ModalHost from './components/modal/ModalHost.jsx';

<ModalHost />;
```

### 1.2 ToastHost (Notification Host)

`src/components/toast/ToastHost.jsx`

Subscribes to `ToastManager` and renders the global notification list.

```jsx
import ToastHost from './components/toast/ToastHost.jsx';

<ToastHost />;
```

### 1.3 TooltipHost (Tooltip Host)

`src/components/primitives/TooltipHost.jsx`

Uses event delegation to listen for elements carrying `data-astra-tip`; the bubble has an arrow and automatically flips to prevent overflow. Delayed display: ~600ms on the first hover, ~120ms after a tooltip has been shown once (warm).

```jsx
import TooltipHost from './components/primitives/TooltipHost.jsx';

<TooltipHost />;
```

> Business components do **not** need to render a Tooltip manually; just use [`tip()`](#24-tooltiptip-tooltip-declaration) to attach `data-*` attributes to the element.

### 1.4 DialogProvider (Confirm/Input Dialogs)

`src/hooks/useDialog.jsx`

Promise-based versions of alert / confirm / prompt that replace the browser's native dialogs. Mount once at the root of the component tree.

```jsx
import { DialogProvider } from './hooks/useDialog.jsx';

<DialogProvider>
  <AppContent />
</DialogProvider>;
```

---

## 2. Services / Singletons

### 2.1 ModalManager (Modal Dispatch)

`src/lib/ModalManager.js` — global singleton `modal`; opens any component via a Promise and is decoupled from React. Rendered by the subscribing `ModalHost`.

```js
import { modal } from '../lib/ModalManager.js';

// Opens the modal component (auto-injects isOpen + onClose); resolves the result when closed
const result = await modal.open(FileBrowserDialog, {
  mode: 'save',
  filters: [...],
});
if (result) { /* The user clicked save */ }

// Closes all; reopening the same component is ignored (resolves null)
modal.closeAll();
```

| Method      | Signature                         | Returns         | Description                                                                                  |
| ----------- | --------------------------------- | --------------- | -------------------------------------------------------------------------------------------- |
| `open`      | `(Component, props = {}) => Promise` | `Promise<any>`  | Opens the modal (injects `isOpen`/`onClose`); reopening the same component returns an already-resolved promise |
| `closeAll`  | `() => void`                      | `void`          | Closes all; pending Promises resolve `null`                                                  |
| `subscribe` | `(listener) => unsubscribe`       | `Function`      | Subscribes to stack changes (for `ModalHost` only)                                           |

Usage example (opening from the Toolbar in App.jsx):

```js
import { modal } from '../lib/ModalManager.js';
import InfoModal from './components/InfoModal.jsx';

modal.open(InfoModal, { type: 'about' });
```

### 2.2 ToastManager (Notification List)

`src/lib/ToastManager.js` — global singleton `Toast`; rendered by the subscribing `ToastHost`.

```js
import { Toast } from '../lib/ToastManager.js';

Toast.success('保存成功');
Toast.error('操作失败');
Toast.warning('磁盘空间不足');
Toast.info('数据已加载');
Toast.show('自定义消息', 'info', 5000); // (message, type, duration)

Toast.close(id); // close the specified toast
Toast.closeAll(); // close all toasts
```

| Method                     | Signature                    | Description                                       |
| -------------------------- | ---------------------------- | ------------------------------------------------- |
| `show`                     | `(message, type, duration)`  | Basic method; returns the toast id                |
| `success/error/warning/info` | `(message, duration=3000)` | Convenience types (error 4000, warning 3500)      |
| `close` / `closeAll`       | `(id)` / `()`                | Close                                             |
| `subscribe`                | `(listener) => unsubscribe`  | Subscribes to list changes                        |

### 2.3 ShortcutManager (Keyboard Shortcuts)

`src/lib/ShortcutManager.js` — global singleton `shortcuts`; imperative with configurable hotkeys, bindings persisted to `localStorage('astra-keybindings')`.

```js
import { shortcuts, formatShortcutDisplay } from '../lib/ShortcutManager.js';

shortcuts.define({
  id: 'file.save', // Unique id
  label: '保存', // Display name (optional; defaults to id)
  category: 'file', // Category (grouping in the preferences UI)
  keys: 'ctrl+s', // Default combination; supports 'a|b' multi-binding
  handler: (e) => {
    saveProject();
  },
});

// Unregister on unmount to avoid stale triggers
useEffect(() => () => shortcuts.remove('file.save'), []);

// Read the display format (for menu shortcut hints)
formatShortcutDisplay(shortcuts.getBinding('file.save')); // "Ctrl+S"

// User-customized bindings (preferences UI)
shortcuts.setBinding('file.save', 'ctrl+shift+s');
shortcuts.resetBinding('file.save');
shortcuts.resetAll();

// Subscribe to binding changes (menu hints follow hotkey settings)
useEffect(() => shortcuts.subscribe(() => setTick((t) => t + 1)), []);
```

See `matchesCombo(e, 'ctrl+s')` / `formatShortcut(e)` for the combination format (used for recording). `ctrl` and `meta` are treated as equivalent.### 2.4 tooltip.tip() (Tooltip Declaration)

`src/lib/tooltip.js`

Attaches Tooltip data attributes to an element, working together with the global `TooltipHost`.

```jsx
import { tip } from '../lib/tooltip.js';

<button {...tip(msg('hierarchy.delete'))}>删除</button>

// Specify a placement (auto-flips when out of space)
<button {...tip('朝上', 'top')}>打开</button>
```

```js
tip(content, (place = 'top')); // -> { 'data-astra-tip': content, 'data-astra-place': place }
```

### 2.5 SettingsRegistry (Settings)

`src/settings/settingsRegistry.js` — global registry `Settings`; centrally manages the **definition, default values, categories, and persistence** of built-in/plugin settings, replacing scattered `localStorage.getItem('astra-...')` calls.

```js
import { Settings, initBuiltInSettings } from '../settings/settingsRegistry.js';

// Register built-in settings at app startup (theme / autosaveEnabled / maxSnapshots)
initBuiltInSettings();

// Adding a setting: define with register, usable after build()
Settings.register({
  key: 'mySetting',
  defaultValue: 10,
  category: 'mine',
  label: 'settings.mySetting',
  type: 'number', // 'text' | 'number' | 'boolean' | 'select'
  options: [{ value: 'a', label: '选项A' }],
});

// Read / write
Settings.get('theme');
Settings.set('theme', 'light');
Settings.reset('theme');
Settings.getDefinitionsByCategory(); // Grouped rendering in the preferences UI
```

> Setting values are uniformly persisted to `localStorage('astra-settings')`. Scattered keys from older versions, such as `astra-theme`, are migrated once on the first build.

---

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

---

## 4. Common Components

### 4.1 Modal (Modal Shell / react-rnd)

`src/components/Modal.jsx` — unified shell built on `react-rnd`; supports **dragging + resizing**; centered by default. All modal content components are wrapped with it.

```jsx
import Modal from './components/Modal.jsx';

export function MyModal({ isOpen, onClose }) {
  return (
    <Modal
      isOpen={isOpen}
      onClose={onClose}
      title="设置"
      width={650}
      height={420}
      footer={
        <button className="btn btn-primary" onClick={onClose}>
          确定
        </button>
      }
    >
      <div>这里是内容</div>
    </Modal>
  );
}
```

| Prop                                               | Type             | Default             | Description                                                    |
| -------------------------------------------------- | ---------------- | ------------------- | ------------------------------------------------------------- |
| `isOpen`                                           | `boolean`        | —                   | Whether visible (auto-injected as true when opened via the dispatcher) |
| `onClose`                                          | `Function`       | —                   | Close callback (auto-injected when opened via the dispatcher) |
| `title`                                            | `string`         | —                   | Title (header not rendered when omitted)                      |
| `children`                                         | `ReactNode`      | —                   | Body content                                                  |
| `footer`                                           | `ReactNode`      | —                   | Footer content (optional)                                     |
| `width` / `height`                                 | `number\|string` | `480` / `360`       | Width/height (numeric px; strings support `60%`/`50vh`)       |
| `maxWidth` / `maxHeight`                           | `number\|string` | `'90vw'` / `'85vh'` | Maximum size                                                  |
| `className` / `bodyClassName` / `overlayClassName` | `string`         | `''`                | Additional classes for each region                            |
| `closeButton`                                      | `boolean`        | `true`              | The × button in the top-right corner                          |
| `closeOnOverlayClick`                              | `boolean`        | `true`              | Close when clicking the overlay                               |
| `closeOnEscape`                                    | `boolean`        | `true`              | Close on Esc                                                   |
| `modalRef`                                         | `ref`            | —                   | Bound to the overlay                                           |
| `...props`                                         | `Object`         | —                   | Pass-through to `Rnd` (e.g. `minWidth`/`enableResizing`)      |

> The size conversion `toPx()` supports numbers as well as `%`/`vw`/`vh` strings, ultimately constrained by `maxWidth/maxHeight`.

### 4.2 DropdownMenu (Dropdown / Context Menu)

`src/components/DropdownMenu.jsx` — the **only** menu-rendering component (built on `@szhsin/react-menu`), with two modes:

**Mode A: Trigger mode** (Toolbar menus, the component manages its own open/close)

```jsx
import DropdownMenu from '../components/DropdownMenu.jsx';
import { useRef } from 'react';

const menuRef = useRef(null);
// Hotkey control: menuRef.current?.open() / close() / toggle()

<DropdownMenu
  ref={menuRef}
  label="文件"
  items={[
    {
      label: '新建',
      icon: <IconNew className="menu-icon" />,
      shortcut: 'Ctrl+N',
      onClick: handleNew,
    },
    { divider: true },
    {
      label: '删除',
      icon: <IconDelete className="menu-icon" />,
      danger: true,
      onClick: handleDelete,
    },
    {
      label: '语言',
      icon: <IconLang className="menu-icon" />,
      submenu: [
        { label: '中文', active: true, onClick: () => setLocale('zh') },
        { label: 'English', onClick: () => setLocale('en') },
      ],
    },
  ]}
  roundedCorners="bottom"
/>;
```

**Mode B: Controlled mode** (context / Add / Logo menus — pixel-precise positioning)

```jsx
import DropdownMenu from '../components/DropdownMenu.jsx';
import { useDropdownMenu } from '../hooks/useDropdownMenu.js';

const menu = useDropdownMenu({ onClose: () => setContextMenuObject(null) });

// Trigger
<div onContextMenu={(e) => { e.preventDefault(); menu.openAt(e.clientX, e.clientY); }}>右键我</div>

<DropdownMenu
  isOpen={menu.isOpen}
  onClose={menu.close}
  position={menu.position}
  menuRef={menu.menuRef}
  roundedCorners="all"
  items={contextMenuItems}
/>
```

Custom content via `children` is also supported (not recommended; breaks the unified style).

**items data structure:**

| Field                | Type                 | Description                                      |
| -------------------- | -------------------- | ------------------------------------------------ |
| `label`              | `string\|ReactNode`  | Display text                                     |
| `icon`               | `ReactNode`          | Icon (unified `className="dropdown-icon"`)       |
| `onClick`            | `Function`           | Click callback (auto-closes)                     |
| `disabled` / `danger`| `boolean`            | Disabled / danger red                            |
| `shortcut`           | `string`             | Shortcut hint (styled in Trigger mode)           |
| `submenu`            | `Array<Item>`        | Submenu                                          |
| `active`             | `boolean`            | Active (shows ✓)                                 |
| `divider`            | `boolean`            | Divider                                          |

**roundedCorners:**

```jsx
<DropdownMenu roundedCorners="all" />     {/* or bottom / top / none */}
<DropdownMenu roundedCorners={{ topLeft: true, topRight: false, bottomLeft: true, bottomRight: false }} />
```### 4.3 useDropdownMenu (Menu State Hook)

`src/hooks/useDropdownMenu.js` — pure state; no DOM listening (handled by the component).

```js
import { useDropdownMenu } from '../hooks/useDropdownMenu.js';

const menu = useDropdownMenu({ onOpen, onClose });

// menu.isOpen / menu.position({x,y} | null) / menu.menuRef
// menu.open() / menu.close() / menu.toggle() / menu.openAt(x, y)
```

### 4.4 Dialog Component (Alert/Confirm/Prompt)

`src/components/Dialog.jsx` — three convenient dialog layers, all reusing the `Modal` shell. Usually not rendered directly; use [`useDialog`](#14-dialogprovider-confirminput-dialogs):

```js
const dialog = useDialog();
await dialog.alert('操作失败');
const ok = await dialog.confirm('确认删除？', '提示', { confirmText: '删除', cancelText: '取消' });
const name = await dialog.prompt('输入名字', '默认值', '标题', '占位符');
```

| Method    | Signature                                                                     | Returns               |
| --------- | ------------------------------------------------------------------------------ | --------------------- |
| `alert`   | `(message, title?) => Promise<void>`                                           | Resolves after close  |
| `confirm` | `(message, title?, options?) => Promise<boolean>`                              | true / false          |
| `prompt`  | `(message, defaultValue?, title?, placeholder?) => Promise<string\|null>`      | value / null          |

> When `DialogProvider` mounts, it replaces `window.alert/confirm/prompt` with its own implementation; it restores them on unmount.

### 4.5 ColorPicker

`src/components/primitives/ColorPicker.jsx` — built on react-colorful; the popover portals to body and auto-prevents overflow.

```jsx
import ColorPicker from './primitives/ColorPicker.jsx';

<ColorPicker value={color} onChange={setColor} title={msg('inspector.color')} />;
```

| Prop                  | Type                      | Default      | Description                        |
| --------------------- | ------------------------- | ------------ | ----------------------------------- |
| `value`               | `string`                  | `'#ffffff'`  | Current color hex (auto-prepends `#`) |
| `onChange`            | `(color: string) => void` | —            | Change callback (hex)              |
| `className` / `title` | `string`                  | `''` / —     | Additional class / Tooltip hint    |

### 4.6 RenameInput (Inline Rename)

`src/components/primitives/RenameInput.jsx` — selects all on focus, submits on Enter, cancels on Escape/blur, and stops click bubbling.

```jsx
import RenameInput from './primitives/RenameInput.jsx';

{
  isRenaming ? (
    <RenameInput
      value={obj.name}
      className="hierarchy-rename-input"
      onSubmit={(value) => {
        onRenameObject(obj.id, value);
        stopRenaming();
      }}
      onCancel={stopRenaming}
    />
  ) : (
    <span className="hierarchy-item-name">{obj.name}</span>
  );
}
```

> Submitting an empty value is treated as cancel.

### 4.7 Toast (Notification Item)

`src/components/Toast.jsx` — a single notification item + container; normally used through `ToastManager`, so components don't need to render it manually.

```jsx
import { ToastContainer } from './components/Toast.jsx';
<ToastContainer toasts={toasts} onClose={closeToast} />;
```

### 4.8 ResizablePanel (Resizable Panel)

`src/components/ResizablePanel.jsx` — resize width/height by dragging; size persisted (`storageKey-width/height`).

```jsx
import ResizablePanel from './components/ResizablePanel.jsx';

// Horizontal width adjustment
<ResizablePanel direction="horizontal" side="left"
  minWidth={200} maxWidth={500} defaultWidth={280}
  storageKey="astra-left-sidebar-width">
  <HierarchyPanel />
</ResizablePanel>

// Vertical height adjustment
<ResizablePanel direction="vertical"
  minHeight={100} maxHeight={400} defaultHeight={150}
  storageKey="astra-bottom-panel-height">
  <AssetsPanel />
</ResizablePanel>
```

> For bottom panels, the dedicated `BottomPanel` is preferred (see 5.3; state is consolidated in `useBottomPanelStore`).

---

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

---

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

<small>This document was partially generated by AI; some things still require your own research.</small>