## 26 论文专业表达搭配（普通英文表达，不是新增技术术语）

下表覆盖不同研究范式，仅在原文事实与数学定义支持时采用，不构成写作模板。

| 意图 | 推荐表达 | 使用约束 |
|---|---|---|
| 最大化期望折扣回报 | maximize the expected discounted return | 与实际目标一致。 |
| 估计价值函数 | estimate a value function | 区分估计与优化。 |
| 根据策略采样轨迹 | sample trajectories from the policy | 说明采样过程。 |
| 平衡探索与利用 | balance exploration and exploitation | 不暗示最优权衡。 |
| 使用经验回放 | use experience replay | 与实际采样方案一致。 |
| 降低梯度估计的方差 | reduce the variance of the gradient estimator | 需有理论或实验依据。 |
| 从固定数据集学习策略 | learn a policy from a fixed dataset | 不暗示在线训练交互。 |
| 缓解价值高估 | mitigate value overestimation | 不等于消除全部误差。 |
| 缓解分布偏移的影响 | mitigate the effects of distribution shift | 明确偏移对象。 |
| 学习环境动力学模型 | learn a model of the environment dynamics | 区分预测目标与真实动力学。 |
| 在学习到的模型中规划 | plan using the learned model | 明确规划方法。 |
| 学习状态表征 | learn state representations | 区分状态和观测。 |
| 在未见任务上评估 | evaluate on unseen tasks | 明确训练、验证和测试划分。 |
| 在安全约束下优化策略 | optimize the policy subject to safety constraints | 明确约束形式。 |
| 实现集中式训练和分散式执行 | use centralized training with decentralized execution | 区分训练与执行的信息访问权限。 |
| 从专家示范中学习 | learn from expert demonstrations | 不擅自假设示范质量。 |
| 根据偏好学习奖励模型 | learn a reward model from preferences | 与实际偏好数据和目标一致。 |
| 建立遗憾上界 | establish an upper bound on regret | 仅在具备证明时使用。 |
| 在相同预算下比较 | compare under the same budget | 说明计量单位及可比条件。 |
| 汇报多次独立运行的结果 | report results across independent runs | 以实际实验记录为准。 |
| 量化统计不确定性 | quantify statistical uncertainty | 明确统计量与计算方式。 |
| 开展消融实验 | conduct an ablation study | 明确变体与控制条件。 |
| 分析超参数敏感性 | analyze sensitivity to hyperparameters | 需要实际实验支持。 |
| 经验观察 | empirically observe / find that | 不升级为理论结论。 |
| 结果显示 | the results indicate / suggest that | 根据证据强度选择表达。 |
| 相比基线在某指标上取得提升 | improve upon the baseline in terms of [metric] | 指明指标和比较条件。 |
| 分析局限 | identify limitations under [condition] | 保留已知局限及不利结果。 |
