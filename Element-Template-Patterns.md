# 组件模板 · 拆分模式与规则

## 7. 大型组件拆分模式

### 7.1 子目录拆分

大组件按**子目录**拆分，主文件组合子组件、持有状态与回调；子组件通过 **props 显式注入** 数据与回调，不做闭包捕获，便于复用与测试。

```
src/components/InspectorPanel.jsx      # 主文件
src/components/inspector/
  ├── ObjectSection.jsx                # 基础属性（预制件/名称/类型/父级/颜色）
  ├── LightSection.jsx                 # 光源属性
  ├── TextureSection.jsx               # 贴图/UV
  ├── TransformSection.jsx             # 变换 + 相对变换
  └── Vector2Field.jsx                 # UV 双轴输入
```

现有拆分：

| 组件                | 子目录                    | 说明                                              |
| ------------------- | ------------------------- | ------------------------------------------------- |
| `InspectorPanel`    | `components/inspector/`   | 属性分区抽组件                                    |
| `FileBrowserDialog` | `components/fileBrowser/` | Toolbar/Sidebar/List/Footer/FileIcons             |
| `HierarchyPanel`    | `components/hierarchy/`   | `HierarchyItem.jsx` 递归树节点                    |
| `AssetsPanel`       | `components/assets/`      | `AssetItem.jsx` 网格项                            |
| `Toolbar`           | `components/toolbar/`     | `WindowControls.jsx` + `menuItems.jsx`（builder） |

### 7.2 Viewport Hook 拆分（engine 层隔离）

Viewport 独立逻辑落 `src/hooks/`，通过**参数显式注入** refs + props：

```js
// src/hooks/useXxx.js
import { useEffect } from 'react';

export function useXxx(
  { containerRef, rendererRef /* refs */ },
  { objects, currentTool /* data & callbacks */ }
) {
  useEffect(
    () => {
      /* 逻辑 */
    },
    [/* deps */]
  );
}
```

现有 hooks：

| Hook                  | 职责                                                                          |
| --------------------- | ----------------------------------------------------------------------------- |
| `useViewportPick`     | 射线拾取选中 + 播放旋转动画                                                   |
| `useSelectionOutline` | 选中高亮 + 轴心吸附                                                           |
| `useViewCubeMount`    | ViewCube 挂载                                                                 |
| `useSceneObjectSync`  | 对象数组 ↔ three mesh diff（导出 `CUBE_FACE_NAMES`/`FALLBACK_FACE_TEXTURES`） |
| `usePanelSearch`      | 面板搜索（ref/文本/显隐）                                                     |
| `useRecentProjects`   | 最近项目（IndexedDB）                                                         |
| `useAutoSave`         | 自动保存定时器                                                                |
| `useDialog`           | alert/confirm/prompt Provider + Hook                                          |
| `useDropdownMenu`     | 菜单状态 Hook                                                                 |

---

## 8. 引擎层（src/engine）

three.js 纯逻辑层，**禁止出现 React**。相对变换、材质、灯光、模型构建一律放这里，不写进组件。

| 模块               | 导出                                                                                                                                                                                                                                                                                                                            | 用途                                        |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `TreeMath.js`      | `getAllDescendants` / `getAllDescendantIds` / `computeRelativeTransform` / `computeWorldTransformFromRelative` / `computeRelativeTransformData` / `computeWorldTransformFromRelativeData` / `collectDescendantRelativeTransforms` / `applyTransformToDescendants` / `applyTransformToObject3D` / `extractTransformFromObject3D` | 层级树相对变换/后代传播（含数据版数组坐标） |
| `ObjectFactory.js` | `createObject` / `createXxxObject` / `createObjectDefaults` / `createDefaultScene`                                                                                                                                                                                                                                              | 对象/场景模板                               |
| `materials.js`     | `createPrimitiveMaterial` / `cloneTexture` / `ensureStandardMaterial` 等                                                                                                                                                                                                                                                        | 材质                                        |
| `lights.js`        | `createLightFromObject` / `createDefaultDirectionalLight` / `updateLightTargetFromObject`                                                                                                                                                                                                                                       | 光源                                        |
| `ModelLoader.js`   | `buildModelGroup` / `buildMeshPart` / `findMeshByPath`                                                                                                                                                                                                                                                                          | 模型构建                                    |
| `ViewCube.js`      | `ViewCube` / `animateCameraToDirection`                                                                                                                                                                                                                                                                                         | 视图立方体                                  |

---

## 9. 通用规则清单

1. **零手搓**：任何新菜单用 `useDropdownMenu` + `DropdownMenu`；新模态框用 `modal.open()` + `Modal`；新通知用 `Toast`；新确认/输入用 `useDialog`。不要 `useState`+`useRef`+`useEffect` 重写一遍。
2. **store selector**：组件用 `useXStore((s) => s.field)` 订阅，禁止整包订阅。
3. **localStorage**：一律走 `utils/localstorage.js`，禁止裸读 `getItem/setItem`。
4. **i18n**：所有 UI 文本走 `msg()`，新增 key 同步 5 语言。
5. **样式**：颜色只用 `variables.css` 的 CSS 变量；按钮用 `buttons.css`（`.btn`/`.btn-primary` 等）；菜单样式在 `dropdown.css`；图标统一 `className="dropdown-icon"`——禁止硬编码色值/旧类名。
6. **引擎逻辑**：three 纯逻辑放 `src/engine/`；Viewport 逻辑拆到 `src/hooks/`。
7. **工具去重**：ID/路径/导入等收敛到 `utils/`，不复制粘贴。
8. **大组件**：超过 400 行的组件按 7.1 子目录拆分，子组件 props 显式注入。
9. **代码卫生**：ESLint 零警告（`--max-warnings=0`），禁 `console.log`；不加无谓注释（保留既有"喵"风格注释）。
10. **测试**：engine 纯逻辑、stores、utils 要有测试；Viewport hooks 有测试（真实 three 数学 + mock）。
