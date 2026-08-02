# 伤寒论 Skill 包 (Shanghan Lun Skills)

把《伤寒论》(张仲景原著 + Ni Haixia（倪海厦）人纪) 蒸馏成 **14 个可调用的 AI skills** — 用 cangjie-skill / RIA-TV++ 流水线生成。

这不是书摘, 是一套面向 agent 执行的**辨证决策工具包**: 每个 skill 是一个方法论模块, 带触发条件、可执行步骤、真实案例、失败模式和边界。适合用来回答:

- 这个发烧/感冒病到哪一步了, 该往哪个方向治?
- 表证和里证同时出现, 先治哪个?
- 这人能不能发汗? 什么时候才能攻下?
- 口渴到底是五苓散还是白虎汤的问题?
- 久治不愈的病, 是不是瘀血?
- 治错了怎么补救? 病人还有救吗?

## 技能列表 (14 个)

| slug | 主题 |
|---|---|
| [`liujing-diagnosis`](./liujing-diagnosis/SKILL.md) | 六经辨证定位法 |
| [`zhuzheng-fangzheng`](./zhuzheng-fangzheng/SKILL.md) | 抓主证·方证对应 |
| [`biaoli-order`](./biaoli-order/SKILL.md) | 表里先后与治疗次序 |
| [`hanfa-safety`](./hanfa-safety/SKILL.md) | 发汗可行性评估 |
| [`gongxia-timing`](./gongxia-timing/SKILL.md) | 攻下时机与禁忌 |
| [`chengqi-triage`](./chengqi-triage/SKILL.md) | 三承气汤鉴别 |
| [`yangming-heat`](./yangming-heat/SKILL.md) | 阳明经热腑热分流 |
| [`jiuni-recovery`](./jiuni-recovery/SKILL.md) | 误治救逆流程 |
| [`fuzhen`](./fuzhen/SKILL.md) | 腹诊虚实与少腹痛四分类 |
| [`shuiyin`](./shuiyin/SKILL.md) | 渴·小便·水饮鉴别 |
| [`yuxue-checklist`](./yuxue-checklist/SKILL.md) | 瘀血排查清单 |
| [`weiqi-prognosis`](./weiqi-prognosis/SKILL.md) | 胃气存亡与危候预后 |
| [`hanzheng-ladder`](./hanzheng-ladder/SKILL.md) | 寒证阶梯选方 |
| [`jingfang-operation`](./jingfang-operation/SKILL.md) | 经方煎服与将息 |

## 安装

发布到 GitHub 后, 支持 `npx skills` 的环境可直接安装:

```bash
npx skills add <your-github-owner>/<repo-name>
```

或手动复制需要的 skill 目录到宿主 skills 目录 (如 `~/.agents/skills/` / `~/.codex/skills/` / `.claude/skills/`)。

## 使用示例

安装后, 在 Claude Code / Codex / Cursor 里直接问:

- "感冒没好又拉肚子, 先治哪个?" → 触发 `biaoli-order`
- "喉咙干燥的人感冒了能不能发汗?" → 触发 `hanfa-safety`
- "便秘肚子不胀, 该用哪个承气汤?" → 触发 `chengqi-triage`
- "这病治了半年不好, 是不是瘀血?" → 触发 `yuxue-checklist`

## 文档

- [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md) — 整书理解 (阶段 0)
- [INDEX.md](./INDEX.md) — 技能地图 + 依赖引用图
- [DIGEST.md](./DIGEST.md) — 精华长文 (不读全书看这篇)
- [GLOSSARY.md](./GLOSSARY.md) — 术语词典
- [candidates/](./candidates/) + [rejected/](./rejected/) — 提取与筛选审计轨迹

## 质量与测试

- 169 条候选经过三重验证 (跨域佐证 / 预测力 / 独特性), 通过 14 个
- 每个 skill 附带 `test-prompts.json` (darwin-skill 兼容) 和 `test-results.md`
- 独立评审员盲测: **92/92 (100%) 通过** (含跨 skill 混淆诱饵测试)

## 生成方式

- 流水线: [cangjie-skill](https://github.com/kangarooking/cangjie-skill) / RIA-TV++
- 来源文本: 网友手打整理的《伤寒论》简体横版 (含 Ni Haixia（倪海厦）人纪)
- 可接入 [darwin-skill](https://github.com/kangarooking/darwin-skill) 自动进化: `darwin evolve books/shanghanlun/`

## 版权声明

- 《伤寒论》原文为东汉时期 (约公元 200 年) 张仲景所著古籍, 已进入公共领域, 可自由学习与引用。
- 本仓库中的 **倪海厦 (Ni Haixia) 人纪讲解内容** 整理自网络流传的人纪课程文本, **版权归原作者/相关版权方所有**, 本仓库仅用于**个人学习与研究**:
  - 请勿将讲解内容用于任何商业用途;
  - 请勿删除或篡改内容出处;
  - 二次传播请注明来源, 并遵守原作者/相关版权方的要求。
- 仓库代码与组织结构按 MIT 许可发布 (见 [LICENSE](./LICENSE)), 但 MIT 许可**不涵盖**倪海厦讲解内容, 不构成对上述内容版权的转授。
- 下载、安装或使用本仓库任何内容, 即表示您已阅读并同意以上条款; 不同意请勿使用。

## 医疗免责声明 (重要, 请务必阅读)

- 本仓库所有内容均为**古典中医方法论整理, 仅供学习与研究参考, 不是医疗建议, 更不是处方**。
- 中医辨证需要结合体质、脉象、病史等综合判断, 同一症状在不同人身上可能对应完全不同的治法。**请勿根据本仓库内容自行诊断、自行用药或替代正规医师的诊疗。**
- 如您或家人出现身体不适, 尤其是**急症、重症、持续高热、呼吸困难、剧烈疼痛**等情况, 请**立即前往正规医院就医**, 不要因参考本内容而延误治疗。
- 书中涉及的 **附子、硫磺、铅丹 (含铅)、巴豆** 等药物具有明显毒性或偏性, 现代用法、剂量与禁忌和古籍记载差异很大, **必须在专业中医师指导下使用**, 普通人切勿自行尝试。
- 使用 AI (如 Claude / Codex 等) 调用本仓库技能生成的回答, 同样**仅作学习参考**, 不构成医疗意见, 请以正规医疗机构的诊断与治疗为准。
- 作者与维护者不对任何人因使用本仓库内容造成的直接或间接损失承担责任。

## License

[MIT](./LICENSE)
