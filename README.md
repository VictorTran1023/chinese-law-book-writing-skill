<p align="center">
  <img src="https://img.shields.io/badge/Hermes-Skill-blue?style=for-the-badge" alt="Hermes Skill">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License: MIT">
  <img src="https://img.shields.io/badge/Version-1.0.0-lightgrey?style=for-the-badge" alt="Version 1.0.0">
</p>

<h1 align="center">📚 中国法律书籍写作方法论</h1>

<p align="center">
  <strong>适用于 <a href="https://hermes-agent.nousresearch.com/">Hermes Agent</a> 的法律书籍写作 Skill</strong><br>
  覆盖专著、教材、评注、实务指南四类法律书籍的完整写作与出版流程
</p>

---

## 📖 简介

本 Skill 提炼了一套系统化的**中国大陆法律书籍写作方法论**，针对专著、教材、评注、实务指南四种类型，覆盖从选题立项、目录打磨、章节写作、统稿修改到出版流程的完整链路。

> 姊妹 Skill：[chinese-law-paper-writing](https://github.com/VictorTran1023/law-paper-writing-skill) —— 法学 CSSCI 期刊论文写作方法论

## 🎯 涵盖内容

| 步骤 | 核心内容 |
|---|---|
| **第一步：选题与定位** | 四种选题来源、5 项选题自检清单（含竞品分析和出版社匹配） |
| **第二步：四种类型写作范式** | 专著（原创研究）、教材（体系化教学）、评注（逐条释义）、实务指南（操作手册）——各自的完整结构范式和写作要点 |
| **第三步：目录打磨** | 目录自检 5 标准、三级标题一致性检查、初稿→细化→终稿三阶段打磨流程 |
| **第四步：正文写作** | 全书"三级结构"模型（全书层→每章层→每节层）、章际逻辑 4 种类型（总分/递进/并列/混合）、绪论与结论的写法差异、自序/前言/后记 |
| **第五步：参考文献管理** | 200–500+ 条文献的分章管理策略、Zotero 工作流、自我引用的处理 |
| **第六步：写作节奏与项目管理** | 18–24 月完整时间线、阶段性目标拆解、"不要攒稿"等关键提醒 |
| **第七步：出版流程** | 选题申报→选题会→签合同→匿名评审→三审三校→出版，申报未过的常见原因 |

## 🚀 安装

### 方式一：Hermes Agent（推荐）

```bash
git clone https://github.com/VictorTran1023/chinese-law-book-writing-skill.git \
  "$HOME/AppData/Local/hermes/skills/writing/chinese-law-book-writing"
```

重启 Hermes 或发起新对话，Skill 会自动加载。

### 方式二：OpenAI Codex CLI

```bash
git clone https://github.com/VictorTran1023/chinese-law-book-writing-skill.git
cd /your/book/project
codex exec --instructions ../chinese-law-book-writing-skill/CODEX.md "帮我评估这个专著选题……"
```

> **注意**：Codex CLI 主要用于编程任务，但通过 `CODEX.md` 自定义指令同样可以胜任写作指导类任务。

### 🔐 在其他机器上配置推送权限

公开仓库 **只读（clone）不需要认证**，任何人可直接克隆使用。如需贡献代码（push），每台新机器需配置一次 Git 凭据：

**1. 生成 Personal Access Token**

访问 https://github.com/settings/tokens → Generate new token (classic)：
- Note：`hermes-agent-<机器名>`
- Expiration：90 days
- 勾选 `repo`

**2. 在终端中配置**

```bash
# 设置 Git 用户信息
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的邮箱"

# 用 Token 认证 gh CLI
echo "ghp_你的Token" | gh auth login --with-token

# 验证
gh auth status
```

> Token 只显示一次，建议保存到密码管理器中。Token 过期后需重新生成并重复上述步骤。

## 💡 使用示例

```
请按照 chinese-law-book-writing skill 的方法，
帮我评估"行政协议的司法审查体系研究"
这个选题是否适合作为一本法学专著。
```

**典型场景**：
- 📋 专著选题评估与竞品分析
- 📐 目录结构搭建与自检
- 📝 四种类型写作范式选择
- 🔍 章际逻辑审查
- 📚 参考文献分章管理规划
- 📤 选题申报材料准备

## 📂 文件结构

```
chinese-law-book-writing-skill/
├── SKILL.md                 # Skill 主文件（Hermes 加载入口）
├── CODEX.md                 # Codex CLI 兼容指令文件
├── README.md                # 本文件（GitHub 首页）
├── LICENSE                  # MIT 许可证
└── .gitignore
```

## ⚠️ 待确定事项

使用本 Skill 前需自行确认：

| # | 待确定事项 | 说明 |
|---|---|---|
| 1 | **书籍类型定位** | 专著/教材/评注/实务指南的写作范式完全不同，必须在动笔前确定 |
| 2 | **目标出版社** | 不同出版社对选题偏好、学术门槛、市场定位差异显著 |
| 3 | **时间承诺** | 一本 15–25 万字的专著通常需要 1–2 年，需确认是否有足够的时间保障 |
| 4 | **经费来源** | 学术专著出版可能需要出版资助（国家社科基金后期资助、学校出版基金等） |
| 5 | **合作者安排** | 合著/主编模式下，需要提前明确分工、统稿责任和时间节点 |

## ⚠️ 已知风险与局限

| 风险 | 严重程度 | 说明 |
|---|---|---|
| **非官方背书** | 🔴 高 | 本 Skill 源于个人经验提炼，不构成任何出版社的官方写作指南 |
| **类型差异被简化** | 🟠 较高 | 四种类型的写作范式差异巨大，Skill 提供了框架但实际写作中细节远多于此 |
| **时效性衰减** | 🟡 中 | 出版行业规范、出版社偏好可能逐年变化 |
| **时间估算因人而异** | 🟡 中 | 给出的时间线是基于经验的粗略估算，实际耗时视作者经验、选题难度和写作习惯而定 |

## 📄 许可证

MIT License © 2025 VictorTran1023

---

<p align="center">
  <sub>此 Skill 在 <a href="https://github.com/VictorTran1023/law-paper-writing-skill">chinese-law-paper-writing</a> 基础上针对法律书籍写作做了专门化改造。</sub>
</p>
