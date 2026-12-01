## 24 高风险易混术语：禁止自动等义替换

| 英文术语 A | 英文术语 B | 区别及规范处理 |
|---|---|---|
| reward | return | 单步奖励与累积回报；分别检查定义。 |
| observation | state | 观测未必满足马尔可夫性质，不能假定等于状态。 |
| episode | rollout | episode 是回合；rollout 可是一段轨迹或模型展开。 |
| termination | truncation | 环境终止与外部截断不同，bootstrap mask 需要按设定处理。 |
| offline | off-policy | 前者约束数据获得方式，后者描述行为策略与目标策略关系。 |
| distributional RL | distributed RL | 前者学习回报分布，后者涉及分布式计算。 |
| distribution shift | distributional RL | 分布偏移是问题类型，不是分布强化学习。 |
| in-distribution | in-support | 分布内与支撑集内不能脱离定义直接等同。 |
| unseen action | OOD action | 未在有限数据中出现不代表真实分布密度为零。 |
| observation shift | dynamics shift | 前者变化的是观测生成；后者变化的是状态转移规律。 |
| domain adaptation | domain generalization | 目标域适应信息是否可用需要明确；不能互换。 |
| robustness | generalization | 鲁棒性强调扰动或不确定性下的性能，泛化强调未见数据或环境的表现。 |
| extrapolation error | overestimation bias | 外推误差不必然是正偏差，价值高估是特定方向的偏差。 |
| conservatism | pessimism | 相关但非处处同义；悲观下界、惩罚与策略约束各有定义。 |
| uncertainty | variance | 方差可作为不确定性度量的一部分，不能默认覆盖所有类型的不确定性。 |
| quantile | expectile | 前者与非对称绝对损失有关，后者与非对称平方损失有关。 |
| Bellman residual | TD error | 贝尔曼残差与单样本 TD 误差的对象、期望运算可能不同。 |
| value function | return distribution | 价值函数通常给期望回报；回报分布是随机变量的整个分布。 |
| bootstrapping (TD) | bootstrap resampling | 前者以已有估计构造目标；后者为统计重采样。 |
| baseline (PG) | baseline method | 减方差基线不等于对照方法。 |
| policy evaluation | policy improvement | 前者估计策略性能，后者改变策略。 |
| critic | reward model | critic 通常估计价值；reward model 预测或表示奖励。 |
| reward | cost | 奖励与约束代价不必为彼此的负值。 |
| sample efficiency | computational efficiency | 样本利用效率与计算效率需不同证据。 |
| normalized return | normalized score | 公式、参考值与聚合口径需要一致。 |
| SD | SE / SEM | 描述样本离散程度与估计精度，不可互换。 |
| CI | range / min–max | 置信区间不是最小最大值区间。 |
| IQM | median / IQR | 四分位均值、 中位数与四分位距为不同统计量。 |
| across-seed variability | across-domain variability | 不同随机种子和不同域的变化是不同来源，严禁替换统计口径。 |
| significance | improvement | 有数值提升不代表有统计显著性；significant 须慎用。 |
| invariance | equivariance | 不变性要求变换后不变，等变性允许输出按规则变换。 |
| correlation | causation | 相关性不是因果关系。 |
| lower bound | empirical underestimate | 理论下界需要数学条件与证明，经验低估不是下界。 |
| representation | feature | 表征可能由多种特征构成；不必机械统一。 |
| convergence | performance plateau | 曲线平台不证明数学收敛。 |
| DPO | PPO / RLHF | 原始 DPO 为直接偏好优化，不应写成显式 PPO 强化学习训练。 |

## 25 缩写冲突与首现书写

| 缩写 | 可能含义 | 处理 |
|---|---|---|
| RL | Reinforcement Learning | 强化学习；跨学科语境需消歧。 |
| DRL | Deep Reinforcement Learning; Distributional Reinforcement Learning | 不在同一篇论文用 DRL 同时表示两者。 |
| CMDP | Constrained MDP; Contextual MDP | 根据定义展开。 |
| IQL | Implicit Q-Learning; Independent Q-Learning | 离线 RL / MARL 语境不同。 |
| GPI | Generalized Policy Iteration; Generalized Policy Improvement | 教材 / successor features 语境不同。 |
| BC | Behavior Cloning | 不自动推断任何作者自定义 BC。 |
| AC | Actor–Critic | 网络角色按定义。 |
| DR | Doubly Robust; Domain Randomization 等 | 不能依据缩写猜全称。 |
| RD | Representation Distinction 等 | RD 方法必须引用对应论文。 |
| MAE | Mean Absolute Error; Masked Autoencoder | 实验损失与视觉模型语境不同。 |
| TD | Temporal Difference | 不自动扩写专名 TD3 等。 |
| IS | Importance Sampling | OPE 语境。 |
| MIS | Marginal(ed/ized) Importance Sampling 等 | 核对原文实际写法；常见为 Marginalized Importance Sampling。 |
| IL | Imitation Learning | 与 IRL 区别。 |
| IRL | Inverse Reinforcement Learning | 不等于 invariant RL。 |
| SFT | Supervised Fine-Tuning | 大模型后训练语境。 |
| RTG | Return-to-Go | 是否折扣应按定义。 |
| CVaR | Conditional Value at Risk | 风险度量，应说明尾部与符号约定。 |
| UTD | Update-to-Data | 明确分子分母与计数单位。 |
| CI | Confidence Interval 等 | 统计语境明确置信水平。 |
