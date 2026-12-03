# Gemini Desktop Deep Research

这个 Codex skill 使用 macOS 上的 Gemini 桌面应用运行 Deep Research。你可以给出调研想法、已有提示词，或指定一个已经开始的调研对话。Codex 会对齐研究问题、范围和交付物，整理提示词，检查 Gemini 生成的研究方案，再启动调研。

## 使用前准备

- 安装并登录 macOS 版 Gemini。此工作流通过桌面应用操作 Gemini。
- 使用能调用 Computer Use 并访问 macOS 原生应用的 Codex 会话。
- 确认你的 Gemini 账号可以使用 Deep Research。

## 安装到 Codex

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/lesliebiubiubiu/gemini-desktop-deep-research.git \
  ~/.agents/skills/gemini-desktop-deep-research
```

如果你已经安装了同名 skill，可以把仓库里的 [SKILL.md](SKILL.md) 复制到现有 skill 目录。安装后在新的 Codex 对话中调用。

## 使用示例

你可以把下面的请求粘贴到 Codex。

> 用 $gemini-desktop-deep-research 调研过去三年影响中国商业屋顶光伏投资回报的主要政策变化。优先使用官方文件和行业数据，列出来源，并标明证据不足的地方。启动后告诉我进度。

默认选择 **Carbon Medium**，并在确认 Gemini 已开始调研后交接。要让 Codex 等待报告并返回结果，可以在请求里加上“等调研完成，给我报告摘要和来源”。接续已有调研时，请提供可辨认的对话标题或已提交的提示词。

如果你只想先审阅提示词，可以要求“先给我可粘贴的提示词，等我确认后再提交”。

## 工作流

[SKILL.md](SKILL.md) 说明了如何核对方案、确认调研已启动，以及在 Computer Use 连接失败、双屏或多桌面场景下定位正确的窗口。
