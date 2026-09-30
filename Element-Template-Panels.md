# 组件模板 · 面板布局与国际化

## 5. 面板 / 布局体系

### 5.1 面板注册表（panelMeta）

`src/components/panels/panelMeta.js` — 合并侧栏视图与 dock 面板的元信息（图标/标题/组件），供 ActivityBar / Sidebar / Dock 共用。

```js
import { PANEL_META } from './components/panels/panelMeta.js';
// PANEL_META = { ...SIDEBAR_VIEWS, ...DOCK_PANELS }
```

### 5.2 ActivityBar / Sidebar / sidebarViews

`src/components/sidebar/sidebarViews.js` — VSCode 活动栏模型注册表，**组件由 App 装配时注入**（避免循环依赖）：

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

App.jsx 装配：

```js
registerSidebarViews({
  hierarchy: HierarchyPanel,
  scene: ScenePanel,
  prefabs: PrefabsPanel,
});
```

### 5.3 Dock / dockPanels / BottomPanel

`src/components/dock/dockPanels.js` — 可停靠面板注册表（底部/侧栏共用），同样由 App 注入组件：

```js
export const DOCK_PANELS = {
  assets: { id: 'assets', icon: IconImage, titleKey: 'assets.title', Component: null },
  terminal: { id: 'terminal', icon: IconCode, titleKey: 'dock.terminal', Component: null },
};
export function registerDockPanels(views) {
  /* ... */
}
```

- `Dock.jsx`：底部横向 Tab 条 + 当前面板；Tab 可拖到 ActivityBar（拖出），侧栏标题也可拖回（拖入）。
- `BottomPanel.jsx`：VSCode 式底部面板，状态收敛于 `useBottomPanelStore`（收起/高度），向下拖到底收起，隐藏后从状态栏手柄展开。
- `TerminalPlaceholder.jsx`：终端占位。

### 5.4 EditorTabBar / workspaceTabs

`src/components/tabs/EditorTabBar.jsx` — 顶部编辑器 Tab（preview/code 切换），数据在 `useWorkspaceTabsStore`（`WORKSPACE_TABS` + `activeTab`）。

---

## 6. 国际化 / 工具 / 常量

### 6.1 i18n（msg / setLocale）

`src/i18n/index.js` — 所有用户可见文本必须走 `msg('key')`，禁止硬编码中英文。

```js
import { msg, getLocale, setLocale, toggleLocale, languages } from '../i18n/index.js';

msg('inspector.name'); // 取文本
msg('status.objects', { count: 5 }); // 插值 {count}（占位替换）
setLocale('en'); // zh/en/ja/ru/la
```

- 插值格式：`msg(key, { param })` 替换文本中的 `{param}`。
- tooltip 用 `tip(msg('key'))`；Toast/对话框用 `msg('key', { param })`。
- 新增 key 必须同步到 5 个语言文件（zh/en/ja/ru/la，键严格对齐），改后跑 `pnpm test`（i18n 用例）。
- 语言以 i18n 为唯一来源（勿从 Settings 读 `language`，该键已移除）。

### 6.2 工具函数

| 模块                        | 导出                                                                                                           | 用途                                |
| --------------------------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `utils/id.js`               | `generateGUID()` / `generateId()` / `generatePrefixedId(prefix)` / `getBasename(path)`                         | 统一 ID 生成与路径基名              |
| `utils/localstorage.js`     | `readRawLocalStorage(key, fb)` / `writeRawLocalStorage(key, v)` / `readLocalStorage` / `setItemToLocalStorage` | 安全 localStorage 读写（try/catch） |
| `utils/names.js`            | `generateUniqueName(base, objects, excludeId?)`                                                                | 场景内唯一命名                      |
| `utils/pathUtils.js`        | `normalizePath` / `formatSize` / `formatDate` / `splitPathParts`                                               | 路径规范化与格式化                  |
| `utils/fileImport.js`       | `getMimeType` / `collectDirectoryInto` / `importFileCollection`                                                | 资产导入逻辑（GLTF 资源打包）       |
| `utils/projectSchema.js`    | `editorObjectToEngineObject` / `engineObjectToEditorObject`                                                    | 编辑器↔引擎对象转换                 |
| `utils/projectExporter.js`  | `exportProjectAsAstra` / `importProjectFromAstra`                                                              | .astra 导入导出（ZIP）              |
| `utils/themeManager.js`     | `applyTheme(theme)`                                                                                            | 主题应用                            |
| `utils/recentProjectsDB.js` | —                                                                                                              | 最近项目（IndexedDB）               |

> 发现重复实现时收敛到 `utils/`，不要复制粘贴（历史教训：ID/路径/导入逻辑均曾分散）。

### 6.3 meta.js 单一来源

`src/meta.js` — 版本号以 `package.json` 为唯一来源：

```js
import { ENGINE_VERSION, PROJECT_FORMAT_VERSION, ENGINE_META } from './meta.js';
```
