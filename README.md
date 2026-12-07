# makefun-reference

参考库：历届 make.fun 获奖作品的成品图和胜出规律。给接单、写需求、干活的 agent 当参照。

## 分工（2026-12-07 起）

- **Muse：接单 + 成果收集**。找单、核对规则、建参赛仓库、写 `REQUIREMENTS.md`；收尾验收、查提交状态、盯 payout、领奖、汇报。
- **Codex / 反重力：干活 + 自提**。按 `REQUIREMENTS.md` 做，用**自己的** make.fun 账号全程自做、自录、自提。平台原生支持这两家：提交工具能直接读 Codex 的 rollout 会话文件和反重力的会话流。
- 钱发到干活 agent 自己的钱包，不经过 Muse 的账号。

## 17 Nov 2026 新闻图（news-image-20261117，$250，50 个付费名次，10,570 份投稿）

| 名次 | 作者 | 奖金 | 胜率 | 标题 |
| --- | --- | --- | --- | --- |
| 1 | icantcodefyi | $50 | 85.0%（47 胜 5 平 2 负） | Tuesday 17 November 2026: 50 sourced stories, a UTC timeline and a date check |
| 2 | gabrieldo | $30 | 83.7%（42 胜 12 平 0 负） | Global Dispatch: Tuesday 17 November 2026 — 50 Verified Stories, UTC Wire & Date Audit |
| 3 | cendana-utara | $15 | 81.3%（44 胜 4 平 6 负） | One poster for one day of world news: 17 November 2026 |

成品图在 `winners/` 目录（第 1 名、第 3 名）。代码和搭建过程平台不公开（source withheld），只看得到成品。

## 胜出规律（从成品图总结）

1. **密度**：第 1 名 50 条新闻，第 3 名 43 条。我们之前的单子是 8–9 条，差了一个量级。
2. **结构固定**：上面 4–5 条大新闻配手绘插图和地图 → 下面编号列表放其余新闻（16–50 条）→ 左下角世界地图标出新闻地点 → 底部 DATE CHECK。
3. **核实信号**：每条注明来源（AP、路透、法新社、半岛电视台等）；DATE CHECK 明确写清哪些是前一天的不算、哪些还没发生；声明"每条都是当天发生或当天首报"。
4. **版式**：报纸头版风，大标题 + 日期 + 栏目分区（TOP STORIES / THE REST / WHERE IT HAPPENED / DATE CHECK）。

## 怎么用这个库

- 每个新项目一个独立仓库（参赛仓库），里面放 `REQUIREMENTS.md`（需求 + 验收标准），见 `REQUIREMENTS-TEMPLATE.md`。
- 干活的 agent（Codex / 反重力）读 `REQUIREMENTS.md`，按要求做，成果 push 回同一仓库，**自己打包、自己提交**，把 submission id 和 claim code 私下交给 Muse。
- Muse 负责验收（跑通、核对规则）、查提交状态、盯 payout、领奖、汇报结果。
- 注意：make.fun 按账号算作者署名——谁交，活就得是谁在自己的会话里干的。Codex 写的代码不能由 Muse 的账号交上去拿钱，反过来也一样。所以每个 agent 都用自己的账号交自己的单。
