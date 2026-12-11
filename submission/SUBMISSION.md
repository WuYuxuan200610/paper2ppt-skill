# SUBMISSION.md

## 好任务
把论文变成能进真实科研流程的学术汇报 PPT：问题→方法→证据→结论的主线，一页一主张，
主张背后挂具体图/表/章节/数据，在给定模板里可打开、可播放、可编辑。现有 Agent 最常见失败是
"看着像 PPT 却进不了流程"：段落整段上墙、图表编号与正文引用错位、示意图当数据、数字单位被
改写、模板被覆盖、导出崩版。本 Skill 把"从论文提取主线—组织页结构—保留证据映射—生成可讲解
演示"这条链路做成可复跑的规则与检查，而不是把段落切行。

## 好作品
入口 `/app/submission/SKILL.md`，六阶段：读取材料 → 主线抽取(outline.json) → 页结构与证据
映射(pages.json) → 生成示稿(build_pptx.py, python-pptx) → 机器证据检查(check_evidence.py：
编号/数值/单位/要点数/备注去重/示意标注) → 渲染预览与交付(源文件+PDF/PNG+版本记录+result.json
含 case_id/output_contract/status/uncertainties)。`rules/paper2ppt-rules.md` 定义七类底线；
`config/skill.yaml` 提供页数/要点/备注重叠参数。显式覆盖题面点名的三个创新方向：图表定位与页级
引用（pages.json.evidence 结构化）、模板占位符约束（不覆盖主题、溢出按 换行→精简→拆页 处理）、
讲解备注与页面内容分离（n-gram 重叠<40% 检查）。对 PDF 抽取、python-pptx 缺失等异常有降级与
如实记录路径。

## 好效果（如实）
本地用一份合成论文样例（含 Fig.1-3、Table 1、数值与单位、结论与限制）端到端跑通六阶段：- extract_doc 抽取文本/图表编号/数值成功；check_evidence --strict 错误级全部通过，warning 逐条核对；- build_pptx 生成 12 页可编辑 .pptx（本机装 python-pptx 验证），备注重叠率全部 <0.4；- 人工对照：主线不按段落顺序、引用的 Fig/Table 均真实存在、数值单位与原文一致、示意已标注。- ### 内容正确性自证（synthetic 样例）
本地合成样例的量化记录：5 页稿引用 Fig.1/2/3 与 Table.1（均真实存在），页面出现的数值与单位
（12.4 um/min、18%、n=328、30 min、95% CI [8,27]）均在抽取文本中可定位；页序按
问题→方法→证据→结论；五类页齐备且页数不超上限。以上为合成样例自证，非官方案例结果。
限制：未在官方 3 个固定案例与隐藏评测器上运行过（需平台实测）；PDF 若为扫描件仅依赖 pymupdf 文本层能力，抽取失败会如实标记不确定，不编造正文。

### 交付契约与预算适配（v4）
- 新增 `scripts/finalize_result.py`：运行时读取案例 `output_contract`，**逐字生成**契约字段的
  `result.json`（不再自造字段名），缺字段显式记入 `exceptions`；
- 新增 `scripts/export_pdf.py`：LibreOffice/unoconv/pdftoppm 优先，真实产出 PDF+PNG 预览，
  无转换器时写明确异常记录而非静默缺失；
- SKILL 顶部新增"交付纪律"：64 请求 / 900 秒 / 单响应 16384 tokens 预算内，15 次请求内先落
  可用 pptx 与合规 result.json，禁止从头重来（对应运行契约的 save-partial-early 要求）。
