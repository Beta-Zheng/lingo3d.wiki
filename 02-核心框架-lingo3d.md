# 02 核心框架 lingo3d

`lingo3d/` 是整个仓库的核心（v2.1.1-alpha.5），以 tsc 直接产出声明式 lib。入口为 `lingo3d/src/index.ts`（导出所有显示对象与 API），`lingo3d/src/main.ts` 则是编辑器形态的启动入口：`import "./index"` 后 `new LingoEditor()`。

## 目录速览

```
lingo3d/src/
├── api/          对外 API：序列化、spawn、截图、撤销栈、资源路径等
├── collections/  全局对象集合（如 pxCollections 物理_actor 映射）
├── compiler/     compileScript.ts —— 用户脚本编译（Babel AST）
├── display/      所有显示对象（场景实体）
├── editor/       内嵌可视化编辑器（见 03 页）
├── engine/       three.js 场景/渲染循环/输入/PhysX 物理等底层设施
├── events/       全局事件总线（onRender、onKeyDown、onPhysics…）
├── interface/    I* 接口契约（对外类型，如 IModel、ICamera）
├── math/ memo/ pools/ pointers/ states/ throttle/ typeGuards/ utils/
├── ui/           核心内 UI（Preact）
└── globals.ts    全局常量（单位换算 CM2M/M2CM、VERSION、STANDARD_FRAME 等）
```

## 显示对象体系（display/）

以 `display/core/` 中的继承链为骨架，具体对象（Model、Dummy、相机、灯光、关节等）逐层扩展：

```mermaid
graph TD
    A["Appendable（display/core/Appendable.ts，extends Disposable）"] --> B[MeshAppendable]
    B --> C[AnimatedObjectManager]
    C --> D[SimpleObjectManager]
    D --> E[GimbalObjectManager]
    E --> F[VisibleObjectManager]
    F --> G[PhysicsObjectManager]
    G --> H[Primitive / Loaded]
    H --> I[Model]
    I --> J[Dummy]
    G --> K[primitives: Cube / Sphere / Cone / Cylinder / Plane / Torus …]
    E --> L[CameraBase → Camera / OrbitCamera / ThirdPersonCamera…]
    E --> N[LightBase → PointLight / SpotLight / DirectionalLight / AmbientLight…]
    F --> M[Group]
    G --> O[joints: D6Joint / RevoluteJoint / SphericalJoint / FixedJoint / PrismaticJoint]
```

要点（文件依据）：

- 主继承链（均已核实 `extends` 子句）：`display/core/Appendable.ts` → `display/core/MeshAppendable.ts` → `display/core/AnimatedObjectManager/index.ts` → `display/core/SimpleObjectManager.ts` → `display/core/GimbalObjectManager.ts` → `display/core/VisibleObjectManager.ts` → `display/core/PhysicsObjectManager.ts`。
- `Model extends Loaded`（`display/Model.ts`），`Dummy extends Model`（`display/Dummy/index.ts`），几何体基类 `Primitive` 与加载型基类 `Loaded`（`display/core/Loaded.ts`）都直接继承 `PhysicsObjectManager`。
- 相机基类 `CameraBase` 与灯光基类 `LightBase` 均继承 `GimbalObjectManager`（分别见 `display/core/CameraBase/index.ts`、`display/core/LightBase.ts`）；`Group extends VisibleObjectManager`（`display/Group.ts`）；`Environment`、`Curve`、`CharacterRig`、`Audio` 等继承 `MeshAppendable`。
- `PhysicsObjectManager.ts` 通过 `physxPtr`（`pointers/physxPtr.ts`）与 PhysX 交互，支持 `physics: "character" | "map" | "physics"` 等模式，几何体由 `engine/physx/cookConvexGeometry.ts` / `cookTrimeshGeometry.ts` 烘焙。
- 具体对象：`display/Model.ts`（加载 glTF/FBX 等）、`display/Dummy.ts`（角色）、`display/Group.ts`、`display/Skybox.ts`、`display/Water.ts`、`display/Reflector.ts`、`display/HTMLMesh/`、`display/Timeline.ts` 等；相机在 `display/cameras/`、灯光在 `display/lights/`、基础几何在 `display/primitives/`。
- 对外接口与实现一一对应：`interface/IModel.ts`、`interface/IPhysicsObjectManager.ts` 等 I* 文件即公共 API 的类型契约。
- 复用行为通过 mixins 组合：`display/core/mixins/`（如 textured、autoRotate、draggable 等 mixin）。

## ECS 风格系统（systems/）

引擎不把逻辑塞进对象方法，而是用"系统函数 + 全局信号状态"驱动，这是本代码库最鲜明的架构特征：

- **状态**：`states/` 目录，基于 `@lincode/reactivity` 的 `createEffect` 信号（如 `useRenderer`、`useFps`、`useWorldMode`）。
- **指针**：`pointers/` 目录，把信号值以 `xxxPtr` 数组形式共享给热路径代码（如 `dtPtr`、`fpsRatioPtr`、`physxPtr`），避免闭包开销。
- **系统**：`systems/` 中每个文件是一个横切系统，例如 `dummySystem.ts`、`thirdPersonCameraSystem.ts`、`hitTestSystem.ts`、`moveToSystem.ts`、`waterSystem.ts`、`timelineFramePtrSystem.ts` 等。系统统一用 `systems/utils/createInternalSystem.ts` 创建，随渲染循环逐帧执行；`updateSystemsSystem.ts` 负责把用户脚本注册的具名系统（`userlandNameSystemMap`）挂到对象上。

```mermaid
flowchart LR
    A[渲染循环 engine/eventLoop.ts] -->|每帧 dt| B[updateDTSystem]
    B --> C[createInternalSystem 注册的各系统逐帧执行]
    C --> D1[dummySystem 角色动画]
    C --> D2[thirdPersonCameraSystem 跟随]
    C --> D3[hitTestSystem 拾取]
    C --> D4[物理步进 physxLoop]
    D4 --> E[onPhysics 事件]
    C --> F[渲染 renderLoop]
```

## 引擎底层（engine/）

`engine/index.ts` 聚合了各底层模块：`scene.ts`（three 场景）、`renderLoop/`（渲染管线）、`mainCamera.ts` / `mainCameraManager.ts`（主相机管理）、`mouse.ts` / `keyboard.ts` / `gamepad.ts`（输入）、`raycast/`（拾取）、`transformControls/`（编辑器变换手柄）、`hotkeys/`（编辑器快捷键）、`physx/`（物理）、`skyShader.ts`、`override/`（对 three 的补丁）。

主循环在 `engine/eventLoop.ts`：用 three `Clock` 计算 dt，写入 `dtPtr`/`fpsRatioPtr`，在 `worldMode === "runtime"` 或页面隐藏时暂停。

## 事件总线（events/）

`events/` 目录基于 `@lincode/events` 提供全局事件：渲染类（`onRender.ts`、`onBeforeRender.ts`、`onAfterRender.ts`）、输入类（`onKeyDown.ts`、`onMouseClick.ts`…）、物理（`onPhysics.ts`）、编辑器协作（`onSceneGraphChange.ts`、`onTransformEdit.ts`、`onEditorRefresh.ts`…）。这是"用户代码 ↔ 引擎 ↔ 编辑器"三方的解耦通道。

## 用户脚本编译（compiler/）

`compiler/compileScript.ts` 借助 `@babel/parser` + `@babel/traverse` + `@babel/generator`（以及 `parse-ts-to-ast`）把用户在编辑器里写的 TypeScript 脚本编译成可在运行时执行的代码，是"编辑器内写逻辑"能力的基础；编辑器端的脚本编写界面见 `lingo3d/src/editor/ScriptEditor/`。

## API 层（api/）

- `api/serializer/`：场景序列化/反序列化（编辑器保存与发布的载体）。
- `api/spawn.ts`、`api/preload.ts`、`api/root.ts`、`api/settings/`：运行时配置与资源管理。
- `api/screenshot.ts`：截图；`api/undoStack.ts`：编辑器撤销栈；`api/frameSync.ts`：跨帧同步；`api/createProxy.ts`：代理对象（绑定层导出）。
