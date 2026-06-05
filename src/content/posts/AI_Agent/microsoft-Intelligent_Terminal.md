---
title: Intelligent Terminal 0.1：微软把 AI 塞进了终端，但这次没强迫你用
published: 2026-06-05
description: '微软在 Build 2026 发布了 Windows Terminal 的 AI 分支版本 Intelligent Terminal 0.1，原生集成 AI Agent，支持 Claude Code、Copilot、Codex。这篇文章讲它是什么、怎么装、值不值得试。'
image: './microsoft-intelligent-terminal-cover.svg'
tags: [Windows, Terminal, AI, Build2026, PowerShell]
category: '精品软件'
draft: false
lang: 'zh_CN'
---

用终端的人都经历过这个流程：

命令报错 → 复制错误信息 → 打开浏览器 → 粘贴到 ChatGPT 或 Stack Overflow → 看解释 → 回到终端 → 再试一次。

这个循环不算痛苦，但确实烦。每次都要在两个窗口之间来回跳，而且 AI 那边根本看不到你的终端上下文，还得你手动解释一遍。

微软在 Build 2026 上发布的 Intelligent Terminal 0.1，想解决的就是这个问题。

## 它是什么

Intelligent Terminal 0.1 是 Windows Terminal 的一个开源实验性分支，在终端里原生集成了 AI Agent。核心逻辑是：命令报错时，终端实时检测到错误，自动加载上下文，在旁边弹出一个 Agent 面板，直接告诉你哪里出了问题，并给出修复建议。不需要复制错误，不需要切换窗口。 

这个项目由微软 Windows 产品经理 Hamza Usmani 主导开发，采用 MIT 协议开源。 

重要的一点：它和你现有的 Windows Terminal 并存安装，不会替换原来的版本。不想用  AI 的人完全不受影响。

## 怎么安装

两种方式，任选其一。

Microsoft Store 直接搜索 **Intelligent Terminal**，或者用 WinGet：

```powershell
winget install Microsoft.IntelligentTerminal
```

装完之后，它是一个独立的应用，和 Windows Terminal 互不干扰。

## 界面长什么样

核心是两个部分。

**底部状态栏**：窗口最下方有一条常驻的状态栏，左边是显示/隐藏 Agent 面板的开关和错误检测图标（检测到可修复的错误时会亮起），右边是 Agent 管理入口。

**Agent 面板**：这个面板可以显示为后台标签、侧边面板或底部面板，也可以完全关掉。它能读取当前工作目录、最近的命令历史、环境变量，以及你允许它访问的其他上下文信息，比如文件列表或错误日志。 

## 支持哪些 AI

默认使用 GitHub Copilot CLI，但支持任何兼容 Agent Communication Protocol（ACP）的 Agent，包括 Claude Code 和 Codex。 

也就是说，如果你已经在用 Claude Code，可以直接把它接进来，不必切换到 Copilot。

## 实际演示是什么效果

Build 2026 的演示中，工程师在终端里输入"找出所有占用超过 100MB 内存的进程并结束它们"，Intelligent Terminal 解析意图，生成对应的 PowerShell 命令，在预览面板里显示出来，用户确认后才执行。另一个场景是 Agent 分析构建失败的日志，并直接提议把修复应用到源代码里。 

注意这里的细节：**命令不会自动执行，需要用户确认**。这个设计挺关键，AI 出错的成本在终端里比在聊天框里高得多。

## 值不值得现在就装

可以装来体验，但要清楚它目前的定位。

Intelligent Terminal 现在是实验性阶段，微软明确标注为 experimental。Windows Development Skills 和 Windows Developer Configurations 已经正式发布，但 Intelligent Terminal 目前还属于实验预览。 

社区反应也比较两极。不少开发者肯定了错误检测和 Agent 面板的设计，也有人直接问"为什么非要把 AI 塞进所有地方"。更实质性的技术反馈是：Agent 在终端里运行涉及信任决策——哪些命令可以自主执行、哪些数据会离开本机，这些在 0.1 版本里还没有完整的说明。 

如果你日常用 PowerShell 做脚本、跑 rclone 或者其他命令行工具，装来试试是合理的。如果你对"AI 能不能读我的终端输出"这件事有顾虑，等后续版本把权限控制做清楚了再说也不迟。

## 和普通 Windows Terminal 怎么选

不是二选一的关系。

微软这次选择做 fork 而不是直接改 Windows Terminal，本身就是一个信号：他们清楚终端用户不欢迎被突然塞进来的 AI 功能，所以把实验放在了"侧室"而不是直接翻新主屋。 

目前最合理的用法是：Windows Terminal 继续用于日常工作，Intelligent Terminal 单独开着试验 AI 辅助的工作流，看看对自己的场景有没有实际帮助。

---

安装地址：Microsoft Store 搜索 **Intelligent Terminal**，或 WinGet 命令 `winget install Microsoft.IntelligentTerminal`。GitHub 仓库地址：[aka.ms/intelligent-terminal](https://aka.ms/intelligent-terminal)。
