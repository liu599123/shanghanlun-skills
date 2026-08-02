# 《伤寒论》(Ni Haixia（倪海厦）人纪) — Skill Index

> 本书由 cangjie-skill 蒸馏, 共产出 **14** 个 skills。
> 处理时间: 2026-08-02

## 关于这本书

- **作者**: 张仲景 (原著, 东汉) / 倪海厦 (白话讲解)
- **一句话主旨**: 以六经辨证为纲, 通过"症状群 → 判断表里寒热虚实 → 选对应经方"的决策链, 做正确及时的处方决策并识别误治救逆。
- **整书理解**: 见 [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
- **精华长文** (不读全书看这篇): [DIGEST.md](./DIGEST.md)
- **术语词典**: [GLOSSARY.md](./GLOSSARY.md)

---

## Skill 列表 (按主题分组)

### 定位与总纲

- [`liujing-diagnosis`](./liujing-diagnosis/SKILL.md) — 先判断病在六经哪一层 (太阳/阳明/少阳/太阴/少阴/厥阴), 定治法方向
- [`zhuzheng-fangzheng`](./zhuzheng-fangzheng/SKILL.md) — 抓主证: 从症状群中锚定"决定性少数", 一个证对一个方
- [`biaoli-order`](./biaoli-order/SKILL.md) — 表里同病时先处理谁 (先表后里/里虚先温里/里实先解表)

### 治法安全与时机

- [`hanfa-safety`](./hanfa-safety/SKILL.md) — 发汗可行性评估: 9+ 条"不可发汗"禁忌清单
- [`gongxia-timing`](./gongxia-timing/SKILL.md) — 攻下时机与禁忌: 什么时候才能攻、什么时候攻了会出事
- [`jingfang-operation`](./jingfang-operation/SKILL.md) — 经方煎服与将息: 剂量、煎法、服药禁忌、病后调养

### 阳明与攻下

- [`yangming-heat`](./yangming-heat/SKILL.md) — 阳明经热 vs 腑热分流: 白虎汤还是承气汤
- [`chengqi-triage`](./chengqi-triage/SKILL.md) — 三承气汤鉴别: 调胃/小/大承气 + 腹部压痛定位

### 临床鉴别

- [`fuzhen`](./fuzhen/SKILL.md) — 腹诊虚实 (喜按/拒按) 与少腹痛四分类 (水/血/热/冷结)
- [`shuiyin`](./shuiyin/SKILL.md) — 渴·小便·水饮鉴别: 五苓散 vs 白虎汤的"渴"
- [`yuxue-checklist`](./yuxue-checklist/SKILL.md) — 瘀血排查清单: 久病不愈必查 (六征)

### 救逆与预后

- [`jiuni-recovery`](./jiuni-recovery/SKILL.md) — 误治救逆流程: 误汗误下误吐后重新辨证补救
- [`weiqi-prognosis`](./weiqi-prognosis/SKILL.md) — 胃气存亡与危候预后: 手足温/脉有根判断生死趋势
- [`hanzheng-ladder`](./hanzheng-ladder/SKILL.md) — 寒证阶梯选方: 吴茱萸汤 → 理中汤 → 四逆汤分级

---

## 引用图

```mermaid
graph LR
    liujing[liujing-diagnosis] -->|depends-on| yangming[yangming-heat]
    liujing -->|depends-on| weiqi[weiqi-prognosis]
    liujing -->|depends-on| hanzheng[hanzheng-ladder]
    yangming -->|depends-on| gongxia[gongxia-timing]
    gongxia -->|depends-on| chengqi[chengqi-triage]
    chengqi ===>|composes-with| jingfang[jingfang-operation]
    yangming -.->|contrasts-with| shuiyin[shuiyin]
    chengqi -.->|contrasts-with| gongxia
    hanfa[hanfa-safety] ===>|composes-with| biaoli[biaoli-order]
    hanfa -.->|contrasts-with| jingfang
    biaoli -->|depends-on| gongxia
    weiqi ===>|composes-with| jiuni[jiuni-recovery]
    hanzheng -.->|contrasts-with| weiqi
    hanzheng ===>|composes-with| jiuni
    zhuzheng[zhuzheng-fangzheng] -->|depends-on| chengqi
    fuzhen[fuzhen] ===>|composes-with| chengqi
    yuxue[yuxue-checklist] ===>|composes-with| fuzhen
```

图例:
- `-->`  depends-on
- `-.->` contrasts-with
- `===>` composes-with

---

## 推荐学习顺序

(从依赖图的叶子节点开始, 向上)

1. **liujing-diagnosis** — 最基础, 先学会给病定位
2. **zhuzheng-fangzheng** — 定位后再学抓主证、方证对应
3. **biaoli-order / hanfa-safety** — 治疗次序与发汗安全性 (防错层)
4. **gongxia-timing / yangming-heat / chengqi-triage** — 攻下链路 (阳明热证完整决策链)
5. **shuiyin / fuzhen / yuxue-checklist** — 临床鉴别三件套
6. **hanzheng-ladder / weiqi-prognosis / jiuni-recovery** — 三阴危候与救逆
7. **jingfang-operation** — 最后学煎服操作细节, 让前面所有方子"吃对"

---

## 安装使用

本目录是构建产物。要让 agent 真正调用, 把 skill 目录复制到宿主的 skills 目录 (例如 `~/.agents/skills/` 或 `~/.codex/skills/`), 或在支持 `npx skills` 的环境里发布后:

```bash
# 从本仓库发布到 GitHub 后, 用户可直接安装:
npx skills add <your-github-owner>/<repo-name>
```

---

## 接入 darwin-skill

所有 skill 均带有 `test-prompts.json` (darwin-skill 兼容格式), 可直接接入自动进化:

```
darwin evolve books/shanghanlun/
```

---

## 审计轨迹

- 候选单元池: [candidates/](./candidates/)
- 被淘汰的候选 (含原因): [rejected/](./rejected/)
- BOOK_OVERVIEW: [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
