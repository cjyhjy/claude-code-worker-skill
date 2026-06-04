# 🤖 Claude Code Worker — 自主项目执行引擎

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Claude%20Code-blue)](https://claude.ai/code)

> 让 AI 独立完成从需求理解到代码交付的完整软件工程任务 —— 目标拆解、自我纠错、最少打扰、跨任务迭代成长。

---

## 🎯 解决什么问题

Claude Code 本身是一个对话式 AI 编码助手，但在复杂多步骤任务中存在三个痛点：

1. **被动等待**：每做完一步就停下来等用户确认
2. **重复犯错**：相同类型的 bug 换个场景又犯一次
3. **盲目重试**：遇到错误就改一改再试，不会主动搜索方案

Worker 把这套流程系统化，变成**可复用的执行引擎**。

---

## 🧠 四阶段执行流水线

```
┌─────────────────────────────────────────────────────────────┐
│                       USER INPUT                             │
│                  (任务描述 / /goal / PROMPT.md)               │
└─────────────────────────┬───────────────────────────────────┘
                          │
        ┌─────────────────▼──────────────────┐
        │   Phase 1: 理解与规划               │
        │   读取项目 → 分析技术栈 → TodoWrite  │
        │   拆解任务 → 展示计划 → 等用户确认    │
        └─────────────────┬──────────────────┘
                          │
        ┌─────────────────▼──────────────────┐
        │   Phase 2: 执行循环                 │
        │                                     │
        │   写代码 ──→ 测试 ──→ ✅ 完成        │
        │      │           │                  │
        │      │        ❌ 失败               │
        │      │           │                  │
        │      │    find-skill 搜索方案        │
        │      │    WebSearch / GitHub        │
        │      │           │                  │
        │      │      修复 → 重测              │
        │      │      （最多3次，超限问用户）    │
        │      │                              │
        │      └── 需要看界面? → screen-eye   │
        │           需要点按钮? → mouse-ops   │
        │           需要生成文档? → gen-docx  │
        └─────────────────┬──────────────────┘
                          │
        ┌─────────────────▼──────────────────┐
        │   Phase 3: 验证与报告               │
        │   全量测试 → GUI确认 → 总结报告      │
        │   列出：改了什么、怎么验证的           │
        └─────────────────┬──────────────────┘
                          │
        ┌─────────────────▼──────────────────┐
        │   Phase 4: 反思迭代                 │
        │   回头看 → 提炼模式 → 写入 memory    │
        │   下个任务自动生效 ✨                  │
        └─────────────────────────────────────┘
```

---

## 📦 安装

### 依赖 Skills（推荐全套安装）

Worker 本身只负责执行流程编排，完整效果需要配合以下 skill：

| Skill | 仓库 | 作用 |
|-------|------|------|
| **screen-eye** | [cjyhjy/screen-eye-skill](https://github.com/cjyhjy/screen-eye-skill) | 截图 + 本地视觉模型解读 |
| **mouse-ops** | [cjyhjy/mouse-ops-skill](https://github.com/cjyhjy/mouse-ops-skill) | GUI 鼠标/键盘自动化 |
| **image-vision** | [cjyhjy/image-vision-skill](https://github.com/cjyhjy/image-vision-skill) | 图片内容分析 + OCR |
| **find-skill** | [cjyhjy/find-skill-skill](https://github.com/cjyhjy/find-skill-skill) | 自主方案搜索 |
| **gen-docx** | [cjyhjy/gen-docx-skill](https://github.com/cjyhjy/gen-docx-skill) | 中文排版文档生成 |

> 即使不安装任何其他 skill，Worker 也能独立完成纯代码任务。

### 安装方式

```bash
# 1. 复制到 Claude Code skills 目录
cp -r claude-code-worker-skill/SKILL.md ~/.claude/skills/worker/

# 2. 或者直接 clone
git clone https://github.com/cjyhjy/claude-code-worker-skill.git
cp claude-code-worker-skill/SKILL.md ~/.claude/skills/worker/
```

---

## 🚀 使用方式

### 直接指令

```
"帮我完成这个项目，自主执行，不需要问我"
"自主完成 XX 功能，遇到问题先搜索"
"把这个需求完整做出来，不用每一步都确认"
```

### /goal 快捷模式

```
/goal 实现用户注册功能，包含邮箱验证和密码强度校验
```

Worker 自动把 goal 内容当作 PROMPT.md，按四阶段流程执行。

---

## 🏗 设计哲学

### 最少打扰原则

```
能自己搞定的 → 不同用户
第三方服务/重大决策/3次失败 → 问用户
```

### 权限分级

```
读/写/搜索/命令执行 → 自动通过
rm / delete / 改 settings.json → 必须拦截确认
```

### 跨任务迭代

每次完成项目后反思 → 提炼 bug 模式 → 写入 memory → 下个任务自动避免

这不是模型变强了，是**记忆在成长**。

---

## 🔧 实际验证项目

此 worker 引擎已在以下项目中反复验证：

- **[AI Mobile Agent (Android)](https://github.com/cjyhjy/ai-mobile-agent-android)** — Kotlin + Jetpack Compose，LLM 驱动的手机自动化助手
- **[AI Mobile Agent (HarmonyOS)](https://github.com/cjyhjy/ai-mobile-agent-harmonyos)** — ArkTS + ArkUI，跨平台移植
- Spark 大数据实验（openEuler VM）
- 实验室设备管理系统（Python + openGauss）

---

## 📂 文件结构

```
claude-code-worker-skill/
├── SKILL.md          # Skill 定义（核心）
├── README.md         # 项目说明
└── LICENSE           # MIT License
```

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

*Built with ❤️ by [cjyhjy](https://github.com/cjyhjy)*
