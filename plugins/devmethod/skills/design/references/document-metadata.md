# 文档作者、设计关联与自动索引

本规则管理 `.agents/agent-docs/` 下的 D/F/B/S、说明与生成索引，不批量给产品/API 文档或历史代码署名。
它记录文档写作者，不记录长期 code owner；任务分工、真实评审人和已有检视/合并配置仍保持各自含义。

## Frontmatter

所有受管 Markdown 文档都以 YAML frontmatter 开头；历史 owner 就是 author，迁移时将原值保留为 author，再移除旧字段。

| 字段 | 含义 |
|---|---|
| author | 创建本文时当前仓库有效的 `git config user.name`；保留原作者，不被后续普通修改覆盖。 |
| author_email | 同一 Git 身份的 `git config user.email`，辅助区分重名账号。 |
| id、title、type | 稳定标识、标题与文档类型 D/F/B/S；说明文档可不编号。 |
| modules | 涉及模块的实际目录列表；用元数据检索，不再用 F 子目录分类。 |
| files | 实际涉及的代码文件路径列表，可空；不把计划路径伪装成已经存在的实现。 |
| designs | F/B 必须声明的关联 D 标识列表；跨仓标识注明仓库，并在正文给出定位。 |
| design_note | 无独立 D 时解释原因；历史关系未核实时说明缺口。 |

Git 身份缺失时明确报告，不能猜测身份、使用模型名或替用户修改 Git 配置。
模板中的 author: null 是待工具填写的占位。新文档执行同步时使用 --document 指定路径，
工具根据当前仓库身份填入 author 与 author_email；已存在的有效作者不会被覆盖。
历史文档优先将原 owner 的值直接迁移为 author，不因 Git 新增记录不同而覆盖它，也不丢失 @handle 等原始署名。
只有原来没有 owner 或 author 时，才从可证实的 Git 文档新增记录补充；明显迁入/集成记录不作为原始创作证据。
两者都无法取得时才使用 author: null 和 author_note，不用本次迁入者覆盖历史署名。
只有用户明确要求按本次写作身份迁移时，才能使用 --adopt-legacy-author 为尚无作者的旧文档署当前身份。

## 文档分工与位置

- D：开发前方案、取舍、评审与确认；继续使用 designs/proposals、active、archive 生命周期目录。
- F：实际实施、决策、设计偏差、验证与遗留。新建文件直接位于 features/F_YYYYMMDD_HHMM_<slug>.md，不再按模块建子目录。
- B：故障现象、根因、修复决策与回归；保留 bugfix 的既有模块布局。
- S：当前有效契约、不变量、协议和接口；保留 specs 的模块布局与既有编号。
- 转测资料：作者同样遵循 frontmatter 规则，由 testing 独立管理，仍为本地忽略资料，不进入 D/F/B/S 正式索引。

历史文件名和标识不因整理重编号。旧 F 子目录可由索引递归读取；迁移历史路径须保留正文并修复引用，不能让新布局造成旧链接失效。
作者字段不替代真实评审/批准记录，也不意味着文档作者就是代码开发者。

## F/B 与设计的明确关系

- 有设计：designs 填已核实的完整 D 标识，正文解释本次实施/修复与方案的关系。
- 无独立设计：designs: []，并填写 design_note，如对现有契约的小范围修复；不虚构 D 编号。
- 历史待核实：designs: null，附 design_note；索引显示“待核实”，不能解释为没有设计。
- 多份设计使用列表；部分替代按决策关系记录仍有效的范围，不把正文里碰巧提及的 D 自动当成关联设计。

## 写作后自动更新索引

新建、改名、迁移受管文档或修改其元数据后，在本任务内执行同步作为写作收尾，不等待用户额外要求更新索引：

```bash
python "${CLAUDE_PLUGIN_ROOT}/skills/design/scripts/sync_documents.py" --document .agents/agent-docs/features/F_YYYYMMDD_HHMM_topic.md
```

`${CLAUDE_PLUGIN_ROOT}` 未设置时，先用 `claude plugin list` 定位插件安装目录再替换该变量。

示例路径需要换成实际文件。索引只取自受管文档的 frontmatter 与路径，所以只改正文或链接、
或修改非受管文档（README、技能说明、模板、规则文件）时索引不变，不运行同步。
带 `--document` 时只刷新总索引和该文档所属类型的索引，D 的变化同时刷新 F/B 索引中的关联链接；
省略 `--document` 时重新生成全部索引，用于合并之后或索引过期时。
只想确认是否需要同步时（检视、合并之后）改用 `--check`：它不写任何文件，列出同步会改动的文档和索引；
退出码 0 表示已是最新，1 表示有待同步项，2 表示出错。它不能与 `--document` 同用。
工具默认同步当前目录下的 `.agents/agent-docs`，其他位置用 `--root` 指定。
自动维护 `.agents/agent-docs/INDEX.md`、`designs/INDEX.md`、`features/INDEX.md`、`bugfix/INDEX.md`、`specs/INDEX.md`。
总索引与 F/B/S 索引按 modules 分组，提供模块导航；跨模块文档在各相关分组展示，未声明模块的放入未分类。所有索引不记录文档总数、各模块文档数量或全局生命周期数量汇总，避免新增文档时反复修改公共统计行。
组内保留类型、作者、模块、代码文件和关联 D，目录不再承担唯一检索功能；已有 D 索引继续按模块和生命周期展示。
模块名称按源文档声明原样展示；跨仓标识保留仓库前缀；不改写源文档的声明。
索引内容只随源文档变化，便于并行分支合并：署名在首次生成时写入当时的 Git 身份，之后的刷新保留原署名；
不记录生成时间；模块锚点由模块名派生（如 `#module-runtime`、`#module-unclassified`），新增模块不改动已有锚点。
索引是生成视图，事实只在源 frontmatter 维护。不启动常驻 watcher、不安装 Git hook，也不增加提交或外部操作权限。
检视期间保持候选只读，只报告缺失元数据或索引，交由开发/文档修改阶段同步。

### 多人合并

项目根 `.gitattributes` 为总索引和各分类 INDEX.md 配置 `merge=union`，`/devmethod:init` 会写入；
已接入但缺少这段配置的项目补上这两行：

```
.agents/agent-docs/INDEX.md merge=union
.agents/agent-docs/*/INDEX.md merge=union
```

union 是 Git 内置的合并驱动：并行分支在索引里各自新增行时，Git 自动保留两侧的行，不再报冲突。
它只负责拼接文本，结果不保证与重新生成的一致，所以合并或 rebase 之后先运行 `--check`；
报告有待同步项时省略 `--document` 同步一次，以源文档为准重新生成索引。
仍然出现冲突时不手工合并索引内容：任选一侧解决冲突，再同步一次重新生成。
旧版插件生成的索引带生成时间、锚点按序号编号；升级后先单独提交一次全量同步，其他分支在它之上变基。
