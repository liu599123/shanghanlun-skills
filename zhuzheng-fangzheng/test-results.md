# 抓主证·方证对应 — 压力测试结果 (阶段 4 产出)

- **skill**: zhuzheng-fangzheng
- **测试日期**: 2026-08-02
- **测试方式**: 独立评审员盲测 (仅提供全部 14 个 skill 的 name + description, 不提供内部内容)
- **测试用例**: 6 条 (should_trigger + should_not_trigger + edge_case, darwin 兼容格式)
- **通过率**: 100% (6/6)
- **最低要求**: 80% (minimum_pass_rate: 0.8)
- **结论**: 全部通过 ✅ 无需回炉

## 测试内容

- should_trigger: 正面场景是否被正确激活
- should_not_trigger: 诱饵 (含同书兄弟 skill 的跨 skill 混淆测试) 是否被正确拒绝
- edge_case: 边界模糊场景是否做出合理判断 (含"应调用但结论为不适用"的边界收敛)

## 失败分析

无失败用例。边界场景 (如"没有满/实证据时三承气均不适用""普通手足冷未过腕踝不构成四逆") 均按预期收敛, 说明 description 中的"不适用于"声明有效。

## 审计

- 测试材料: `work/blind-round-*-v2.txt` + `work/blind-test-answers.json`
- 可接入 darwin-skill 自动进化
