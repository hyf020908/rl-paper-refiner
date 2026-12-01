## 07 离线 RL、数据覆盖、保守性与误差

参考检索入口：[S04](../bibliography.md#s04), [S05](../bibliography.md#s05), [S06](../bibliography.md#s06), [S13](../bibliography.md#s13), [S14](../bibliography.md#s14), [S15](../bibliography.md#s15), [S16](../bibliography.md#s16), [S17](../bibliography.md#s17), [S18](../bibliography.md#s18), [S53](../bibliography.md#s53)。

| English term | 推荐中文 | 缩写、变体或用法提示 |
|---|---|---|
| static dataset | 静态数据集 | — |
| fixed dataset | 固定数据集 | — |
| logged data | 日志数据 | 历史记录数据 |
| logged dataset | 日志数据集 | — |
| historical data | 历史数据 | — |
| offline dataset | 离线数据集 | — |
| behavior data | 行为数据 | — |
| expert data | 专家数据 | — |
| suboptimal data | 次优数据 | — |
| mixed-quality data | 混合质量数据 | — |
| dataset composition | 数据集构成 | — |
| data quality | 数据质量 | — |
| data coverage | 数据覆盖 | — |
| state coverage | 状态覆盖 | — |
| action coverage | 动作覆盖 | — |
| state-action coverage | 状态-动作覆盖 | — |
| full coverage | 完全覆盖 | — |
| partial coverage | 部分覆盖 | — |
| support | 支撑集 | 概率分布语境，也译支持集 |
| support mismatch | 支撑集不匹配 | — |
| support constraint | 支撑集约束 | — |
| support estimation | 支撑集估计 | — |
| in-support action | 支撑集内动作 | — |
| out-of-support action | 支撑集外动作 | — |
| in-distribution action | 分布内动作 | — |
| out-of-distribution action | 分布外动作 | OOD action |
| unseen action | 未见动作 | 不必然等于严格意义支撑集外 |
| unseen state | 未见状态 | — |
| out-of-distribution sample | 分布外样本 | OOD sample |
| out-of-distribution data | 分布外数据 | — |
| distribution shift | 分布偏移 | distributional shift 同义写法，勿与 distributional RL 混淆 |
| dataset shift | 数据集偏移 | — |
| state distribution shift | 状态分布偏移 | — |
| action distribution shift | 动作分布偏移 | — |
| state-action distribution shift | 状态-动作分布偏移 | — |
| policy mismatch | 策略不匹配 | — |
| extrapolation error | 外推误差 | — |
| bootstrapping error | 自举误差 | — |
| bootstrapping error accumulation | 自举误差累积 | — |
| error propagation | 误差传播 | — |
| error accumulation | 误差累积 | — |
| compounding error | 累积误差 | 强调逐步放大或叠加，非单一严格定义 |
| value estimation error | 价值估计误差 | — |
| value estimation bias | 价值估计偏差 | — |
| value function regularization | 价值函数正则化 | — |
| conservative value estimation | 保守价值估计 | — |
| conservative Q-function | 保守 Q 函数 | — |
| conservative Q-learning | 保守 Q 学习 | CQL，方法专名见第 23 节 |
| conservative regularization | 保守正则化 | — |
| conservative penalty | 保守惩罚项 | — |
| conservatism | 保守性 | — |
| pessimism | 悲观性 | 离线 RL 理论常用术语 |
| pessimistic value estimation | 悲观价值估计 | — |
| pessimistic MDP | 悲观 MDP | — |
| pessimistic Q-learning | 悲观 Q 学习 | — |
| uncertainty penalty | 不确定性惩罚项 | — |
| policy constraint | 策略约束 | — |
| behavior regularization | 行为正则化 | behavioral regularization 亦见文献 |
| policy regularization | 策略正则化 | — |
| policy divergence | 策略散度 | — |
| behavior cloning | 行为克隆 | BC |
| advantage-weighted regression | 优势加权回归 | AWR |
| advantage-weighted behavior cloning | 优势加权行为克隆 | — |
| weighted behavior cloning | 加权行为克隆 | — |
| policy extraction | 策略提取 | — |
| implicit policy | 隐式策略 | — |
| explicit policy | 显式策略 | — |
| in-sample learning | 样本内学习 | — |
| in-sample action | 样本内动作 | — |
| out-of-sample action | 样本外动作 | — |
| expectile regression | 期望分位数回归 | expectile 与 quantile 不同；译法不一，建议保留英文 |
| asymmetric squared loss | 非对称平方损失 | — |
| expectile | 期望分位数 | 亦称期望分位点；保留英文 |
| concentrability coefficient | 集中性系数 | 亦译可集中性系数；无唯一译名 |
| concentrability assumption | 集中性假设 | 保留英文 |
| single-policy concentrability | 单策略集中性 | 保留英文 |
| coverage assumption | 覆盖假设 | — |
| realizability assumption | 可实现性假设 | — |
| Bellman completeness | 贝尔曼完备性 | — |
| Bellman closedness | 贝尔曼封闭性 | — |
| completeness assumption | 完备性假设 | — |
| safe policy improvement | 安全策略改进 | — |
| baseline policy | 基线策略 | — |
| suboptimality gap | 次优性差距 | — |
| performance gap | 性能差距 | — |
| return-conditioned policy | 回报条件策略 | — |
| sequence modeling | 序列建模 | — |
| return conditioning | 回报条件化 | — |
| trajectory stitching | 轨迹拼接 | — |
| reward relabeling | 奖励重标记 | — |
| policy pretraining | 策略预训练 | — |
| online fine-tuning | 在线微调 | — |
| offline pretraining | 离线预训练 | — |
| dataset support | 数据集支撑集 | — |
| behavior policy estimation | 行为策略估计 | — |
| action distribution | 动作分布 | — |
| policy distribution | 策略分布 | — |
| conservative objective | 保守目标函数 | — |
| pessimistic policy optimization | 悲观策略优化 | — |
| model-based offline reinforcement learning | 基于模型的离线强化学习 | — |
| model-free offline reinforcement learning | 无模型离线强化学习 | — |
| offline policy optimization | 离线策略优化 | — |
| offline policy improvement | 离线策略改进 | — |
| action-value estimation | 动作价值估计 | — |
| Q-function approximation | Q 函数逼近 | — |
| behavior policy constraint | 行为策略约束 | — |
| single-policy coverage | 单策略覆盖 | — |
| data distribution | 数据分布 | — |
| action selection | 动作选择 | — |
