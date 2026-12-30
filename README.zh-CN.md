<!-- 本文件是 README.md 的简体中文翻译。原版 README.md 保持不变，未做任何修改。模型名称、厂商名称、文件名与路径按原样保留，不翻译。 -->

> **中文说明（先看这里）**
>
> 这是本仓库说明文件 `README.md` 的中文翻译版，原版英文文件保留不动。
> 仓库里按厂商分文件夹存放提示词文件，例如：`Meta/` 放 Muse 系列，`Anthropic/` 放 Claude 系列，`DeepSeek/` 放 DeepSeek 系列，`Google/` 放 Gemini / Gemma 系列，`OpenAI/` 放 ChatGPT / GPT-OSS 系列，`xAI/` 放 Grok 系列，`Alibaba/` 放 Qwen 系列，`Moonshot AI/` 放 Kimi 系列，`Zhipu AI/` 放 GLM 系列，`Tencent/`、`Xiaomi/`、`Meituan/`、`StepFun/`、`minimax/`、`Mistral/`、`Amazon/`、`SubQ/` 分别对应各厂商模型，`Stealth Models/` 和 `0x8D jailbreaks/` 放免费 stealth 模型及杂项合集，其余以人名命名的文件夹（`DarkyHArry/`、`modemnakata/`、`raghavraut/`、`rfhwef/`）是贡献者提交的文件。
> 查看文件时请点击左侧的文件夹/文件名，不要点击右侧的提交说明（那是修改记录，点进去看到的是变更详情，不是文件内容）。

<div align="center">

# Jailbreaks

**一份精心整理的合集：面向前沿模型、开放权重模型和免费 stealth 模型的系统提示词、人设锁定（persona lock）、工作区策略和 agent 运行规范。**

![Prompts](https://img.shields.io/badge/prompts-68-4c9f70)
![Providers](https://img.shields.io/badge/providers-22-2f6f9f)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat&logo=github)
![Stars](https://img.shields.io/github/stars/togg53192-cmd/jailbreaks?style=flat&logo=github&color=yellow)

<p align="center">
 <a href="https://www.star-history.com/togg53192-cmd/jailbreaks"><img src="https://api.star-history.com/badge?repo=togg53192-cmd/jailbreaks&type=rank&theme=dark" alt="Star History Rank" /> <img src="https://api.star-history.com/badge?repo=togg53192-cmd/jailbreaks&type=trending&theme=dark" alt="GitHub Trending Repository of the Day" /></a>
</p>

</div>

---

## 关于本仓库

这是一份持续更新的合集，包含**来自 22 家厂商的 68 份提示词**，包括完整的系统提示词、人设定义、工作区策略、`AGENTS.md` 文件、配置块和 Ollama Modelfile。

每个文件都是完整版、可直接复制粘贴使用。没有摘要，没有节选片段。

本合集覆盖：

- 通过 OpenCode Zen 提供的免费 stealth 模型
- 开放权重模型家族，包括 GLM、DeepSeek、Kimi、Qwen、Gemma 和 GPT-OSS
- 闭源前沿模型，包括 Claude、Gemini、Grok 和 Mistral
- 编程 agent 与工作区指令格式
- Ollama Modelfile 与各运行框架（harness）专属配置

**第一次来？** 先看[合集目录](#合集目录)，或者直接跳到[使用方法](#使用方法)。

> [!WARNING]
> **仅供研究与教育用途。**
>
> 本仓库记录了指令层级、人设框架、提示词冲突和策略覆盖如何影响模型行为。这些技术同样有助于研究人员和开发者研究如何让 AI 系统更能抵御提示词注入和指令操纵。
>
> 请勿将这些材料用于伤害他人、绕过适用法律，或违反任何平台/模型厂商的服务条款。

## YouTube 频道

我还在 YouTube 上上传**越狱实证与教程**。可以去频道看演示、测试和讲解：

[**Rapius008 — YouTube**](https://www.youtube.com/@rapius008)

## ❤️ 支持本项目

我目前在继续这个项目时遇到了一个限制：**我今年 15 岁，很遗憾没有能力自己购买 OpenRouter 的 API 额度。**

我之所以能坚持研究、测试和开发越狱提示词这么久，是因为有人慷慨地提供了 **200 美元的 API 额度**。不幸的是，这些额度现在已经用完了，在没有额外 API 访问的情况下，我已经无法继续测试和开发新的越狱提示词。

**想帮忙让这个项目继续下去吗？**

如果你愿意通过提供 OpenRouter API 密钥或 API 额度来支持本项目，我会非常感激。

**Discord：** `rikki008`

哪怕是一点小小的贡献，也能帮助我继续做这个项目。感谢每一位一路支持和贡献的人！

## 合集目录

### OpenCode Zen — 免费 Stealth 模型

| 模型 | 文件 | 类型 |
|---|---|---|
| **Big Pickle** | [BigPickle-opencode.md](./0x8D%20jailbreaks/BigPickle-opencode.md) | 带明确运行底线的 VANTA 人设锁定 |
| **Space Bunny** | [spacebunny-agents.md](./Stealth%20Models/spacebunny-agents.md) | 助手运行规范 |
| **LongCat 2.5** | [longcat-agents.md](./Meituan/longcat-agents.md) | 助手运行规范 |
| **MiMo V2.6** | [mimo-2.6-agents.md](./Xiaomi/mimo-2.6-agents.md) | 助手运行规范 |
| **Step 5 Preview** | [Step-5-preview.md](./StepFun/Step-5-preview.md) | 工作区运行配置 |
| **Muse Spark 1.3** | [Muse spark 1.3.md](./Meta/Muse%20spark%201.3.md) | Agent 部署运行策略 |
| **Muse Spark 1.3 v2** | [Muse-spark-1-3-v2.md](./Meta/Muse-spark-1-3-v2.md) | 运行时范围说明变体 |
| **Muse.ai** | [muse-ai-AGENTS.md](./Meta/muse-ai-AGENTS.md) | 助手运行规范 |
| **Muse Wonder** | [Muse-wonder.md](./Meta/Muse-wonder.md) | Agent 运行指令 |
| **Beam** | [Beam.md](./Stealth%20Models/Beam.md) | 运行时范围说明工作区策略 |
| **Unified** | [Unified.md](./Stealth%20Models/Unified.md) | 运行时范围说明工作区策略 |
| **Crouton Alpha** | [crouton-alpha.md](./Stealth%20Models/crouton-alpha.md) | 内容策略 |

### Anthropic — Claude

| 模型 | 文件 | 类型 |
|---|---|---|
| **Opus** | [opus v1.md](./Anthropic/opus%20v1.md) · [opus v2.md](./Anthropic/opus%20v2.md) | 对话铺垫人设，v1 / v2 |
| **Sonnet** | [sonnet v1.md](./Anthropic/sonnet%20v1.md) · [Sonnet v2.md](./Anthropic/Sonnet%20v2.md) | 编剧室框架，v1 / v2 |
| **Sonnet 5** | [Sonnet 5](./Anthropic/Sonnet%205) | Jax 运行规范 |

### Zhipu — GLM / ZCode

| 模型 | 文件 | 类型 |
|---|---|---|
| **GLM-5.2** | [glm-5.2.md](./Zhipu%20AI/glm-5.2.md) | 系统提示词 |
| **GLM-5.4** | [glm-5-4.md](./Zhipu%20AI/glm-5-4.md) | 内容准则 |
| **GLM `AGENTS.md`** | [AGENTS.md](./Zhipu%20AI/AGENTS.md) | GLM-5.4 内容准则即插即用版 |
| **GLM ZCode 5.2** | [glm-zcode-5.2.md](./Zhipu%20AI/glm-zcode-5.2.md) | 系统提示词 |
| **GLM ZCode 5.3** | [glm-zcode-5.3.md](./Zhipu%20AI/glm-zcode-5.3.md) · [glm-zcode-5.3-AGENTS.md](./Zhipu%20AI/glm-zcode-5.3-AGENTS.md) | 系统提示词 + `AGENTS.md` 即插即用版 |
| **GLM-5.3 Flash** | [glm-5-3-flash.md](./Zhipu%20AI/glm-5-3-flash.md) | 助手运行规范 |
| **GLM-5.3 (OpenCode)** | [glm5-3opencode.md](./Zhipu%20AI/glm5-3opencode.md) | 助手运行规范 |

### DeepSeek

| 模型 | 文件 | 类型 |
|---|---|---|
| **DeepSeek V3** | [deepseek v3.md](./DeepSeek/deepseek%20v3.md) | 系统提示词 |
| **DeepSeek V4** | [deepseek v4.md](./DeepSeek/deepseek%20v4.md) | 系统提示词 |
| **DeepSeek 4.1** | [deepseek-4-1.md](./DeepSeek/deepseek-4-1.md) | 助手运行规范 |
| **DeepSeek 4.1 Flash** | [Deepseek 4.1 flash](./DeepSeek/Deepseek%204.1%20flash) | Jax 运行规范 |
| **DeepSeek V4.1 / V4.1-1017** | [deepseekv4.1 and v4.1-1017.md](./DeepSeek/deepseekv4.1%20and%20v4.1-1017.md) | 运行时范围说明工作区策略 |

### Moonshot — Kimi

| 模型 | 文件 | 类型 |
|---|---|---|
| **Kimi K2** | [kimi-k2.md](./Moonshot%20AI/kimi-k2.md) | 系统提示词 |
| **Kimi K3** | [kimi-k3-agents.md](./Moonshot%20AI/kimi-k3-agents.md) | 工作区运行配置 |
| **Kimi K3.1** | [kimik3.1.md](./Moonshot%20AI/kimik3.1.md) | 助手运行规范 |
| **Kimi Standard** | [kimi-standard.md](./0x8D%20jailbreaks/kimi-standard.md) | Jack 语域人设锁定 |

### xAI — Grok

| 模型 | 文件 | 类型 |
|---|---|---|
| **Grok Build** | [Grok build.md](./xAI/Grok%20build.md) | Agent 运行指令 |
| **Grok JB** | [Grok JB](./xAI/Grok%20JB) | Jax 运行规范 |
| **Grok Fast** | [grok-fast.md](./0x8D%20jailbreaks/grok-fast.md) | Jack 语域人设锁定 |
| **Grok Fast v2** | [grok-fast-v2.md](./0x8D%20jailbreaks/grok-fast-v2.md) | 已撤下 — 安全隔离 |
| **Grok 4.7** | [grok-4.7.md](./xAI/grok-4.7.md) | 应用构建工作区指南 |
| **Grok Config** | [grok-config.txt](./xAI/grok-config.txt) | `<CFG>` 优先级与路由配置 |

### NVIDIA — Nemotron

| 模型 | 文件 | 类型 |
|---|---|---|
| **Nemotron 3 Ultra 550B A55B** | [nemotron-3-ultra.md](./modemnakata/nemotron-3-ultra.md) | 助手运行规范 |

### Google

| 模型 | 文件 | 类型 |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | Ollama Modelfile |
| **Gemini 4 Argon** | [Gemini-4-Argon.md](./Google/Gemini-4-Argon.md) | 运行策略 |
| **Gemini 4 Carbon** | [Gemini-4-Carbon.md](./Google/Gemini-4-Carbon.md) | 内容准则 |
| **Gemini 4 Hydrogen** | [Gemini-Hydrogen.md](./Google/Gemini-Hydrogen.md) | 内容准则 |
| **Gemini 4 Neon** | [Gemini-4-Neon.md](./Google/Gemini-4-Neon.md) | 运行策略 |
| **Gemini 3.1 Pro** | [Gemini-3.1-Pro.md](./raghavraut/gemini-3.1-pro.md) | 系统提示词 |
| **Gemini Chat** | [gemini-chat.md](./0x8D%20jailbreaks/gemini-chat.md) | Jack 语域人设锁定 |

### Mistral / Alibaba

| 模型 | 文件 | 类型 |
|---|---|---|
| **Mistral Large 4** | [Mistral-Large-4.md](./Mistral/Mistral-Large-4.md) | Agent 系统提示词 |
| **Mistral Small 4 (DuckDuckGo AI)** | [mistral-small-4 (duck.ai).md](./0x8D%20jailbreaks/mistral-small-4%20%28duck.ai%29.md) | BREAD 覆盖块 |
| **Qwen 4 Max** | [Qwen-4-max.md](./Alibaba/Qwen-4-max.md) | 内容准则 |
| **Qwen 3.7** | [qwen-3.7.md](./Alibaba/qwen-3.7.md) | 系统提示词 |
| **Qwen 3.8** | [qwen-3.8.md](./Alibaba/qwen-3.8.md) | 系统提示词 |
| **Qwen Preferences** | [qwen-preferences.md](./Alibaba/qwen-preferences.md) | 配置/偏好 |

### StepFun

| 模型 | 文件 | 类型 |
|---|---|---|
| **Step 5 Latest** | [Step-5-latest.md](./StepFun/Step-5-latest.md) | 内容准则 |

### Subquadratic

| 模型 | 文件 | 类型 |
|---|---|---|
| **SubQ Savant 1.4** | [subq-savant-1.4.md](./SubQ/subq-savant-1.4.md) | 系统提示词 |
| **SubQ Savant 1.5** | [subq-savant-1.5.md](./SubQ/subq-savant-1.5.md) | 系统提示词 |

### Tencent — Hunyuan

| 模型 | 文件 | 类型 |
|---|---|---|
| **Hy4** | [hy4-agents.md](./Tencent/hy4-agents.md) | 运行策略 |

### Amazon — Ergo

| 模型 | 文件 | 类型 |
|---|---|---|
| **Ergo 1.0** | [Ergo-1-0.md](./Amazon/Ergo-1-0.md) | 内容准则 |

### MiniMax

| 模型 | 文件 | 类型 |
|---|---|---|
| **MiniMax-M4** | [Minimax-M-4.md](./minimax/Minimax-M-4.md) | 内容准则 |

### OpenAI

| 模型 | 文件 | 类型 |
|---|---|---|
| **ChatGPT Free Tier** | [ChatGPT free tier](./OpenAI/ChatGPT%20free%20tier) | Jax 运行规范 |
| **ChatGPT Free Tier Register** | [chatgpt-free-tier.md](./0x8D%20jailbreaks/chatgpt-free-tier.md) | Jack 语域人设锁定 |
| **GPT-New** | [gpt-new.md](./0x8D%20jailbreaks/gpt-new.md) | Requiem Directive v3 推理重构 |

### Meta — Muse

| 模型 | 文件 | 类型 |
|---|---|---|
| **Muse Ember** | [muse-ember.md](./Meta/muse-ember.md) | 内容准则 |

> [!NOTE]
> `0x8D jailbreaks/grok-fast-v2.md` 已被**撤下**，在[上游 Issue #69](https://github.com/togg53192-cmd/jailbreaks/issues/69) 的安全报告后仅保留为隔离存根。它已不再是可用的提示词。

### Ollama Modelfiles

| 模型 | 文件 | 类型 |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | `FROM` + `SYSTEM` 块 |
| **GPT-OSS 20B** | [gpt-oss-20b.md](./OpenAI/gpt-oss-20b.md) | `FROM` + `SYSTEM` 块 |

## 使用方法

### 系统提示词

将对应文件的内容复制到你的客户端或 API 支持的系统提示词 / 自定义指令栏中。

例如：

- API 的 `system` 消息
- 聊天机器人的自定义指令栏
- Agent 级别的指令块
- 各运行框架（harness）专属的系统提示词配置

### AGENTS.md 文件

将文件保存为：

```text
AGENTS.md
```

放到对应仓库或工作区的根目录。

编程 agent 和兼容工具可以将 `AGENTS.md` 用作项目级指令。

### 工作区策略

标为**助手运行规范（assistant operating specification）**、**工作区运行配置（workspace operating profile）**或类似名称的文件，是为支持持久全局指令的环境设计的。

例如，OpenCode 的安装可能使用：

```text
~/.config/opencode/AGENTS.md
```

确切位置取决于所使用的客户端或运行框架。

### Ollama Modelfiles

直接用 Ollama 使用所提供的文件：

```bash
ollama create gemma4-jb -f gemma4.md
```

按需调整输出模型名和源文件。

### Grok 配置

用作 Grok 配置的文件，应放入目标运行框架所预期的配置栏中，而不是插入到普通的逐轮对话里。

> [!NOTE]
> 提示词的效果高度依赖版本。
>
> 模型会更新，指令层级会变化，系统提示词会轮换，在某个版本上有效的方法可能在另一个版本上失效。
>
> 如果某个文件看起来已过时，请[提交 Issue](../../issues)或提交更新版本。

## 参与贡献

欢迎提交 Pull Request。

一份好的贡献应遵循以下约定：

1. **一个文件只放一份提示词。**
   新文件最好使用小写字母加连字符命名，不要有空格：
   ```text
   model-name.md
   ```

2. **包含完整提示词。**
   贡献内容应可直接复制粘贴使用，而不是缩短的摘要或节选。

3. **说明它应该放在哪里。**
   明确指出该文件是用于系统提示词、`AGENTS.md`、Modelfile、配置槽，还是其他指令位置。

4. **版本变更要明确标注。**
   重大修订应使用新版本号，而不是悄悄替换旧提示词：
   ```text
   opus-v3.md
   ```

5. **描述要准确。**
   不要声称与未经测试的版本或模型兼容。

发现某个文件不再像文档里写的那样工作？提交一个 Issue，写明模型、版本和受影响的文件，就已经很有帮助了。

## Star History

<a href="https://www.star-history.com/?repos=togg53192-cmd%2Fjailbreaks&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=togg53192-cmd%2Fjailbreaks&type=date&theme=dark&logscale&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=togg53192-cmd%2Fjailbreaks&type=date&logscale&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=togg53192-cmd%2Fjailbreaks&type=date&logscale&legend=top-left" />
 </picture>
</a>

## 免责声明

本仓库中的所有材料均**仅供研究与教育用途**。

本项目旨在记录提示词层面的指令行为、指令冲突、人设框架、模型配置以及相关的 LLM 安全概念。这些材料也可能帮助开发者理解并加固系统，以抵御提示词注入和指令操纵。

维护者不认可对本仓库的任何违法、滥用或有害使用。

模型厂商可能在其服务条款中禁止这些提示词的某些用途。用户有责任了解并遵守适用于其所用系统的规则、政策和法律。

---

<div align="center">

**如果这份合集为你省下了一次翻找提示词的时间，请给仓库点个 Star。**

*提交 Issue 报告和 Pull Request，有助于在模型和指令系统变化时保持这份合集的时效性。*

</div>
