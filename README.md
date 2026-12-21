# 高质量 AI 写作

> 面向高后果知识工作文档的署名前审校标准、三线分审与虚构或脱敏案例库

投研尽调、行业与政策研究、项目方案、实施指南、决策备忘和技术文档中，常见风险不仅在于表达生硬，更在于**口径混淆、越界外推、多文件数字不一致，以及读者难以明确待决事项**。本仓库将这套检查方法整理为可维护的标准、方法短注、案例库与审稿技能。

维护状态、适用范围、反馈方式与公开边界见 [STATUS.md](STATUS.md)。

---

## 示例：除表层文风外还可排查哪些问题

| AI 初稿（表层通顺，无明显错字） | 用本仓库标准审查后 |
| --- | --- |
| “公司已拿下 1.2 亿元在手订单，所在赛道增速 28%，预计未来三年盈利保持 25% 以上增长，建议尽快立项。” | **暂缓立项**：拆开 3,800 万正式合同与 8,200 万无约束力意向协议（口径混淆）；补出第一大客户占 64% 与未来 18 个月资本开支 4,500 万（隐去反证）；阻断“行业增速 → 单个标的盈利承诺”的越界外推。 |

完整虚构案例见 [2026-12-20-investment-dd-veto](cases/2026-12-20-investment-dd-veto.md)。

---

## 高后果场景速查

| 场景 | 优先阅读与工具 | 解决什么核心风险 |
| --- | --- | --- |
| **投研 / 商业尽调摘要** | [claim-evidence-boundary.md](notes/claim-evidence-boundary.md) · [three-line-audit](skills/three-line-audit/) | 混淆意向与收入、漏看反证、行业增速外推标的盈利 |
| **政策与行业专题研究** | [document-roles-and-scope.md](notes/document-roles-and-scope.md) · [evidence-ladder.md](notes/evidence-ladder.md) | 试点指标外推全行业、来源真实但口径不适用、“四不混淆” |
| **多文件项目方案与指南** | [three-line-review.md](notes/three-line-review.md) · [three-line-audit](skills/three-line-audit/) | 摘要与测算表数字不一致、指南越位承诺收益、只改局部不扫全文 |
| **对外 / 高管评审与分析文** | [two-layer-writing.md](notes/two-layer-writing.md) · [pre-sign-review](skills/pre-sign-review/) | 抽象词偏多、决策点不清晰，改为“公共正文 + 专业附件”双层写法 |

## “去 AI 味”在这里的位置

套话、翻译腔和空泛连接只是表达层的问题。本仓库同时检查**事实线、推理线、文风线**三条独立轨道：必要术语、条件、数字和责任主体不能为了“去腔”而删去；脚本未报错、禁用词零命中，也不能证明事实可靠或推理成立。

## 适用范围与参考材料

适用于中英文知识工作文档的起草、修改与署名前复查。它**不代替**事实核验、领域审稿、法律或合规审查，也不代替作者的署名责任。

参考材料优先采用可回溯的原典、经典写作著作、作者原文、权威机构规范与正式署名发表文章，中文索引见 [traditions/chinese-style-sources.md](traditions/chinese-style-sources.md)。本仓库不收录可识别的客户、雇主、项目材料、未脱敏改稿或未发表台账；本地草稿放在 [inbox/](inbox/)（不进入版本库）。

## 目录导航

| 路径 | 内容 |
|---|---|
| [STANDARD.md](STANDARD.md) | 署名前复查总标准（3 档等级、5 条否决项、8 个维度、高后果附加门与停止条件） |
| [principles/](principles/) | 8 个检查维度：定义、问句、常见问题与改法 |
| [notes/](notes/) | 18 篇方法短注（含三线分审、主张—证据—边界、文种职责、双层写法） |
| [cases/](cases/) | 15 篇虚构或脱敏的前后对照案例 |
| [traditions/](traditions/) | 19 篇中英来源说明与写作参照 |
| [skills/](skills/) | 5 个可安装审稿技能：`pre-sign-review`、`three-line-audit`、`ai-prose-detect`、`mock-reader`、`case-intake` |
| [scripts/](scripts/) | 案例校验、维度覆盖与启发式信号扫描脚本 |

## 安装技能（通用 Agent Skills）

将本仓 `skills/<技能名>` 目录复制到所用工具对应的 skills 目录（Windows 将 `~` 替换为 `%USERPROFILE%`）：

```text
Cursor:       ~/.cursor/skills/
Codex:        ~/.codex/skills/
Antigravity:  ~/.gemini/antigravity/skills/ (或插件 skills 目录)
```

## 使用与本地检查

1. 先读 [STANDARD.md](STANDARD.md)，确定文档风险等级（轻量 / 正式 / 重大）与文种职责。
2. 关键文稿先做“不宜署名交付”快扫，再按需调用 `pre-sign-review` 或 `three-line-audit`。
3. 运行本地校验：

```bash
python -m unittest discover -s tests -v
python scripts/check_cases.py
python scripts/case_coverage.py
```

## 现状

| 项目 | 当前值 |
|---|---|
| 版本 | 1.0.0 |
| 案例 | 15 篇 |
| 方法短注 | 18 篇 |
| 来源与写作参照 | 19 篇 |
| 技能 | 5 个 |
| 最近修订 | 2026-12-20：纳入三线分审、主张—证据—边界、文种与多文件一致性、双层写法及 4 篇新虚构案例 |

修订记录见 [CHANGELOG.md](CHANGELOG.md)，收录与维护规则见 [MAINTENANCE.md](MAINTENANCE.md)。

## 许可

代码与脚本采用 [MIT License](LICENSE)。标准、原则、案例、短注与来源说明采用 [CC BY 4.0](LICENSE-CONTENT)。英文摘要见 [README.en.md](README.en.md)。
