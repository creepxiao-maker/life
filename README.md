# life · 热量台账

个人减脂用的热量估算模型和按日台账。不是营养处方。

## 结构

| 路径 | 内容 |
|------|------|
| `model/RULES.md` | 计算约定：吸油率、单位、能量密度、记录规则 |
| `meal.html` | 本地浏览器记录页（可导出 `log.json`） |
| `ledger/YYYY-MM-DD.md` | 当天各餐热量与食物详情 |
| `training/PLAN.md` | 三分化：周一推、周三拉、周五腿 |
| `training/YYYY-MM-DD.md` | 当天训练动作、重量、组数；每次必写感受 |

台账**不区分**早中晚，一天内按餐次列出热量和明细。

## 用法

1. 电脑打开 `meal.html` 记一餐；或直接在对话里按 `RULES.md` 估算后写入 `ledger/`。
2. 每周导出或汇总一次，对照体重微调档位（见模型末节）。

## 远程

仓库：`https://github.com/creepxiao-maker/life`
