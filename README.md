# 中国法律书籍写作 Skill

面向拟作为图书出版的中国大陆法律类长篇书稿的 Hermes/Codex Skill。覆盖学术专著、教材、法律评注和实务指南，并按书型选择不同的架构、章节和审核方法。

它提供写作与质量控制流程，不是出版社、教材主管部门或法律服务机构的官方指南。

## 主要能力

- 先区分专著、教材、评注和实务指南，不把所有书写成“大号论文”；
- 建立全书项目卡、章节依赖和长篇写作台账；
- 维护术语、来源、法律版本、案例隐私、权利和交叉引用；
- 支持样章、跳章写作、多人协作和全书统稿；
- 审核旧论文、图片、图表、模板和第三方材料的再利用状态；
- 处理真实案例、客户材料和个人信息的匿名化与保密边界；
- 按目标出版社或项目正式要求准备交稿；
- 通过指定项目笔记与 Obsidian 配合，不默认扫描整个资料库。
- 区分 Obsidian 读取与写回授权；默认不写回资料库。

## 四种书型

| 书型 | 组织中心 |
|---|---|
| 学术专著 | 研究问题、总体主张和学术贡献 |
| 教材 | 学习目标、知识体系和读者能力 |
| 法律评注 | 特定法律文本、版本和条文关系 |
| 实务指南 | 角色、任务、流程、风险和救济 |

教材和实务指南不必虚构一个独创学术命题。章数、字数、节数、写作顺序、周期和匿名评审都不是统一硬标准。

## 硬性边界

- 不编造来源、页码、案号、法条、数据、授权状态或出版社要求；
- 作者本人写过的论文也必须核查发表合同、许可范围和披露要求；
- 未公开客户材料、敏感个人信息和可识别案件细节不能直接进入公开书稿；
- 未经验证的模型模板只能称为“示例底稿”，不能称为全国通用或已验证模板；
- 工作稿允许保留 `[待核]`，最终交稿版必须完成引注、法律时效、版权、隐私和一致性审核。

详细规则见 [SKILL.md](SKILL.md)。

## 安装

### Hermes Agent

以下克隆命令以仓库地址可访问为前提；私有仓库须先为当前 Git 客户端配置相应 GitHub 读取权限。

PowerShell：

```powershell
git clone https://github.com/VictorTran1023/chinese-law-book-writing-skill.git `
  "$HOME\.hermes\skills\chinese-law-book-writing"
```

Bash：

```bash
git clone https://github.com/VictorTran1023/chinese-law-book-writing-skill.git \
  ~/.hermes/skills/chinese-law-book-writing
```

新建会话后可自然触发，或使用：

```bash
hermes chat -q "/chinese-law-book-writing 帮我判断这本书应定位为专著还是教材"
```

参考：[Hermes Skills System](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills)、[Creating Skills](https://hermes-agent.nousresearch.com/docs/developer-guide/creating-skills)。

### OpenAI Codex

PowerShell：

```powershell
git clone https://github.com/VictorTran1023/chinese-law-book-writing-skill.git `
  "$HOME\.codex\skills\chinese-law-book-writing"
```

Bash：

```bash
git clone https://github.com/VictorTran1023/chinese-law-book-writing-skill.git \
  ~/.codex/skills/chinese-law-book-writing
```

新建任务后直接要求使用 `chinese-law-book-writing`。Codex 的项目级持久指令使用 `AGENTS.md`，不是 `CODEX.md`；参见 [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md)。

## 使用示例

```text
使用 chinese-law-book-writing：
把这个项目定位为面向本科一年级的数字法学教材。
先建立书稿项目卡、12章章节台账和学习目标，
不要强制设置原创学术命题。
法律资料截止日期先标待确认。
```

还可以用于：

- 将专著旧论文拆解成全书论证模块；
- 为评注建立条文版本、关联规范和案例台账；
- 为实务指南建立流程、风险和模板验证记录；
- 先写出版社指定的后部样章，再回写前置章节；
- 检查全书术语、法条版本和交叉引用；
- 审核真实案例、客户材料和图片图表的使用条件。

## 与 Obsidian 配合

建议使用一个书稿项目索引，链接项目卡、目录、章节卡和七类台账：

```text
项目索引
→ 章节卡与来源笔记
→ 术语/法条/案例/权利台账
→ Hermes分章起草
→ 变更传播与全书统稿
→ 出版交稿审核
```

Hermes只读取用户指定的项目范围，默认不写回 Vault；只有明确授权并指定目标文件后才可回写。Obsidian双链用于内部导航，最终书稿保留正式引注并删除本地路径和私人备注。

## 文件结构

```text
chinese-law-book-writing-skill/
├── SKILL.md
├── references/
│   ├── book-type-routing.md
│   ├── monograph.md
│   ├── textbook.md
│   ├── commentary.md
│   ├── practice-guide.md
│   ├── longform-consistency.md
│   ├── evidence-rights-privacy.md
│   ├── publishing-workflow.md
│   └── obsidian-hermes-workflow.md
├── assets/
│   └── templates/
│       ├── book-project-brief.md
│       ├── chapter-card.md
│       ├── chapter-ledger.md
│       ├── terminology-ledger.md
│       ├── source-ledger.md
│       ├── legal-validity-ledger.md
│       ├── case-privacy-ledger.md
│       ├── rights-ledger.md
│       ├── cross-reference-ledger.md
│       └── book-final-audit.md
├── evals/
│   └── pressure-tests.md
├── README.md
└── LICENSE
```

## 不适用

- CSSCI或其他法学期刊论文：使用 [chinese-law-paper-writing](https://github.com/VictorTran1023/law-paper-writing-skill)；
- 硕士、博士等学位论文（需要独立的学位论文 Skill 或专门流程）；
- 法律意见书、合同、诉状或具体客户法律建议；
- 自动生成未经核验的引注、授权或真实案件细节；
- 代替出版社审读、教材审核、版权审查或个案法律服务。

## 独立性

本 Skill 与论文写作 Skill 共享来源真实性、引用完整性和法律时效原则，但具有独立的书型路由、长篇台账、版权隐私和出版交稿流程，不依赖把论文章节结构复制到每一章。

## 来源与许可

出版与教材要求以目标出版社、项目合同和主管部门现行规定为准。Skill仅提供作者侧准备和审核框架。

MIT License © 2025 VictorTran1023
