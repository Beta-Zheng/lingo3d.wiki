# Lingo3D 项目 Wiki

Lingo3D 是一个面向 React / Vue 的 3D 游戏开发框架，自带完整的可视化编辑器。本 Wiki 由代码调研生成，覆盖仓库内 10 个子包的职责、核心系统、依赖关系与构建方式。

## 目录

| 页面 | 内容 |
| --- | --- |
| [01 总体架构](01-总体架构.md) | Monorepo 组成、包依赖关系图、技术栈总览 |
| [02 核心框架 lingo3d](02-核心框架-lingo3d.md) | 显示对象体系、ECS 风格系统、PhysX 物理、事件总线、脚本编译器 |
| [03 可视化编辑器](03-可视化编辑器.md) | LingoEditor 的面板组成、编辑器与引擎的交互方式 |
| [04 前端绑定 React/Vue/Vanilla](04-前端绑定-react-vue-vanilla.md) | 三种绑定层的组件包装机制与主要导出 |
| [05 辅助包](05-辅助包.md) | runtime、console、dummy、textures、wasm 的角色 |
| [06 构建与开发指南](06-构建与开发指南.md) | 各包构建工具链、开发命令、关键版本约束 |

## 快速结论（TL;DR）

- **核心是 `lingo3d/` 包**（v2.1.1-alpha.5）：基于 three.js 0.154 的引擎 + 内嵌可视化编辑器 + 基于 Babel 的脚本编译器，所有其他绑定包都围绕它构建。
- **三种使用方式**：`lingo3d-react`（React 组件）、`lingo3d-vue`（Vue 组件）、`lingo3d-vanilla`（全局脚本挂载 `window.Lingo`）。
- **物理引擎是 NVIDIA PhysX（WASM 版）**，源码位于 `lingo3d/src/engine/physx/`，而非 ammo.js / cannon.js。
- **编辑器不是独立包**：编辑器实现位于 `lingo3d/src/editor/`；`lingo3d-editor`、`lingo3d-dummy`、`lingo3d-textures` 均为空脚手架站点壳（`ambients-cli` 生成，无业务代码）。
- **运行时预览方案**：`lingo3d-runtime` 把引擎挂到 iframe 的 `window.lingo3d` 上，配合 `lingo3d-console`（console-feed）构成"在线运行 + 控制台"的组合，服务于官网式的在线体验。
