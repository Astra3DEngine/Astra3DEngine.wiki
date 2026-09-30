# 组件模板 · 状态管理

## 3. 状态管理（zustand store）

### 3.1 Store 写法约定

- 全部 `create((set, get) => ...)`。
- 组件**必须用 selector 订阅**：`useXStore((s) => s.field)`，禁止整包订阅 `const store = useXStore()`。
- action 内部调自身用局部 `get()`，跨 store 协调用 `useXStore.getState()`。`getState()` 仅用于跨 store 或事件回调。

```js
import { create } from 'zustand';

export const useExampleStore = create((set, get) => ({
  data: [],
  addItem: (item) => set((s) => ({ data: [...s.data, item] })),
}));
```

组件侧：

```jsx
const data = useExampleStore((s) => s.data); // ✅ selector
const addItem = useExampleStore((s) => s.addItem);
```

### 3.2 持久化约定

UI 状态（侧栏、tab、dock、bottom panel 等）一律走 `utils/localstorage.js`：

```js
import {
  readRawLocalStorage,
  writeRawLocalStorage,
  readLocalStorage,
  setItemToLocalStorage,
} from '../utils/localstorage.js';

// 原始字符串（UI 开关/数值）
const v = readRawLocalStorage('astra-active-tab', 'preview');
writeRawLocalStorage('astra-active-tab', 'code');

// JSON 对象
const obj = readLocalStorage('my-key'); // 解析失败返回 null
setItemToLocalStorage('my-key', { a: 1 });
```

禁止裸写 `localStorage.getItem/setItem`（业务数据除外，见 3.4 表）。

### 3.3 撤销/重做（createHistorySlice）

`src/stores/history.js` 提供历史切片，接入任意 zustand store：

```js
import { createHistorySlice } from './history.js';

export const useXStore = create((set, get) => {
  const history = createHistorySlice(set, get, [], 'scenes', ['currentSceneId']);
  return {
    scenes: [],
    currentSceneId: null,
    ...history,
    setState: (next, record = true) => history.setState(next, record), // 覆盖默认
    undo: () => {
      history.undo(); /* 清理下流状态 */
    },
    redo: () => {
      history.redo();
    },
  };
});
```

要点：

- `field`：历史作用的主字段（如 `scenes`）。
- `snapshotFields`：需随历史一并快照/恢复的附加字段（如 `currentSceneId`）。
- `setState` 默认记录历史；拖拽等高频场景结束时用 `recordCurrentState()` 手动记录一次。
- `undo/redo` 后应清理依赖该状态的其它 store（典型：`useSelectionStore.clearSelection()`），防悬垂。

### 3.4 Store 一览

| store                   | 职责                                                   | 持久化键               | 历史                  |
| ----------------------- | ------------------------------------------------------ | ---------------------- | --------------------- |
| `useScenesStore`        | 场景数组 / 当前场景 / 对象 CRUD / 剪贴板               | 无（文件服务负责）     | ✅ createHistorySlice |
| `useSelectionStore`     | 单选 `selectedObject` + 多选 `selectedObjects`（同源） | 无                     | —                     |
| `useAssetsStore`        | 资产库 + 导入（含 GLTF 解析）                          | 无                     | —                     |
| `usePrefabsStore`       | 预制件库                                               | 无                     | —                     |
| `useProjectStore`       | 项目文件名 / unsaved 标记                              | 无                     | —                     |
| `useEditorStore`        | 工具 / 播放 / 光渲染等编辑器态                         | 无                     | —                     |
| `useUIStore`            | 侧栏 active 视图 / 折叠                                | `astra-sidebar-*`      | —                     |
| `useWorkspaceTabsStore` | 顶部 tab（preview/code）                               | `astra-active-tab`     | —                     |
| `useDockStore`          | 面板停靠区（left/bottom）                              | `astra-dock-*`         | —                     |
| `useBottomPanelStore`   | 底栏高度 / 收起                                        | `astra-bottom-panel-*` | —                     |

跨场景/对象操作会联动 `useSelectionStore`（选中后清理/同步），遵循 store 内直接 `getState()` 协调即可，无需抽 coordinator。
