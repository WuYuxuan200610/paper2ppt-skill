---
name: paper2ppt
description: >
  论文转学术汇报 PPT：从论文提取研究问题-方法-证据-结论主线，按页组织一页一主张的学术
  汇报，逐页保留图/表/章节/数据定位与证据映射，生成可编辑演示文件、讲解备注与渲染预览；
  只改版式与呈现，不改写数字、单位、图表编号与结论表述。
metadata:
  version: "1.0.0"
  author: "bohr63116b"
  categories: ["presentation", "paper-to-ppt", "scientific-communication"]
---

# 论文转学术 PPT（paper2ppt）

把一篇论文/研究材料组织成**主线成立、页序可讲、证据可回查、可在给定模板中打开/播放/编辑**
的学术汇报。核心不是"把段落切进页面"，而是**结构重写**：一页一个主张，主张背后挂着论文里
具体的图/表/章节/数据。

本 Skill 基准目录记作 `$SKILL_DIR`（Harbor 下 `/skills/weekly-skill`）。`rules/`、`config/`、
`scripts/`、`templates/` 均在其下。

## 交付纪律（第一优先级：预算内先交出符合契约的成品）

运行预算：**64 次模型请求 / 900 秒 / 单响应 16384 tokens**。评分依据是隐藏运行的真实产物，
因此**先把符合 output_contract 的成品交出去，再增量打磨**：

1. **15 次请求内必落首版**：`/app/output/presentation.pptx`（原生可编辑）与 `/app/output/result.json`
   必须尽早存在；此后所有改进都是就地升级，**禁止从头重来、禁止清空已完成文件**。
2. **result.json 字段必须与案例契约逐字一致**：运行时读 `/input/case.json`（或 workorder）中的
   `output_contract`，用
   `python3 "$SKILL_DIR/scripts/finalize_result.py" --case /input/case.json --payload /app/work/result_payload.json --out /app/output/result.json`
   生成；**不要自造字段名**（例如只写 evidence/uncertainties 而缺契约字段即视为不合规）。
   若案例未声明 output_contract，则 result.json 至少包含 `case_id/status/editable_source/export_artifact/content_map/compliance_checks/exceptions` 七项；content_map 写页→论文图/表/章节定位。
3. **导出件必须真实存在**：
   `python3 "$SKILL_DIR/scripts/export_pdf.py" --pptx /app/output/presentation.pptx --outdir /app/output --png`
   转换器缺失时由脚本写入 exceptions 记录，不得静默无导出件。
4. **预算闸**：任一阶段超出预期即降级保交付（先出占位预览并如实记 exceptions），不做重跑式返工。
5. 时间不够时按此优先级取舍：pptx 存在 > result.json 合规 > 证据映射完整 > 预览精美。

## 触发条件

输入是 `case.json` + `task.md` + 论文材料（PDF/DOCX/MD，PDF 按原始文件解析，不依赖预抽取层）。
若任务不是"把论文组织成学术汇报/学术 PPT"，或没有可定位的论文材料，不套用本 Skill。

## 总流程（六阶段）

读取材料 → 抽取主线（问题-方法-证据-结论） → 设计页结构与证据映射 → 生成示稿+备注 →
机器证据检查 → 渲染预览与交付（含版本记录）。

## Phase 0｜读取与定位

1. 读 `case.json`：取 `case_id`、`task.md` 路径、论文材料路径与 **output_contract**。
2. 用 `scripts/extract_doc.py` 抽取材料文本/图表清单，**以实际解析结果为准**，不依据文件名或
   标签臆断内容；PDF 加密/扫描无文本层时如实记入 `uncertainties`，不得编造正文。
3. 记录输入 SHA-256 与工具版本（pymupdf/python-pptx 若有）进 evidence。

## Phase 1｜主线抽取（六方向之①）

从材料中提取四级叙事骨架，写入 `work/outline.json`：
- **研究问题**（要解决什么问题、为什么重要，一句）；
- **方法主线**（核心做法 2–4 条，含关键参数/样本/条件，不展开细节）；
- **关键证据**（每组证据：所属图/表/章节、一句话结果、数值与单位、与某主张的支撑关系）；
- **结论与限制**（主结论 + 适用范围/未解决项）。

规则：
- 主线必须与论文声明一致，**不得按段落顺序搬运**；区分主结论与支撑细节（支撑细节只进备注或
  附录页，不占主页）；
- 图/表编号沿用论文原文编号，**不得重编、不得张冠李戴**；示意图明确标注"示意"。

## Phase 2｜页结构与证据映射（六方向②③）

按 `config/skill.yaml` 的页数/时长/模板限制生成页级大纲 `work/pages.json`，每页：

```json
{"page": 1, "claim": "一页一句主张", "kind": "title|question|method|evidence|conclusion",
 "evidence": [{"type": "figure|table|section|data", "ref": "Fig. 3", "location": "p.7 §2.3",
               "values": ["P<0.05", "n=328"], "unit_notes": "单位不改写"}],
 "notes": "讲解过渡/强调点/被问到时的补充证据",
 "template": {"layout": "Title and Content", "placeholder_hint": "…"}}
```

- **一页一主张**：单页要点 ≤4 条、单条 ≤15 词（可讲的短语，不是长句）；长句改写为短语层，但
  **数值、单位、方法名、结论表述原样**；
- 页序可讲：问题→方法→证据（图 3 先于图 4 按其支撑关系，而非论文出现顺序）→结论→限制。

## Phase 3｜生成可编辑示稿（六方向⑤）

用 `scripts/build_pptx.py` 按模板生成（python-pptx 可用则直接写模板/母版占位；不可用则产出
等价 `templates/*.xml` 说明并如实记 `uncertainties`）：
- 使用给定模板的**布局/占位符/字号层级/配色/页脚**，不覆盖模板主题（标题样式、页脚、页码保留）；
- 长标题处理：不自动缩字号到不可读，改为换行/精简短语（保语义）；
- 多图并行/大表格：超容则拆页或降级为"引用跳转页+说明"，不硬塞变形；
- 讲稿/备注与页面文字**分离生成**：备注写过渡、强调点与补充证据，不重复页面文字。

## Phase 4｜机器证据检查（实际效果 40 的骨架）

```bash
python3 "$SKILL_DIR/scripts/check_evidence.py" --outline work/outline.json \
  --pages work/pages.json --deck /app/output/presentation.pptx --orig <材料> --strict
```

逐页检查并输出 `work/check.json`：
- 数字/单位与原文一致（脚本从抽出文本中采集，并在 check 中比对页面出现值）；
- 图表编号与正文引用对得上、引用的图存在；
- 无"示意图当数据"（示意页必须含 `"schematic": true` 标注）；
- 单页要点数与条长限制；模板占位符未越界（脚本读占位符数量对比页内容数）；
- 备注非空且与页面文字重叠度 <40%（字符 n-gram 重叠率）。

**error 级不通过必须修到过**；warning 逐条人工核并在 evidence 留改因。

## Phase 5｜渲染与交付（六方向⑥）

- 源文件（可编辑）+ 导出预览（PDF/PNG，python-pptx/pymupdf 或 LibreOffice 转换，缺工具则用
  可读代渲染并如实记录）；**渲染后检查溢出/字体替换/图片裁切**，通过才交付；
- `result.json`：统一外层字段 `case_id / result / evidence / status / uncertainties`，满足
  output_contract 全部字段；`evidence` 含输入 SHA、工具版本、页级映射表、exe 记录；
- 版本记录：初始稿 → 每次修改的 diff 摘要 → 交付版路径；诚实说明"部分完成/无法判断/失败"。

## 预算与效率

64 次请求 / 900 秒 / 单响应 ≤16384 tokens。尽早保存部分成品并增量改进；脚本仅依赖 Python3
标准库 + （如有）pymupdf/python-pptx，缺失时走降级路径并如实记录。
## 会话结束前自查清单（内容正确性轴；交付前逐条过）

1. **页面集合完整性**：案例稿必须包含 问题 / 方法 / 证据（每张图或表至少对应一个证据页或
   并入证据页的条目）/ 结论 / 限制 五类页；任一类缺失即回补后再交付。
2. **数值与引用自证**：页面上出现的每个数值/单位必须能在 `work/extract.json` 的文本中定位；
   定位不到时在备注写"待核"并保留原值，禁止静默改值或按印象取整；图表引用只能用抽取到的
   实际编号（Fig./Table 编号必须真实存在），引不到的图/表不得虚构编号。
3. **页数/页序契约**：总页数不超过 case 上限；页序按 问题→方法→证据→结论，证据页按支撑
   关系排序（支撑结论的图在其结论页之前），不按论文出现顺序硬搬。
4. 逐条自查结果写入 `result.json.evidence.completion_check`（五类页是否齐全、引用是否可定位、
   页数是否合规），供复核。

## 契约点名的四类记录（plan / claim-source / time / change）

运行契约要求 "plan/claim-source/time/change records"，逐项落到 `/app/work/`：

| 文件 | 必须内容 |
|---|---|
| `work/plan.json` | 页计划：页号、页角色（问题/方法/证据/结论/限制）、每页 claim、目标页数、汇报时长与受众 |
| `work/claim_source.json` | 每页 claim → 源定位（`ref`+`location`+`values`+`unit_notes`），即 content_map 的完整版 |
| `work/time_log.json` | 各阶段起止时间与已用请求数（parse→plan→build→export→check），用于证明预算纪律 |
| `work/change_log.json` | 逐轮修改：`[{version, target_page, action, reason, slot, result}]`，含回退记录与交付版标记 |

**精确读取案例要求（不得用默认值顶替）**：运行时先读 `case.json`/workorder 的
`mode`、`total_slides`（总页数必须等于要求值）、`source_preservation`、模板继承要求
（母版/版式/占位符/主题字体与主题色）与受众时长；与默认配置冲突时**以案例为准**，
无法满足时写入 `exceptions` 并说明取舍。
## 失败模式与处置（逐项有分支，禁止静默失败）

| 情形 | 识别 | 处置 |
|---|---|---|
| PDF 加密 | `needs_pass` | 记 `pdf_encrypted`，不编正文；余下流程用骨架页保交付 |
| 扫描件无文本层 | 文本量 < 120×页数 | 记 `pdf_without_text_layer`，图注定位可能失效，如实标注 |
| 模板打开失败 | 解析异常 | 退回默认母版建稿，记 `template_open_failed` |
| 模板缺正文版式 | 占位符语义扫描 | 用文本框兜底，记 `textbox_fallback` |
| 图表提取失败 | 无图区/无内嵌图 | 标 `schematic: true` 并记 exceptions，**不生成假图** |
| 导出转换器缺失 | 无 soffice/unoconv | 用 pymupdf 渲染同内容 PDF 兜底，记 `no_office_converter` |
| 页数超限/不足 | 与 `total_slides` 比对 | 补附录页或按优先级裁页，断言精确 |
| 字体缺失 | 运行环境探测 | 用等价回退族，记入 exceptions |

## 内容底线（每页必须满足，违反则重写该页）

这是评分真正看的东西：**页面主张、要点、证据、备注的质量**。缺任一项，该页视为未完成。

1. **主张必须是实质论断**：每页 `claim` 是论文里一句**可判断的结论或事实**（含对象、量级或结论方向），
   例：`支架使迁移速度提高 18%（12.4 对 10.5 µm/min）`。
   **禁止占位式标题**：`结果 1（对应 Fig. 2）`、`关键数据（对应 Table 1）`、`本页介绍…`、`Overview`、`Background`。
2. **要点必须带论文里的真实内容**：每个要点写明**方法名 / 样本量 / 数值与单位**（原样引用，不改写、不四舍五入、
   不换算单位）；原文该处没有数字时，写该页引用的图/表编号与结论句。
   **禁止**空泛短语（`重要结果`、`详见论文`、`数据分析`）。
3. **每页必须挂证据**：除封面页与目录页外，每页都要在 `evidence` 里指向论文的 **Fig. N / Table N / 章节 / 具体数据**；
   引用的编号必须与论文一致且**真实存在**（不得虚构编号，不得用不存在的图）。
4. **备注禁止套话**：每条备注必须写清两件事——
   （a）**这页要防的提问**：听众最可能追问的那一个问题；
   （b）**去哪核对**：具体到图/表/章节/页码。
   **禁止** `过渡：…`、`强调：…`、`本页介绍了什么…` 这类空泛句，也禁止复述页面文字。
5. **页序按论证依赖**：问题 → 方法 → 证据（按对结论的支撑关系排序，不按论文出现顺序）→ 结论 → 限制。
6. **只改呈现、不改事实**：数字、单位、图号、方法名、结论表述与论文一致；示意图必须标注"示意"，不得当实验数据。

### 反例对照（写成左边=不合格）

| 不合格 | 合格 |
|---|---|
| claim：`结果 2（对应 Fig. 3）` | claim：`第 30 分钟出现速度峰值，之后回落` |
| bullet：`重要发现` | bullet：`峰值速度 12.4 µm/min（n=328，P<0.05）` |
| notes：`过渡：承接上一页的结论` | notes：`要防的提问：为何选 30 min？→ 核对 Fig. 3 时间轴与 Methods 采样间隔` |
| evidence：留空 | evidence：`Fig. 3, Results, 值=30 min` |

**自检**：若把任一页的 claim 换成编号占位句而信息不损失，说明该页没有实质内容，必须重写。

## 边界（不处理）

- 不做论文精读结论生成、不做科研绘图美化、不做学术写作润色（相邻课题的产物只能作为输入）；
- 不替用户决定汇报策略之外的内容取舍（主线以外想讲的内容由作者要求覆盖）。