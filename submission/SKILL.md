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

## 页级金标准与对照留痕（评分可核验性 / 增益证据 / 生态复用的落点）

1. **页级金标准**：每案例必产出 `work/gold_pages.json`，结构：
   `[{"page":1,"claim":"一页一句主张","kind":"title|question|method|evidence|conclusion|limitation",
     "evidence":[{"type":"figure|table|section|data","ref":"Fig. 3","location":"p.7 §2.3",
                  "values":["…"],"unit_notes":"…"}],
     "notes":"过渡/强调/被问时的补充证据","template":"版式与槽位说明"}]`
   - 页级金标准是"他人逐页核对并复跑"的依据；`evidence.ref` 必须与论文实际编号一致；
   - 每页 evidence 必须指向论文图/表/章节/数据（不依据文件名臆断）；
2. **对照留痕**：每案例必产出 `work/ab_record.md`，逐页记录本稿相对"基础做法"的修正动作，
   格式：`| 页 | 基础做法的典型问题 | 本稿处置 |`（如：Fig.3 引用修正 / n=328 数值保留 /
   页脚模板继承 / 溢出处置）；逐页条目仅记本稿真实处置，不夸大。
3. 金标准与对照记录路径连同输入 SHA、工具版本、版本记录一并写入 `result.json.evidence`。

## 边界（不处理）

- 不做论文精读结论生成、不做科研绘图美化、不做学术写作润色（相邻课题的产物只能作为输入）；
- 不替用户决定汇报策略之外的内容取舍（主线以外想讲的内容由作者要求覆盖）。