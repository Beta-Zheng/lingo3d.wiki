# 04 前端绑定 React / Vue / Vanilla

三个绑定包（`lingo3d-react`、`lingo3d-vue`、`lingo3d-vanilla`）都是对核心包 `lingo3d` 的薄封装，核心机制完全一致：**前端组件只负责声明式地创建核心对象并同步 props，真正的场景逻辑全部在 `lingo3d` 核心里**。

## React 绑定（lingo3d-react，v2.0.38）

构建：vite 产出 `dist/lingo3d-react.mjs` + `tsc --declaration` 产出 `dist/index.d.ts`（见 `lingo3d-react/package.json` scripts）。

### 组件包装机制

以 `<Model />` 为例（`lingo3d-react/src/components/display/Model.tsx`）：

```tsx
const Model = React.forwardRef<GameModel, ModelProps>((p, ref) => {
  const manager = useManager(p, ref, GameModel)
  return <ParentContext.Provider value={manager}>{p.children}</ParentContext.Provider>
})
```

- `hooks/useManager.ts` 是机制核心：创建核心类的实例（`GameModel`）、用 `useDiffProps` 计算 props 差异、经 `applyChanges` 把变更映射到核心对象的属性/方法（返回 `Cancellable` 句柄以便清理），并通过 `ParentContext` 把父对象实例传给子组件，从而用 React 组件树表达场景父子层级。
- `props/` 目录存放每个组件的 props 类型与默认值处理（`props/utils/processDefaults`）。
- 生命周期钩子：`hooks/useLoop.ts`、`useMouse.ts`、`useKeyboard.ts` 等把核心事件总线（`onRender`、`onMouseClick`…）包装成 React hooks。

### 主要导出（`lingo3d-react/src/index.ts`）

- 命名空间：`Lingo`（整包 re-export `import * as Lingo from "lingo3d"`）与若干函数：`screenshot`、`keyboard`、`mouse`、`createProxy`、`setAssetsPath`、`clientToWorld`。
- 场景组件：`World`（`components/World.tsx`）、`Setup`、`Model`、`Dummy`、`Group`、相机（`components/display/cameras/`）、灯光（`components/display/lights/`）、基础几何（`components/display/primitives/`）、关节（D6Joint、RevoluteJoint、SphericalJoint、FixedJoint、PrismaticJoint）、`Environment`、`Skybox`、`Sprite`/`SpriteSheet`、`Water`、`Reflector`、`HTMLMesh`、`SvgMesh`、`Timeline`、`SpawnPoint` 等。
- 编辑器组件：`LingoEditor`、`Editor`、`SceneGraph`、`Toolbar`、`Library`、`HUD`（`components/editor/`）。
- 逻辑组件：`components/logical/`（`Find`、`FindAll`、`Frame`、`UI`、`HTML/`）；API 组件：`components/api/Keyboard.tsx`、`Mouse.tsx`。
- 工具：`globalState`（`src/globalState.ts`）、`createPreload`（`src/createPreload.ts`）。

## Vue 绑定（lingo3d-vue，v2.0.34）

结构与 React 版一一对应：`lingo3d-vue/src/components/{display,editor,api,logical,ui}` + `hooks/`（`useManager.ts`、`useDiffProps.ts`…）+ `props/`。构建用 `vite build` + `vue-tsc` 产出 `dist/lingo3d-vue.mjs`。导出面与 React 版相同（`lingo3d-vue/src/index.ts`）：`World.vue`、`Model.vue`、`LingoEditor.vue` 等，无框架专属的 `globalState`。

## Vanilla 绑定（lingo3d-vanilla，v1.33.19）

极简形态（`lingo3d-vanilla/src/index.ts`）：导入 `lingo3d`、设置 `settings.autoMount = true`、挂到 `window.Lingo`。适用于非打包、直接 `<script>` 引入的玩法（官方示例页即此用法）。注意其版本号（1.33.x）与核心包 2.x 不同步，走的是 webpack 构建的独立站点。

## 绑定层与核心的分层示意

```mermaid
sequenceDiagram
    participant App as 用户应用（React/Vue）
    participant C as 绑定组件（如 Model.tsx）
    participant H as useManager/useDiffProps
    participant K as lingo3d 核心对象（Model 实例）
    participant E as engine 渲染循环 + systems

    App->>C: <Model src="car.glb" x=100 />
    C->>H: props + ref + 核心类
    H->>K: new Model() 并 applyChanges(props)
    K-->>H: manager 实例（ParentContext 传给子组件）
    E->>K: 每帧由 systems 更新并渲染
    App->>C: props 变化
    H->>K: diff 后仅更新变化的属性（返回 Cancellable 句柄）
    App->>C: 卸载
    H->>K: dispose / 取消句柄
```
