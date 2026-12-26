# Changelog

## [1.0.0] - 2026-12-20

### Added
- 方法短注（`notes/`）：`three-line-review.md`（三线分审与可审计汇报表）、`claim-evidence-boundary.md`（主张—证据—边界六列表与 A–D 来源四级评级）、`document-roles-and-scope.md`（文种职责、四不混淆与多文件一致性）、`two-layer-writing.md`（公共正文 + 专业附件双层写法、白话逻辑审校与停止条件）。
- 虚构判例（`cases/`，累计 15 篇）：`2026-12-20-investment-dd-veto`、`2026-12-20-ai-research-scope-jump`、`2026-12-20-multi-doc-inconsistency`、`2026-12-20-two-layer-plain-rewrite`。
- 技能：`skills/three-line-audit/`（高后果长文档、投研尽调与多文件交付三线分审技能）。

### Changed
- `STANDARD.md` 升级至 `1.0.0`：纳入三档检查等级（轻量 / 正式 / 重大）、高后果长文档附加门与停止条件。
- `skills/pre-sign-review/SKILL.md`：增加重大稿分流联动 `three-line-audit`、同类扫描及双层写法提示。
- 重构中英文 `README.md` / `README.en.md`：增加 30 秒前后对照微示例、高后果场景速查表与通用 Agent Skills 安装说明，同步更新 `STATUS.md`。

## [0.8.1] - 2026-07-29

### Changed
- 重新组织公开写作材料：按中文、英文与材料性质建立互斥分类；索引页只作导航。
- 统一说明原典、作者文章、署名发表文章、官方规范与可访问版本的区别，收紧不精确归因。
- 重写 README、标准、原则页、短注、技能说明与判例索引的公开中文；移除内部实施计划与设计文档。

## [0.8.0] - 2026-07-29

### Added
- 中文文风来源索引：叶圣陶、余光中、商金林、宗守云、杜泽逊、王国维、王慧敏与 Ant Design 的可核对出处和规则映射
- Traditions：叶圣陶的公共写作与修改、修改与文气、界面任务文案
- 署名前审稿：任务型文字的状态、动作、后果与下一步附加问句

### Changed
- STANDARD：中文修改先回到任务、判断和读者；表达检查不替代事实、来源与专业核验
- Principles：补充限定条件、责任主体、自然中文与任务信息前置的检查边界
- README：版本 0.8.0；传统/参考篇 19 篇


## [0.7.0] - 2026-07-21

### Added
- Notes: veto-scan, evidence-ladder, cars-intro, english-knowledge-prose
- Traditions: Swales CARS; Lanham *Revising Prose*
- Cases (11 total): false-balance, unsourced-claim, appendix-dump, uniform-rhythm, en-overclaim
- Skill: `pre-sign-review` — veto then eight dimensions (no auto-score)
- Scripts: `case_coverage.py`; cases/README index
- Tests: unittest for check_cases; coverage requires all 8 dimensions tagged

### Changed
- STANDARD → 0.7.0; all principles link live cases; check_cases skips README.md

## [0.6.0] - 2026-07-21

### Added
- Seed cases: empty「因此」(logic/proportion), fake MECE (selection/stale-words), translationese (decorum/qi)
- Script: `scripts/detect_prose_signals.py` — stdlib regex heuristics; advisory exit 0
- Tests: `tests/test_detect_prose_signals.py`

### Changed
- STANDARD → 0.6.0; README case count 6; skill points to the script

## [0.5.0] - 2026-07-21

### Added
- Traditions: Lu Ji *Wenfu* (意—文损耗 / 警策); Su Shi 辞达; Tongcheng 义理·考据·词章
- Skill: `mock-reader` — target-reader paraphrase and questions (not a substitute for humans)

### Changed
- STANDARD → 0.5.0; README skill install lists three skills

## [0.4.0] - 2026-07-21

### Added
- Tradition: Williams *Style* (characters as subjects, actions as verbs, old→new)
- Notes: Toulmin Warrant; MECE as classification heuristic
- Skill: `ai-prose-detect` — signal scan for AI-ish / stale / empty-logic / translation-ese prose

### Changed
- STANDARD → 0.4.0; logic/selection/qi cross-links; README install covers two skills

## [0.3.0] - 2026-07-21

### Added
- Process notes: one idea per paragraph, reader-first, understanding ceiling, scene choices
- Tradition notes: Zhu Guangqian (cliché / 套板反应), Ye Shengtao (paragraph + reader), Pinker (*Sense of Style*)
- MAINTENANCE: four conditions for a rule to enter the living standard

### Changed
- STANDARD → 0.3.0; task-modes / revision-order cross-links strengthened
- README status counts updated

## [0.2.0] - 2026-07-21

### Added
- Process notes: task modes, structure-serves-use, revision order (`notes/`)
- Tradition notes: *Wenxin Diaolong · Rongcai*, Yu Guangzhong on Chinese normal/deviant style, Strunk & White, Zinsser
- STANDARD: write-before modes and three questions; pointers to notes/traditions

### Changed
- Principle pages cross-link to the new tradition notes
- README status → 0.2.0

## [0.1.0] - 2026-07-21

### Added
- Initial living standard, eight principles, two tradition notes, three seed cases, case-intake skill.
