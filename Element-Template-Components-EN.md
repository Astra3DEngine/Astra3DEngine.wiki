# Component Template - Common Components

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
```
### 4.3 useDropdownMenu (Menu State Hook)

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
