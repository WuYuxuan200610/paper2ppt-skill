# paper2ppt — 论文转学术 PPT（Agentic Science Playground 参赛作品）

将论文组织成"主线成立、页序可讲、证据可回查、模板可打开可编辑"的学术汇报。
见 `SKILL.md`（入口）、`rules/paper2ppt-rules.md`（七类底线）、`scripts/`（抽取/生成/证据检查/
输出校验）、`config/skill.yaml`（参数）。

## 快速使用
1. 放入论文材料 + `case.json`（含 output_contract）；
2. `python3 scripts/extract_doc.py --input <paper> --out work/extract.json`；
3. 依据 SKILL.md Phase 1-2 生成 `outline.json`/`pages.json`；
4. `python3 scripts/build_pptx.py --pages work/pages.json --out output/presentation.pptx`；
5. `python3 scripts/check_evidence.py ... --strict`（error 级必须清零）；
6. 渲染预览并产出 `result.json`（case_id + output_contract + status/uncertainties）。

依赖：Python 3；可选 pymupdf（PDF 文本层）、python-pptx（生成示稿）。缺失时走降级路径并如实记录。

License: MIT

## 预算与契约（重要）
运行预算 64 请求 / 900 秒 / 单响应 16384 tokens；先交付、再打磨。
- `python3 scripts/finalize_result.py --case /input/case.json --payload /app/work/result_payload.json --out /app/output/result.json`
  （按案例 output_contract 逐字生成字段）
- `python3 scripts/export_pdf.py --pptx /app/output/presentation.pptx --outdir /app/output --png`
