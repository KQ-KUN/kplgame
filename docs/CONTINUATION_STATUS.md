# 双游戏接入状态
更新：2026-12-15
规划分支 plan/2026-12-handoff；原平台 main 头 2b339bbf4421a029c32b1bdeb6daba13afc2504d；此为 GitHub 开发头，不等于本次线上实测。
现行 config/games.json 仅2K、Guessing、Link、Merge、Coin启用。两新游戏未注册、未部署。本轮不改主分支或生产配置。
| ID | 状态 | 依赖 |
|---|---|---|
| H01 | TODO | 游戏仓独立复跑 |
| H02 | TODO | H01 |
| H03 | TODO | 卡册正式候选、用户批准 |
| H04 | TODO | H03 |
| H05 | TODO | H04 |
| H06 | TODO | 王朝纪元正式候选、授权来源可用 |
| H07 | TODO | H06、用户批准 |
| H08 | TODO | H07 |
| H09 | TODO | 已发布游戏 |
下一任务：H01，核对对应游戏的实际候选SHA、路径和构建方式；在正式候选前允许本地预演，不启用注册、不写生产 main。若当前工作仅为游戏开发，先回游戏仓推进 D01 或 C01。
记录模板：ID / 状态 / 游戏SHA / 平台SHA / 之前的已验收生产SHA及refs / 命令与结果 / CI run / 云任务状态 / release-meta / smoke / 截图 / 待核实 / 下一任务。任何阶段未知须标未知。
