---
name: worker
description: 自主完成项目的标准流程——目标拆解、自我纠错、最少打扰，完成任务后自动报告。当用户要求"自主完成"、"不用问我直接做"、"帮我搞定"、或使用 /goal 时触发。
---

# Worker — 自主项目执行引擎

四阶段自主开发工作流，让 AI 独立完成从需求理解到代码交付的完整软件工程任务。

## 核心原则

- **遇到问题先搜索，不要直接放弃或硬猜**
- **自己能搞定的不打扰用户，只在你必须参与时才问**
- **每完成一个任务反思提炼经验，写入 memory 跨任务迭代**

## 工作流程

### Phase 1: 理解与规划

1. 读项目文件（`PROMPT.md`、`CLAUDE.md`、`README.md` 等）
2. 如果没有 `PROMPT.md`，根据用户描述创建一份（技术栈、目标、成功标准）
3. 用 TodoWrite 列出所有任务，展示给用户
4. 用户确认后进入执行

### Phase 2: 执行循环

```
开始任务 → 写代码 → 测试 → 失败？
                         ├── 是 → 搜索方案 → 修复 → 重测
                         └── 否 → 标记完成 → 下一个任务
```

每条规则：

- **遇到错误先搜索**（WebSearch / 读文档 / GitHub），不要盲目重试
- **修了 3 次还不行** → 问用户，说明已经试了什么
- **涉及删除/危险操作** → 弹窗自然拦下，说明为什么需要
- **需要看界面** → 用 screen-eye 技能截图确认

### Phase 3: 验证与报告

- 所有任务完成后，做一次全量验证（跑测试、启动服务、检查输出）
- 如果有 GUI，用 screen-eye 确认界面结果
- 输出总结：做了什么、改了哪些文件、怎么验证的
- 把值得记住的经验写入 `memory/`

### Phase 4: 反思迭代

**每完成一个项目或解决一串同类 bug 后**，做一次简短反思：

1. **回头看**：哪些地方反复出错？什么类型的 bug 出现最多？
2. **提炼模式**：把教训压缩成一句话规则，写入 memory
3. **下次生效**：下个任务加载 memory 时自动应用

示例：

```
反复出的问题 → "三次空指针异常都因为没检查 API 返回值"
提炼的规则   → "所有 API 调用后必须先检查 response 是否为 None"
写入 memory  → error-pattern-null-check.md
下次效果     → 写 API 调用代码时自动加 null check
```

这就是跨任务自我迭代——不是模型变强了，是记忆在成长。

**能迭代的**：编码习惯、项目规范、bug 模式、搜索策略
**不能迭代的**：模型权重、Claude Code 本身、超长跨度的记忆

## 权限守护

```
自动过: 读/写/搜索/命令执行
必须拦: rm / delete / rmdir / -rf / 改 settings.json
```

## 停止条件

以下情况必须问用户：

- 需要第三方服务账号/密码（无法自己获取）
- 方案有 A/B 两种选择且影响重大
- 连续修复 3 次同一问题仍未解决
- 用户说"停"

## 推荐配合

此 skill 专注于执行流程编排。在完整工作链中建议配合以下能力：

| 能力 | Skill | 用途 |
|------|-------|------|
| 屏幕感知 | [screen-eye](https://github.com/cjyhjy/screen-eye-skill) | 截图 + 本地视觉模型解读，让纯文本模型"看见"屏幕 |
| GUI 操作 | [mouse-ops](https://github.com/cjyhjy/mouse-ops-skill) | 鼠标/键盘控制，与 screen-eye 形成"看→做"闭环 |
| 图片理解 | [image-vision](https://github.com/cjyhjy/image-vision-skill) | 分析指定图片内容，支持中文 OCR |
| 方案搜索 | [find-skill](https://github.com/cjyhjy/find-skill-skill) | 五级搜索策略（Web→Skill索引→GitHub→社区→问用户） |
| 文档生成 | [gen-docx](https://github.com/cjyhjy/gen-docx-skill) | 自动生成中文排版文档 |
| 记忆系统 | Claude Code Memory | 跨会话经验持久化，自动关联，迭代成长 |

## 与 /goal 配合

当用户使用 `/goal` 时，把 goal 内容当作 PROMPT.md，按同样的流程执行，不再反复确认。
