# 组件模板 · 全局宿主与服务单例

## 1. 全局宿主（App.jsx 一次性挂载）

全局宿主都在 App 根部挂载一次，业务代码只管调用服务，不手动渲染这些宿主。

### 1.1 ModalHost（模态框宿主）

`src/components/modal/ModalHost.jsx`

订阅 `ModalManager` 单例，渲染当前栈中的全部模态框。

```jsx
import ModalHost from './components/modal/ModalHost.jsx';

<ModalHost />;
```

### 1.2 ToastHost（通知宿主）

`src/components/toast/ToastHost.jsx`

订阅 `ToastManager`，全局渲染通知列表。

```jsx
import ToastHost from './components/toast/ToastHost.jsx';

<ToastHost />;
```

### 1.3 TooltipHost（Tooltip 宿主）

`src/components/primitives/TooltipHost.jsx`

事件委托监听带 `data-astra-tip` 的元素，气泡带箭头、自动翻转防溢出。延迟显示：首次 hover 约 600ms，显示过一次后（warm）约 120ms。

```jsx
import TooltipHost from './components/primitives/TooltipHost.jsx';

<TooltipHost />;
```

> 业务组件**不需要**手动渲染 Tooltip，用 [`tip()`](#24-tooltiptip-tooltip-声明) 给元素挂 `data-*` 属性即可。

### 1.4 DialogProvider（确认/输入弹窗）

`src/hooks/useDialog.jsx`

alert / confirm / prompt 的 Promise 版本，替换浏览器原生弹窗。组件树根部挂一次。

```jsx
import { DialogProvider } from './hooks/useDialog.jsx';

<DialogProvider>
  <AppContent />
</DialogProvider>;
```

---

## 2. 服务 / 单例

### 2.1 ModalManager（模态框调度）

`src/lib/ModalManager.js` — 全局单例 `modal`，以 Promise 打开任意组件，与 React 解耦。由 `ModalHost` 订阅渲染。

```js
import { modal } from '../lib/ModalManager.js';

// 打开模态框组件（自动注入 isOpen + onClose），关闭时 resolve 结果
const result = await modal.open(FileBrowserDialog, {
  mode: 'save',
  filters: [...],
});
if (result) { /* 用户点了保存 */ }

// 关闭所有；重复打开同一组件会被忽略（resolve null）
modal.closeAll();
```

| 方法        | 签名                                 | 返回值         | 说明                                                                  |
| ----------- | ------------------------------------ | -------------- | --------------------------------------------------------------------- |
| `open`      | `(Component, props = {}) => Promise` | `Promise<any>` | 打开模态框（注入 `isOpen`/`onClose`）；相同组件重复打开返回已 resolve |
| `closeAll`  | `() => void`                         | `void`         | 关闭全部，pending Promise resolve `null`                              |
| `subscribe` | `(listener) => unsubscribe`          | `Function`     | 订阅栈变化（仅供 `ModalHost`）                                        |

用法示例（App.jsx 中从 Toolbar 打开）：

```js
import { modal } from '../lib/ModalManager.js';
import InfoModal from './components/InfoModal.jsx';

modal.open(InfoModal, { type: 'about' });
```

### 2.2 ToastManager（通知列表）

`src/lib/ToastManager.js` — 全局单例 `Toast`，由 `ToastHost` 订阅渲染。

```js
import { Toast } from '../lib/ToastManager.js';

Toast.success('保存成功');
Toast.error('操作失败');
Toast.warning('磁盘空间不足');
Toast.info('数据已加载');
Toast.show('自定义消息', 'info', 5000); // (message, type, duration)

Toast.close(id); // 关闭指定
Toast.closeAll(); // 全部关闭
```

| 方法                         | 签名                        | 说明                                 |
| ---------------------------- | --------------------------- | ------------------------------------ |
| `show`                       | `(message, type, duration)` | 基础方法，返回 toast id              |
| `success/error/warning/info` | `(message, duration=3000)`  | 快捷类型（error 4000，warning 3500） |
| `close` / `closeAll`         | `(id)` / `()`               | 关闭                                 |
| `subscribe`                  | `(listener) => unsubscribe` | 订阅列表变更                         |

### 2.3 ShortcutManager（快捷键）

`src/lib/ShortcutManager.js` — 全局单例 `shortcuts`，命令式 + 可配置热键，绑定持久化到 `localStorage('astra-keybindings')`。

```js
import { shortcuts, formatShortcutDisplay } from '../lib/ShortcutManager.js';

shortcuts.define({
  id: 'file.save', // 唯一 id
  label: '保存', // 显示名（可省略，默认取 id）
  category: 'file', // 分类（首选项界面分组）
  keys: 'ctrl+s', // 默认组合键；支持 'a|b' 多绑定
  handler: (e) => {
    saveProject();
  },
});

// 组件卸载时注销，避免残留误触发
useEffect(() => () => shortcuts.remove('file.save'), []);

// 读取显示格式（菜单快捷键提示用）
formatShortcutDisplay(shortcuts.getBinding('file.save')); // "Ctrl+S"

// 用户自定义绑定（首选项界面）
shortcuts.setBinding('file.save', 'ctrl+shift+s');
shortcuts.resetBinding('file.save');
shortcuts.resetAll();

// 订阅绑定变化（菜单提示跟随热设置）
useEffect(() => shortcuts.subscribe(() => setTick((t) => t + 1)), []);
```

组合键格式见 `matchesCombo(e, 'ctrl+s')` / `formatShortcut(e)`（录制用）。`ctrl` 与 `meta` 视为等价。

### 2.4 tooltip.tip()（Tooltip 声明）

`src/lib/tooltip.js`

给元素挂 Tooltip 的数据属性，配合全局 `TooltipHost`。

```jsx
import { tip } from '../lib/tooltip.js';

<button {...tip(msg('hierarchy.delete'))}>删除</button>

// 指定方位（空间不足自动翻转）
<button {...tip('朝上', 'top')}>打开</button>
```

```js
tip(content, (place = 'top')); // -> { 'data-astra-tip': content, 'data-astra-place': place }
```

### 2.5 SettingsRegistry（设置）

`src/settings/settingsRegistry.js` — 全局注册表 `Settings`，内置/插件设置的**定义、默认值、分类、持久化**统一管理，取代零散 `localStorage.getItem('astra-...')`。

```js
import { Settings, initBuiltInSettings } from '../settings/settingsRegistry.js';

// 应用启动时注册内置设置（theme / autosaveEnabled / maxSnapshots）
initBuiltInSettings();

// 新增设置：register 定义，build() 后可用
Settings.register({
  key: 'mySetting',
  defaultValue: 10,
  category: 'mine',
  label: 'settings.mySetting',
  type: 'number', // 'text' | 'number' | 'boolean' | 'select'
  options: [{ value: 'a', label: '选项A' }],
});

// 读写
Settings.get('theme');
Settings.set('theme', 'light');
Settings.reset('theme');
Settings.getDefinitionsByCategory(); // 首选项界面分组渲染
```

> 设置值统一持久化到 `localStorage('astra-settings')`。旧版本散落的 `astra-theme` 等键会在首次构建时迁移一次。
