# Studio Sidecar（文档级指标增强）

## 摘要（中文）

NarrativeStudio 以可选 sidecar 的形式为 LangFixer 提供文档级「去 AI 味」增强：整篇分布指标
（句长 CV、标点指纹密度、小节几何、词汇多样性）与前后对比报告渲染。契约姿态完全照搬
operator-nlp sidecar 先例：环境变量指定端点、探活、不可达自动降级、离线开关、版本向量漂移。
sidecar 只回**数字与口径**，不回任何判断文案；verdict 与 findings 由宿主按本契约生成。

## Machine-readable Metadata | 机读元数据

```yaml
doc_id: architecture-studio-sidecar
path: architecture/studio-sidecar/README.md
lang_primary: zh-CN
lang_secondary: en
audience: [developer, architect, ai-agent]
agent_ready: true
source_of_truth: narrative-docs
contract: ./metrics.v1.json
```

## 本页用途 | Purpose

- 定义 LangFixer（宿主）↔ NarrativeStudio sidecar（增强）之间的**指标契约**：metric_id、公式口径、分级、归属。
- 两个实现各自独立演进，靠本契约对齐；契约文件是跨仓唯一共享物，不产生代码依赖（符合宪法第 1、4 条）。
- sidecar 的镜像由 NarrativeStudio 仓提供（`crates/studio-serve`，axum 无头服务，复用 studio-analysis / studio-report），性质同 narrative-operator-nlp：外部依赖、不在 langfixer 仓。

## 复用 operator-nlp sidecar 的既有机制 | Reused Mechanics

| 机制 | operator-nlp 先例 | 本 sidecar |
|---|---|---|
| 端点配置 | `HANLP_ENDPOINT` + 设置热更新 | `STUDIO_ENDPOINT`（默认 `http://127.0.0.1:4808`）+ 设置热更新 |
| 降级 | 不可达 → 本地词典/标点兜底 | 不可达 → 报告文档级区显示「未连接」，不静默留空；前后对比退化为 LangFixer 自身复测命中数对比 |
| 离线开关 | 桌面默认 `GEC_OFFLINE` | 跟随同一开关：离线 = 不探活、按未连接渲染 |
| 版本向量 | `splitter` 字段切换必须漂移句级缓存 | 新增 `studio` 字段 = `{contract_version, sidecar_version}`；上线/下线与版本升级必须漂移文档级层缓存 |
| 探测时机 | 检测器热重建时探活，不进请求路径 | 同 |
| 端口约定 | 姊妹镜像端口进 OPERATIONS 表 | `4808` 进表（镜像来自 narrativeos 姊妹仓，性质同 Sudachi；4801–4807 已被 LangFixer 各服务占用） |
| 安全姿态 | loopback、无鉴权 | 同；文本不出域 |

## 能力切分 | Capability Split

| 能力 | 归属 | sidecar 缺席时 |
|---|---|---|
| A/B 级句内命中 + X 级清单 + 采纳闭环 | LangFixer 核心（gec-zh 规则引擎，`style/ai-tone` 类目；gold set 负样本） | 正常（不受影响） |
| 语义层四项（封闭判据 LLM 判读） | LangFixer LLM fallback（sidecar 不碰 LLM，保持确定性） | 正常 |
| C/F 级整篇分布指标 | **studio sidecar**（voice / pacing / t0） | 报告标注「未连接」 |
| F 指纹标点密度 + 人类参考值 | **studio sidecar** | 同上；参考值用上次拉取的本地快照 |
| 前后对比报告（HTML 对照页） | **studio sidecar**（studio-report） | 退化为命中数对比表 |
| 指标契约 `/reference` | **studio sidecar** | 用本地快照 |

## HTTP 契约 | Wire Contract

契约文件：[`metrics.v1.json`](./metrics.v1.json)（单一事实源，两边实现与对齐测试指向它）。

实现落点：NarrativeStudio `crates/studio-serve`（二进制 `studio-sidecar`，默认绑 `127.0.0.1:4808`，`STUDIO_SIDECAR_PORT` / `STUDIO_SIDECAR_BIND` 可改）。契约在该 crate 的 `contract/` 下有 vendored 副本，由 `scripts/sync-studio-contract.sh` 从本文件刷新；studio 侧对齐测试为 `crates/studio-serve/tests/contract_align.rs`，直接读这份 JSON。

```
GET  /healthz    → { contract_version, version, capabilities: ["doc-metrics", "diff-report", "reference"] }
POST /metrics    → 入 { text, format?, digest? }（format 缺省 markdown；digest 若给出必须等于服务端对 text 算的 sha256）
                 → 出 { contract_version, sidecar_version, text_digest, coverage: { studio_total, measured, planned },
                        metrics: { <metric_id>: { value, unit, formula_rev, grade, owner, report_only,
                        human_ref, note? } } }
POST /diff-report→ 入 { before: {text|metrics}, after: {text|metrics}, findings?, format? }
                 → 出 { markdown, html? }
GET  /reference  → 指标契约全表（供宿主校准与报告参考值展示；宿主启动拉取一次 + 热更新时刷新）
```

### 契约规则 | Rules

1. **只回数字，不回判断**：sidecar 的任何响应不得含「整齐/偏 AI/像某模型」等结论文案；grade 与
   verdict 措辞由宿主按本表生成。studio 现有 `VoiceIssue` 类文案**不上 wire**，仅供 NS 自己的报告。
2. **口径随值走**：每个 metric 必须带 `unit + formula_rev`；`human_ref` 必须带 `round`；跨 rev、跨轮
   不得混算倍数。人类参考值一律标注来源轮次与 `status: pending|measured`——参考值由**本方语料实验**
   产出，不引用第三方未授权数值。
3. **report_only**：`x.*`（已否决特征）与 `section.*`/`sentence.band_share` 等 C/F 分布指标 `report_only:
   true`，只进报告展示，永不进 findings 生成路径。
4. **破折号双报禁令**：F 指纹破折号密度由 sidecar 计算；`dialogue.rs` 的破折号式对白命中**不上 wire、
   不参与指纹**，同一字符只允许一处归属。
5. **缓存键**：`text_digest(sha256) + contract_version + formula_rev`；版本向量 `studio` 字段变化必须
   使文档级层缓存漂移。
6. 指标 id 增删 = 契约次版本；公式口径变化 = `formula_rev` 递增 + 契约次版本；**不得**原地改口径。

## metric_id 总表（v1 草案）| Metric Registry

### C 级 · 整篇分布（owner: studio）

| metric_id | 现字段 | 状态 |
|---|---|---|
| `sentence.len_cv` | voice `sentence_cv`（stdev/均值） | 已实现 |
| `sentence.len_sd` | voice/pacing `sentence_stdev` | 已实现 |
| `sentence.avg_chars` | voice `avg_sentence_chars` | 已实现 |
| `sentence.min_chars` / `sentence.max_chars` | voice shortest/longest | 已实现 |
| `sentence.band_share` | 短(≤12)/中(25-45)/长(≥60) 占比 | 缺口 |
| `clause.len_sd` | 逗号小句长 stdev | 缺口 |
| `paragraph.len_sd` | voice `paragraph_stdev` | 已实现 |
| `paragraph.avg_chars` | voice `avg_paragraph_chars` | 已实现 |
| `paragraph.single_share` | voice `single_sentence_paragraphs` / 段数 | 派生 |
| `section.count` | pacing `segment_count`（chunked 时带 note） | 已实现 |
| `section.len_cv` | pacing `points[].char_count` 的 CV | 派生（studio-serve） |
| `lexical.mtld` / `lexical.mattr` | — | 缺口 |

### F 级 · 标点/风格指纹（owner: studio 算密度；宿主按方向出建议）

| metric_id | 标记 | 现字段 |
|---|---|---|
| `punct.dash_per_1k` | `—` | voice `marks` per_1000 |
| `punct.dunhao_per_1k` | `、` | 同上 |
| `punct.semicolon_per_1k` | `；` | 同上 |
| `punct.colon_per_1k` | `：` | 同上 |
| `punct.quote_per_1k` | `“`（前引号，每对计一次） | voice `marks` per_1000 |
| `punct.all_per_1k` | 全部标点 | t0 `punctuation_count` / 千字 |

### B/A 级 · 句内命中（owner: langfixer；列于此仅供 id 对齐，**不**经 sidecar）

`sentence.antithesis_contrast`（对举）· `sentence.leadin_colon`（提示语冒号）·
`sentence.cliche_opener`（起手式）· `sentence.dunhao_run`（顿号罗列）·
`sentence.long_attributive`（长前置定语）· `sentence.iso_adjacent`（相邻句同构）

### 语义层四项（owner: langfixer LLM fallback；closed-criteria prompt）

`semantic.synonym_rename` · `semantic.connective_chain` · `semantic.conclusion_colon` ·
`semantic.iso_triple`

### X 级 · 永不改（report_only，宿主 gold set 负样本与之对齐）

`x.ordinal_heading` · `x.restatement_bridge` · `x.leadin_list` · `x.abstraction_shift` ·
`x.number_density` · `x.blacklist_jargon` · `x.connective_markers` · `x.rhythm_artificiality`

## 语料与参考值 | Reference Values

- 人类参考值由配对语料实验产出：人类侧用 NarrativeStudio 导入书目，AI 侧按同题任务卡生成；
  统计口径（配对 Wilcoxon + Cliff's δ）与显著门槛写入实验脚本，结论回写 `metrics.v1.json` 的
  `human_ref`（status: measured）。
- 第三方研究（含公开「去 AI 味」语料项目）仅作**方法论**参照；其规则文案、判据与例句受
  非商业许可约束，不得复制进本方代码或文档，参考值必须自测。

## 已知取舍 | Tradeoffs

- 语义层不放 sidecar：需要 LLM，而宿主已有 LLM 基建与信任 UI；sidecar 保持全确定性。
- NS 桌面版与 sidecar 模式共享 crates，`studio-serve` 不引入 Tauri。
- sidecar 在线与否影响**报告完整性**，不影响**检测正确性**；X 级与 A/B 级永远在核心。

## 实现状态（v1 草案） | Implementation Status

- 服务：NarrativeStudio `crates/studio-serve`（axum，bind `127.0.0.1:4808`，`STUDIO_SIDECAR_PORT` 可改）。
- 契约以 vendored 副本进入二进制：`crates/studio-serve/contract/metrics.v1.json`，用 NarrativeStudio
  仓的 `scripts/sync-studio-contract.sh` 从 narrative-docs 本文件同步；契约对齐测试直接读该副本。
- `/diff-report` 当前只出 markdown；HTML 左右对照页在桌面版渲染，sidecar 后续再补。
- 宿主：LangFixer 已接入——`STUDIO_ENDPOINT`（默认 `:4808`）+ 依赖监督项「文档指标服务」
  （未配置/离线 = off 不报红；配置了不可达 = failed + 提示）；gec-zh `studio.rs` 提供
  `StudioClient`（healthz/metrics/diff-report，不可达一律 `None` + warn，照 HanLP 降级模式）
  与宿主侧登记表 `HOST_METRICS`；vendored 契约在 `LangFixer/contract/studio-metrics.v1.json`，
  由其 `scripts/sync-studio-contract.sh` 同步，镜像测试 `gec-zh/tests/studio_contract_mirror.rs`
  比对登记表 ↔ 契约的 owner=langfixer 切片。报告渲染（文档级区「未连接」态）与 detect 路径
  接线为后续项。
