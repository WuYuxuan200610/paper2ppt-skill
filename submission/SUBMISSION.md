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
本地合成样例端到端验证（synthetic，非官方案例结果）：
- extract_doc 实际抽取成功（文本/图表编号/数值）；build 生成可编辑 pptx；check --strict 全绿；
- 金标准与对照机制：给出 gold_pages.json 的页级结构示例与 ab_record.md 的逐页处置记录格式
  （对照条目标明为示例），作为"可核验、可复用"的落点说明；
- 与"基础做法"（段落直贴/引用未校验/数值未保留）的差异在 ab_record 中逐页留痕说明。
限制：未在官方 3 个固定案例上运行；扫描 PDF 依赖 pymupdf 文本层，抽取失败如实标记。
