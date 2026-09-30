# 组件模板使用文档

**语言：** [中文](./Element-Template) | [English](./Element-Template-EN)

> Astra 3D Engine 可复用元素与代码模式速查。新增组件时先查本文档：能复用全局宿主/服务/组件/Hook 的，不要手搓 `useState` + `useRef` + `useEffect`。

## 文档页面

- [全局宿主与服务单例](./Element-Template-Foundations)
  - [1. 全局宿主（App.jsx 一次性挂载）](./Element-Template-Foundations#1-全局宿主appjsx-一次性挂载)
  - [2. 服务 / 单例](./Element-Template-Foundations#2-服务--单例)
- [状态管理（zustand store）](./Element-Template-Stores)
  - [3.1 Store 写法约定](./Element-Template-Stores#31-store-写法约定)
  - [3.2 持久化约定](./Element-Template-Stores#32-持久化约定)
  - [3.3 撤销/重做（createHistorySlice）](./Element-Template-Stores#33-撤销重做createhistoryslice)
  - [3.4 Store 一览](./Element-Template-Stores#34-store-一览)
- [通用组件](./Element-Template-Components)
  - [4.1 Modal（模态框外壳 / react-rnd）](./Element-Template-Components#41-modal模态框外壳--react-rnd)
  - [4.2 DropdownMenu（下拉 / 右键菜单）](./Element-Template-Components#42-dropdownmenu下拉--右键菜单)
  - [4.3 useDropdownMenu（菜单状态 Hook）](./Element-Template-Components#43-usedropdownmenu菜单状态-hook)
  - [4.4 Dialog 组件（Alert/Confirm/Prompt）](./Element-Template-Components#44-dialog-组件alertconfirmprompt)
  - [4.5 ColorPicker（取色器）](./Element-Template-Components#45-colorpicker取色器)
  - [4.6 RenameInput（内联重命名）](./Element-Template-Components#46-renameinput内联重命名)
  - [4.7 Toast（通知条目）](./Element-Template-Components#47-toast通知条目)
  - [4.8 ResizablePanel（可调整尺寸面板）](./Element-Template-Components#48-resizablepanel可调整尺寸面板)
- [面板布局与国际化](./Element-Template-Panels)
  - [5. 面板 / 布局体系](./Element-Template-Panels#5-面板--布局体系)
  - [6. 国际化 / 工具 / 常量](./Element-Template-Panels#6-国际化--工具--常量)
- [拆分模式与规则](./Element-Template-Patterns)
  - [7. 大型组件拆分模式](./Element-Template-Patterns#7-大型组件拆分模式)
  - [8. 引擎层（src/engine）](./Element-Template-Patterns#8-引擎层srcengine)
  - [9. 通用规则清单](./Element-Template-Patterns#9-通用规则清单)

---

> 英文版对应页面见 [Component Template EN](./Element-Template-EN)。
