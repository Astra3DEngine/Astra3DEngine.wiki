# Component Template - Global Hosts & Services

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
