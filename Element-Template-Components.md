# 组件模板 · 通用组件

## 4. 通用组件

### 4.1 Modal（模态框外壳 / react-rnd）

`src/components/Modal.jsx` — 统一外壳，基于 `react-rnd`，支持**拖拽移动 + 缩放**；默认居中。所有模态框内容组件用它包裹。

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

| Prop                                               | 类型             | 默认                | 说明                                          |
| -------------------------------------------------- | ---------------- | ------------------- | --------------------------------------------- |
| `isOpen`                                           | `boolean`        | —                   | 是否显示（调度打开时自动注入 true）           |
| `onClose`                                          | `Function`       | —                   | 关闭回调（调度打开时自动注入）                |
| `title`                                            | `string`         | —                   | 标题（不传则不渲染 header）                   |
| `children`                                         | `ReactNode`      | —                   | body 内容                                     |
| `footer`                                           | `ReactNode`      | —                   | footer 内容（可选）                           |
| `width` / `height`                                 | `number\|string` | `480` / `360`       | 宽度/高度（数字 px，字符串支持 `60%`/`50vh`） |
| `maxWidth` / `maxHeight`                           | `number\|string` | `'90vw'` / `'85vh'` | 最大尺寸                                      |
| `className` / `bodyClassName` / `overlayClassName` | `string`         | `''`                | 各区域附加类                                  |
| `closeButton`                                      | `boolean`        | `true`              | 右上角 ×                                      |
| `closeOnOverlayClick`                              | `boolean`        | `true`              | 点遮罩关闭                                    |
| `closeOnEscape`                                    | `boolean`        | `true`              | Esc 关闭                                      |
| `modalRef`                                         | `ref`            | —                   | 绑定到 overlay                                |
| `...props`                                         | `Object`         | —                   | 透传 `Rnd`（如 `minWidth`/`enableResizing`）  |

> 尺寸换算 `toPx()` 支持数字及 `%`/`vw`/`vh` 字符串，最终受 `maxWidth/maxHeight` 约束。

### 4.2 DropdownMenu（下拉 / 右键菜单）

`src/components/DropdownMenu.jsx` — **唯一**菜单渲染组件（基于 `@szhsin/react-menu`），两种模式：

**模式 A：Trigger 模式**（Toolbar 菜单，组件自管开关）

```jsx
import DropdownMenu from '../components/DropdownMenu.jsx';
import { useRef } from 'react';

const menuRef = useRef(null);
// 快捷键控制：menuRef.current?.open() / close() / toggle()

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

**模式 B：受控模式**（右键 / Add / Logo 菜单，"我是疯子" 级定位）

```jsx
import DropdownMenu from '../components/DropdownMenu.jsx';
import { useDropdownMenu } from '../hooks/useDropdownMenu.js';

const menu = useDropdownMenu({ onClose: () => setContextMenuObject(null) });

// 触发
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

也支持 `children` 自定义内容（不推荐，破坏统一样式）。

**items 数据结构：**

| 字段                  | 类型                | 说明                                     |
| --------------------- | ------------------- | ---------------------------------------- |
| `label`               | `string\|ReactNode` | 显示文本                                 |
| `icon`                | `ReactNode`         | 图标（统一 `className="dropdown-icon"`） |
| `onClick`             | `Function`          | 点击回调（自动关闭）                     |
| `disabled` / `danger` | `boolean`           | 禁用 / 危险红                            |
| `shortcut`            | `string`            | 快捷键提示（Trigger 模式有样式）         |
| `submenu`             | `Array<Item>`       | 子菜单                                   |
| `active`              | `boolean`           | 选中（显示 ✓）                           |
| `divider`             | `boolean`           | 分隔线                                   |

**roundedCorners：**

```jsx
<DropdownMenu roundedCorners="all" />     {/* 或 bottom / top / none */}
<DropdownMenu roundedCorners={{ topLeft: true, topRight: false, bottomLeft: true, bottomRight: false }} />
```

### 4.3 useDropdownMenu（菜单状态 Hook）

`src/hooks/useDropdownMenu.js` — 纯状态，不做 DOM 监听（由组件处理）。

```js
import { useDropdownMenu } from '../hooks/useDropdownMenu.js';

const menu = useDropdownMenu({ onOpen, onClose });

// menu.isOpen / menu.position({x,y} | null) / menu.menuRef
// menu.open() / menu.close() / menu.toggle() / menu.openAt(x, y)
```

### 4.4 Dialog 组件（Alert/Confirm/Prompt）

`src/components/Dialog.jsx` — 三层便捷弹窗，均复用 `Modal` 外壳。通常不直接渲染，用 [`useDialog`](#14-dialogprovider确认输入弹窗)：

```js
const dialog = useDialog();
await dialog.alert('操作失败');
const ok = await dialog.confirm('确认删除？', '提示', { confirmText: '删除', cancelText: '取消' });
const name = await dialog.prompt('输入名字', '默认值', '标题', '占位符');
```

| 方法      | 签名                                                                      | 返回           |
| --------- | ------------------------------------------------------------------------- | -------------- |
| `alert`   | `(message, title?) => Promise<void>`                                      | 关闭后 resolve |
| `confirm` | `(message, title?, options?) => Promise<boolean>`                         | true / false   |
| `prompt`  | `(message, defaultValue?, title?, placeholder?) => Promise<string\|null>` | 值 / null      |

> `DialogProvider` 挂载时会把 `window.alert/confirm/prompt` 替换为自制实现；卸载时还原。

### 4.5 ColorPicker（取色器）

`src/components/primitives/ColorPicker.jsx` — 基于 react-colorful，弹层 portal 到 body，自动防溢出。

```jsx
import ColorPicker from './primitives/ColorPicker.jsx';

<ColorPicker value={color} onChange={setColor} title={msg('inspector.color')} />;
```

| Prop                  | 类型                      | 默认        | 说明                       |
| --------------------- | ------------------------- | ----------- | -------------------------- |
| `value`               | `string`                  | `'#ffffff'` | 当前颜色 hex（自动补 `#`） |
| `onChange`            | `(color: string) => void` | —           | 变化回调（hex）            |
| `className` / `title` | `string`                  | `''` / —    | 附加类 / Tooltip 提示      |

### 4.6 RenameInput（内联重命名）

`src/components/primitives/RenameInput.jsx` — 聚焦全选、Enter 提交、Escape/失焦取消、点击阻止冒泡。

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

> 空值提交视为取消。

### 4.7 Toast（通知条目）

`src/components/Toast.jsx` — 单个通知条目 + 容器；正常通过 `ToastManager` 使用，组件不必手动渲染。

```jsx
import { ToastContainer } from './components/Toast.jsx';
<ToastContainer toasts={toasts} onClose={closeToast} />;
```

### 4.8 ResizablePanel（可调整尺寸面板）

`src/components/ResizablePanel.jsx` — 拖拽调整宽/高，尺寸持久化（`storageKey-width/height`）。

```jsx
import ResizablePanel from './components/ResizablePanel.jsx';

// 水平调宽
<ResizablePanel direction="horizontal" side="left"
  minWidth={200} maxWidth={500} defaultWidth={280}
  storageKey="astra-left-sidebar-width">
  <HierarchyPanel />
</ResizablePanel>

// 垂直调高
<ResizablePanel direction="vertical"
  minHeight={100} maxHeight={400} defaultHeight={150}
  storageKey="astra-bottom-panel-height">
  <AssetsPanel />
</ResizablePanel>
```

> 底部面板更推荐用专用 `BottomPanel`（见 5.3，状态收敛在 `useBottomPanelStore`）。
