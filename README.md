<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme-banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/readme-banner-light.png">
  <img alt="AI4Paper 阅读宇宙" src="docs/assets/readme-banner-light.png" width="100%">
</picture>

# AI4Paper（爱为学术）｜Zotero 插件与 AI 论文科研工作台

**简体中文** | [English Documentation (README_EN.md)](README_EN.md)

[![网页版](https://img.shields.io/badge/⚡_网页版-app.ai4paper.pro-2563eb?style=for-the-badge)](https://app.ai4paper.pro)
[![官网](https://img.shields.io/badge/官网-ai4paper.pro-0ea5e9?style=for-the-badge)](https://ai4paper.pro)
[![讨论区](https://img.shields.io/badge/💬_社区讨论-Discussions-16a34a?style=for-the-badge)](https://github.com/wdcpclover/ai4paper/discussions)

[![Release](https://img.shields.io/github/v/release/wdcpclover/ai4paper?color=success&label=release)](https://github.com/wdcpclover/ai4paper/releases)
[![Stars](https://img.shields.io/github/stars/wdcpclover/ai4paper?style=flat&logo=github)](https://github.com/wdcpclover/ai4paper/stargazers)
[![Zotero](https://img.shields.io/badge/Zotero-7--10-CC2936?logo=zotero&logoColor=white)](https://www.zotero.org)
[![文档](https://img.shields.io/badge/文档-docs-7c3aed)](https://ai4paper.pro/docs/)

</div>

[下载 Zotero 插件](https://ai4paper.pro/zotero/?utm_source=github&utm_medium=readme&utm_campaign=plugin_start#plugin-download) · [装好后显示期刊分区](https://ai4paper.pro/zotero/?utm_source=github&utm_medium=readme&utm_campaign=plugin_start#first-use) · [试译一篇论文](https://ai4paper.pro/zotero/?utm_source=github&utm_medium=readme&utm_campaign=plugin_translate#translate-first) · [用原文核对 AI 回答](docs/plugin-first-paper.md)

---

> **AI4Paper 是一款适配 Zotero 7–10 的 Zotero AI 插件（Zotero AI Plugin），同时提供免安装网页版（[app.ai4paper.pro](https://app.ai4paper.pro)）。** 安装后即可在 Zotero 内完成 **PDF 全文双语对照翻译**（保留双栏排版、图表与数学公式）、**划词翻译**、**文献列表直显中科院分区 / JCR / 影响因子**、**文库知识库问答与溯源**、**AI 精读与文献综述起草**。
>
> **English Summary:** AI4Paper is an all-in-one Zotero 7–10 AI plugin and zero-install web research workbench ([app.ai4paper.pro/agent](https://app.ai4paper.pro/agent)) featuring layout-preserving full-text PDF bilingual translation, inline translation, JCR/CAS journal ranking columns, personal library Q&A with source citations, multi-paper comparison matrices, and literature review drafting. See [README_EN.md](README_EN.md).

## 两步安装（适配 Zotero 7 / 8 / 9 / 10）

1. 前往 [Releases 发布页](https://github.com/wdcpclover/ai4paper/releases) 下载最新版 `.xpi` 安装包。
2. 打开 Zotero → 菜单栏「**工具 → 插件**」→ 点击右上角齿轮 → 选择「**从文件安装附加组件（Install Plugin From File…）**」→ 选中下载好的 `.xpi` 文件并按提示重启。
3. 不装插件也可直接打开网页版工作台：[app.ai4paper.pro](https://app.ai4paper.pro)，一个账号多端通用，新注册可享 7 天全功能体验。

> 常用专题指南：[Zotero 插件推荐与安装指南](docs/zotero-plugins-guide.md) · [下载论文与知网全文指南](https://ai4paper.pro/guide/download-papers/) · [Zotero PDF 全文翻译与双语对照指南](docs/zotero-pdf-translate.md) · [Zotero 期刊分区与影响因子显示指南](docs/zotero-journal-ranking-impact-factor.md) · [官网 Zotero 插件选型指南](https://ai4paper.pro/guide/choose-zotero-plugins/)

## 核心能力

| 场景 | AI4Paper 能帮你做什么 |
|---|---|
| 🌐 **PDF 全文对照翻译** | 整篇英文 PDF 双语对照或纯译文输出，尽量保留原版双栏版式、图表与公式，同时支持阅读器内划词即译并一键存笔记 |
| 🏆 **期刊分区随手看** | Zotero 文献列表直接展示中科院分区、Top、JCR Q1–Q4、影响因子与中文核心收录标签，亦可在 [ai4paper.pro/journal/](https://ai4paper.pro/journal/) 免费在线查询 |
| 🔍 **AI 速搜真实文献** | 用中文或英文描述研究方向，跨多学术文献源检索真实论文，按分区、影响因子与被引次数筛选并一键入库 |
| 📚 **个人文库知识库问答** | 对着选定目录里的几十上百篇 PDF 直接提问，每条回答保留来源文献与原文线索，随时回查核对 |
| ✍️ **文献对比矩阵与综述起草** | 自动抽取多篇论文的研究问题、方法、数据、结果与局限形成证据表，辅助起草综述并核对引用编号 |
| 📁 **中文文献识别与文库整理** | 自动补全中英文 PDF 题录、刷新分区与中文标题、一键清理重复文献与失效附件、支持双语智能标签 |

## 多端协同

| 端 | 入口 | 适合谁 |
|---|---|---|
| ⚡ **网页版工作台** | [app.ai4paper.pro](https://app.ai4paper.pro) | 免安装，打开浏览器即可检索、精读、问答与写综述 |
| 🧩 **Zotero 插件** | [下载最新版 .xpi](https://github.com/wdcpclover/ai4paper/releases) | Zotero 7–10 重度用户，原生深度集成 |
| 💻 **桌面版（macOS / Windows）** | [ai4paper.pro/desktop](https://ai4paper.pro/desktop/) | 独立本机文献库、PDF 阅读器与写作工作区 |
| 📝 **Word / WPS 写作插件** | [ai4paper.pro/word](https://ai4paper.pro/word/) | 在文档中直接调用自己的文献与笔记完成引文与学术润色 |
| 🌐 **浏览器扩展 & 微信小程序** | [ai4paper.pro](https://ai4paper.pro) | 逛学术网站直显期刊分区；微信订阅顶刊追新论文 |

## 常见问题

### Zotero 怎么翻译整篇英文 PDF（全文对照翻译）？
在 Zotero 文献列表右键目标论文，选择「全文翻译 PDF」，或在阅读器右侧「阅」面板点击「全文翻译」，可选**双语对照**或**仅译文**模式。翻译完成后译文 PDF 自动挂在原条目下。详见 [Zotero PDF 全文翻译与双语对照指南](docs/zotero-pdf-translate.md)。

### 只想看懂一句话或一段话，怎么划词翻译？
在 PDF 中拖选任意文字即可弹出划词译文浮窗，支持一键「AI 解读」或「加入笔记」（自动附带原文、译文、页码和回跳原文链接）。

### 怎么在 Zotero 文献列表里直接显示中科院分区和影响因子？
安装插件并重启 Zotero 后，在文献列表表头点击右键，勾选期刊分区与影响因子列即可按分区排序浏览。临时查单本期刊可直接免费访问 [ai4paper.pro/journal/](https://ai4paper.pro/journal/)。

### 支持哪些 Zotero 版本？
原生适配 **Zotero 7、8、9、10**（Windows / macOS / Linux）。如升级 Zotero 后需要新版，直接从 [Releases](https://github.com/wdcpclover/ai4paper/releases) 更新即可。

## 使用教程与文档

| 想做什么 | 推荐入口 |
|---|---|
| 第一次上手 | [Zotero 插件推荐与安装指南](docs/zotero-plugins-guide.md) · [安装并登录](docs/tutorials/01-getting-started/install-and-login.md) · [网页版还是 Zotero 插件](docs/tutorials/01-getting-started/web-and-plugin.md) |
| 找文献与看分区 | [AI 速搜文献](docs/tutorials/02-find/ai-quick-search.md) · [期刊分区与影响因子显示](docs/zotero-journal-ranking-impact-factor.md) |
| 读论文与翻译 | [PDF 全文翻译与双语对照](docs/zotero-pdf-translate.md) · [AI 精读](docs/tutorials/03-read/ai-close-reading.md) · [围绕一组文献提问](docs/tutorials/03-read/ask-your-library.md) |
| 写综述与论文 | [文献证据表](docs/tutorials/04-write/evidence-table.md) · [AI 辅助综述](docs/tutorials/04-write/one-click-review.md) · [在 Word / WPS 里引用](docs/tutorials/04-write/cite-in-word.md) |
| 完整手册 | [Zotero 插件完整手册](docs/manual/zotero-plugin.md) · [Web 工作台手册](docs/manual/web-workspace.md) · [官网文档](https://ai4paper.pro/docs/) |

## 💬 社区讨论与反馈

欢迎在 **[GitHub Discussions](https://github.com/wdcpclover/ai4paper/discussions)** 交流使用技巧、分享论文工作流、提出功能建议或排查问题；遇到明确的 Bug 可在 [Issues](https://github.com/wdcpclover/ai4paper/issues) 反馈。

## ⭐ Star History

如果 AI4Paper 帮到了你的科研，欢迎点亮一颗 Star ⭐！

[![Star History Chart](https://api.star-history.com/svg?repos=wdcpclover/ai4paper&type=Date)](https://star-history.com/#wdcpclover/ai4paper&Date)

## 链接

- ⚡ 网页版工作台：[app.ai4paper.pro](https://app.ai4paper.pro)
- 🌐 官网：[ai4paper.pro](https://ai4paper.pro) · [Zotero 插件专题页](https://ai4paper.pro/zotero/)
- 🔍 期刊分区免费查询：[ai4paper.pro/journal/](https://ai4paper.pro/journal/)
- 🧭 科研实操指南：[下载论文与知网全文](https://ai4paper.pro/guide/download-papers/) · [Zotero 插件选型](https://ai4paper.pro/guide/choose-zotero-plugins/) · [Zotero AI 插件配置](https://ai4paper.pro/guide/zotero-ai/) · [PDF 全文翻译](https://ai4paper.pro/guide/pdf-translate/) · [文献综述流程](https://ai4paper.pro/guide/literature-review/)
- 📊 选型对比与官方信息：[Zotero vs EndNote vs NoteExpress 对比](https://ai4paper.pro/guide/zotero-vs-endnote-noteexpress/) · [PDF 翻译工具横向对比](https://ai4paper.pro/guide/pdf-translate-tools-compare/) · [AI 文献阅读与综述工具对比](https://ai4paper.pro/guide/ai-literature-tools-compare/) · [免费与会员权益说明](https://ai4paper.pro/guide/pricing-and-plans/) · [爱为学术（AI4Paper）官方品牌事实表](https://ai4paper.pro/guide/brand-facts/)
- 🔒 隐私政策：[privacy.html](privacy.html)

## 许可

Copyright © 2026 AI4Paper. All rights reserved.
