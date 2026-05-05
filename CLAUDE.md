# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

**ProtoPick** — AI 辅助开发的可视化 DOM 元素拾取器。用户在任意网页上点击/框选元素，为每个元素添加文字说明，然后将结构化 Prompt（CSS 选择器、文本内容、HTML 片段、React/Vue 组件信息、源文件路径）复制到剪贴板，供 Claude Code、Codex、Cursor 等 AI 编码助手使用。

通过 **Bookmarklet**（零安装，通过 GitHub Pages）分发。所有处理完全在客户端完成。

## 构建与开发命令

```bash
# 本地启动 Bookmarklet 安装页
npx serve .

# 语法检查
node -c assets/editor.js
```

无 npm 构建依赖，无测试框架。

## 架构

```
assets/editor.js + assets/editor.css  ← 核心代码（拾取逻辑 + 样式）
         │
         └─ bookmarklet：index.html 将两者拼成 javascript: URL
```

- **无框架、无打包器：** 纯原生 JS/CSS，零 npm 构建依赖。
- **CSS 命名空间：** 所有注入 UI 使用 `ai-editor-` 前缀，避免与宿主页面冲突。
- **框架检测：** 遍历 React Fiber 树（`__reactFiber*`）或 Vue 组件层级（`__vue_parent_component`、`__vue__`）提取组件名和源文件路径。
- **错误捕获：** 拦截 `console.error`、`window.onerror`、`unhandledrejection`，将运行时错误包含在复制的 Prompt 中。
- **清理：** 暴露 `window.__selectorDestroy` 用于完整卸载。

## 关键文件

| 文件 | 用途 |
|---|---|
| `assets/editor.js` | 全部拾取逻辑：悬停/点击/框选、批注、Prompt 构建、剪贴板复制 |
| `assets/editor.css` | 全部拾取样式，`ai-editor-` 命名空间 |
| `index.html` | Bookmarklet 安装页（GitHub Pages，深色主题） |

## 规范

- 提交风格：英文 conventional commits（`feat:`、`docs:`、`chore:`、`fix:`）
- README 和 UI 文案用中文；代码和文档用英文
- 许可证：MIT
