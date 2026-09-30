# Component Template Usage Guide

**Language:** [中文](./Element-Template) | [English](./Element-Template-EN)

> Quick reference for the Astra 3D Engine's reusable elements and code patterns. Before writing a new component, consult this document first: whenever a global host / service / component / Hook can be reused, don't hand-roll `useState` + `useRef` + `useEffect`.

## Document Pages

- [Global Hosts & Services](./Element-Template-Foundations-EN)
  - [1. Global Hosts (Mounted Once in App.jsx)](./Element-Template-Foundations-EN#1-global-hosts-mounted-once-in-appjsx)
  - [2. Services / Singletons](./Element-Template-Foundations-EN#2-services--singletons)
- [State Management (zustand store)](./Element-Template-Stores-EN)
  - [3.1 Store Conventions](./Element-Template-Stores-EN#31-store-conventions)
  - [3.2 Persistence Conventions](./Element-Template-Stores-EN#32-persistence-conventions)
  - [3.3 Undo/Redo (createHistorySlice)](./Element-Template-Stores-EN#33-undoredo-createhistoryslice)
  - [3.4 Store Overview](./Element-Template-Stores-EN#34-store-overview)
- [Common Components](./Element-Template-Components-EN)
  - [4.1 Modal (Modal Shell / react-rnd)](./Element-Template-Components-EN#41-modal-modal-shell--react-rnd)
  - [4.2 DropdownMenu (Dropdown / Context Menu)](./Element-Template-Components-EN#42-dropdownmenu-dropdown--context-menu)
  - [4.3 useDropdownMenu (Menu State Hook)](./Element-Template-Components-EN#43-usedropdownmenu-menu-state-hook)
  - [4.4 Dialog Component (Alert/Confirm/Prompt)](./Element-Template-Components-EN#44-dialog-component-alertconfirmprompt)
  - [4.5 ColorPicker](./Element-Template-Components-EN#45-colorpicker)
  - [4.6 RenameInput (Inline Rename)](./Element-Template-Components-EN#46-renameinput-inline-rename)
  - [4.7 Toast (Notification Item)](./Element-Template-Components-EN#47-toast-notification-item)
  - [4.8 ResizablePanel (Resizable Panel)](./Element-Template-Components-EN#48-resizablepanel-resizable-panel)
- [Panels & i18n](./Element-Template-Panels-EN)
  - [5. Panel / Layout System](./Element-Template-Panels-EN#5-panel--layout-system)
  - [6. Internationalization / Utilities / Constants](./Element-Template-Panels-EN#6-internationalization--utilities--constants)
- [Decomposition & Rules](./Element-Template-Patterns-EN)
  - [7. Large Component Decomposition Patterns](./Element-Template-Patterns-EN#7-large-component-decomposition-patterns)
  - [8. Engine Layer (src/engine)](./Element-Template-Patterns-EN#8-engine-layer-srcengine)
  - [9. General Rules Checklist](./Element-Template-Patterns-EN#9-general-rules-checklist)

---

> Chinese version pages: [Element Template](./Element-Template).
