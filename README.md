# ThirdNet ProtoPick

指向任意元素，告诉 AI 该怎么改。

一个书签工具，可以让你在任意网页上可视化选取元素、添加指令，并复制结构化提示词 — 粘贴到 Claude Code、Codex、Cursor 或任意 AI 编程助手中使用。

## 安装

1. 打开安装页面
2. 将 **ProtoPick** 按钮拖到书签栏
3. 完成

## 使用方法

打开任意网页，点击 **ProtoPick** 书签。

| 操作 | 作用 |
|---|---|
| **点击** | 选取元素 |
| **拖拽** | 框选多个元素 |
| **✎ 按钮** | 添加元素级指令 |
| **⌘C** | 复制提示词到剪贴板 |
| **Esc** | 清除选择 |

复制的提示词包含元素元数据（标签、选择器、文本、框架组件信息）以及你添加的指令。

## 示例输出

```
Page: /dashboard

1. .hero-title <h1>
   selector: body > main > section > h1
   source: src/components/Hero.tsx:12
   component: Layout › Hero
   text: "Welcome to the Dashboard"
   html: <h1 class="hero-title">Welcome to the Dashboard</h1>
   instruction: Make this red and larger

2. .sidebar <nav>
   selector: body > aside > nav
   text: "Home Settings Profile Logout"
   html: <nav class="sidebar">…
   instruction: Add an "Analytics" link after "Settings"
```

## 工作原理

将书签拖到书签栏，在任意页面点击即可注入 `editor.css` + `editor.js`。所有操作均在客户端运行 — 不发送任何数据。

## 开发

```bash
# 编辑 assets/editor.js 和 assets/editor.css

# 本地启动安装页
npx serve .

# 推送到 main 分支 — GitHub Pages 自动部署安装页面
```

## 许可证

MIT
