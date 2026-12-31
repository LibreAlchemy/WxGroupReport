# 麦田精选 · 微信群月报

Agent 在本地分析微信群导出，生成成员评分榜和可离线阅读的 HTML 月报。

1. **导入**　将导出文件放入 `archives/YYYY-MM/`，告诉 Agent 文件路径、期号和统计范围。
2. **审稿**　在 `output/` 中审阅精修稿 `report_refined.md`，对照全量稿 `report.md` 查漏。如需精简，核对 `report_concise.md` 和删改清单 `report_concise_changes.md`。
3. **定稿**　指定采用的稿件，让 Agent 生成 `output/report_final.html` 并归档。分享前检查昵称、原话和链接参数。

评分规则见 [AGENTS.md](AGENTS.md)。核分时查阅 `output/scores.md` 和周话题参与记录 `output/topic_participation.md`。
