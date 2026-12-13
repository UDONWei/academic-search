# academic-search · 中英文学术检索

用 Codex 查找中英文论文、核对引用、整理文献清单。给出研究问题后，`$academic-search` 会扩展中英文关键词，按相关性筛选论文，并标明哪些结论来自全文、哪些仅依据摘要。

## 能做什么

| 任务 | 处理方式 |
| --- | --- |
| 跨库检索 | 按主题组合中英文术语、缩写和同义词，记录检索日期、检索式、实际查过的来源和遗漏范围 |
| 核对题录 | 优先用 DOI 去重，缺少 DOI 时比对题名、作者和年份，关联预印本与正式发表版本 |
| 追踪引用 | 从一篇论文出发，查找它引用的研究和后来引用它的论文 |
| 获取全文 | 应要求下载开放或已获授权的 PDF，核对文件格式和题名或 DOI，列出未能获取的原因 |
| 整理结果 | 按需生成 Excel 文献清单、BibTeX 引文、研究方法对比表或综述 |

## 安装到 Codex

选择以下任一方式即可。

**在 Codex 对话中安装**

```text
请从 https://github.com/UDONWei/academic-search 安装仓库根目录的 academic-search 技能，供当前用户的所有 Codex 项目使用。
```

**使用 Git 手动安装**

在 PowerShell、Bash 或 Zsh 中运行以下命令。

```sh
git clone https://github.com/UDONWei/academic-search.git "$HOME/.codex/skills/academic-search"
```

如果自定义了 `CODEX_HOME`，请将目标目录改为 `$CODEX_HOME/skills/academic-search`。安装后新建 Codex 会话，输入 `$academic-search` 选择技能。若列表尚未更新，请重启 Codex。

## 使用示例

### 只查公开来源

> $academic-search 查找 2020—2025 年关于城市树荫对夏季步行热舒适度影响的中英文论文。仅用公开来源，优先选有现场测量的研究，最多列出 8 篇。给出题名、年份、研究地点、入选理由和原文链接。

### 只查中文数据库

> $academic-search 仅在知网和万方检索“公共图书馆延时开放”相关研究。分别列出两个库的检索式和命中数，合并去重后导出 Excel。无法访问的库请标为未检索。

### 从一篇论文追踪后续研究

> $academic-search 以我提供的 DOI 为起点，先核对题名和作者，再找 5 篇引用它并讨论网络结构的后续论文。说明每篇如何使用原文的方法或结论，区分全文证据和摘要信息。

### 获取全文并比较方法

> $academic-search 针对城市树荫与步行热舒适度的现场研究，只下载开放获取或当前账号有权下载的 PDF。按测量时段、遮阴条件和热舒适指标制作对比表，标出无法直接比较的数据，并导出 BibTeX。未取得全文的论文单独列出。

## 数据来源与访问权限

中文文献可从知网、万方、维普等平台查找。英文文献可通过 Google Scholar、arXiv 等发现，回到 ScienceDirect、SpringerLink、IEEE Xplore 或 ASME Digital Collection 核对出版记录，也可在 ResearchGate 寻找作者公开的版本。结果会区分**直接查库**与**通过其他索引找到**的记录。

本仓库包含 [技能说明](SKILL.md) 和 [界面配置](agents/openai.yaml)。检索需要 Codex 具备可用的联网搜索、浏览器或数据库工具。安装本技能不会同时安装其他检索技能，也不会授予数据库访问权限。

- **已有机构权限**时，可先在 Chrome 中经图书馆入口打开数据库并登录。若 Codex 能连接该浏览器，技能会优先复用相关标签页。单篇全文的下载权限以页面实际显示为准。
- **缺少登录或访问权限**时，技能会集中提醒一次，并继续检索其他允许的来源。如果指定只查某个库，会说明受限情况，保留可复用的检索式。
- **需要专用接口**时，可按需配置 `wfdata-search` 或 `ieee-xplore-api` 等辅助技能及相应密钥。网页检索不要求预先配置这些接口。请在网站上自行完成身份验证，勿在对话中粘贴密码、Cookie 或 API 密钥。

## 相关技能

- [report-iterate](https://github.com/UDONWei/report-iterate) 系统审阅、改稿和复审
- [reader-first-writing](https://github.com/UDONWei/reader-first-writing) 按目标读者组织文章和改写段落
- [academic-search](SKILL.md)（本技能） 检索中英文论文并核对题录
