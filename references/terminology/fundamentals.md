## 01 基础概念与序贯决策

参考检索入口：[S01](../bibliography.md#s01), [S02](../bibliography.md#s02), [S03](../bibliography.md#s03)。

| English term | 推荐中文 | 缩写、变体或用法提示 |
|---|---|---|
| reinforcement learning | 强化学习 | RL |
| agent | 智能体 | — |
| environment | 环境 | — |
| agent–environment interaction | 智能体与环境的交互 | — |
| sequential decision-making | 序贯决策 | 亦称序列决策 |
| state | 状态 | — |
| observation | 观测 | 不一定等于状态 |
| action | 动作 | — |
| reward | 奖励 | 单步信号；亦称奖赏 |
| return | 回报 | 累积奖励，不等于单步奖励 |
| reward signal | 奖励信号 | — |
| reward function | 奖励函数 | — |
| policy | 策略 | — |
| value function | 价值函数 | 亦称值函数 |
| state-value function | 状态价值函数 | V-function |
| action-value function | 动作价值函数 | Q-function；亦称状态-动作价值函数 |
| advantage function | 优势函数 | — |
| state space | 状态空间 | — |
| observation space | 观测空间 | — |
| action space | 动作空间 | — |
| state–action pair | 状态-动作对 | — |
| transition | 转移 | 亦可指一条转移样本 |
| transition probability | 转移概率 | — |
| transition kernel | 转移核 | — |
| transition dynamics | 转移动力学 | 亦称状态转移动态 |
| transition function | 转移函数 | — |
| initial state distribution | 初始状态分布 | — |
| trajectory | 轨迹 | — |
| episode | 回合 | 亦译幕、情节；不要自动等同 rollout |
| rollout | 轨迹采样；展开 | 语境决定，模型 rollout 常译模型展开 |
| time step | 时间步 | — |
| terminal state | 终止状态 | — |
| absorbing state | 吸收状态 | — |
| termination | 终止 | — |
| truncation | 截断 | 时间上限截断不必然为环境终止 |
| time limit | 时间上限 | — |
| horizon | 时域；决策时域 | 也可指步数上限 |
| finite horizon | 有限时域 | — |
| infinite horizon | 无限时域 | — |
| effective horizon | 有效时域 | — |
| episodic task | 回合式任务 | — |
| continuing task | 持续性任务 | — |
| discount factor | 折扣因子 | γ |
| discounted return | 折扣回报 | — |
| undiscounted return | 无折扣回报 | — |
| cumulative reward | 累积奖励 | — |
| expected return | 期望回报 | — |
| average reward | 平均奖励 | 通常指长期单位时间平均奖励 |
| reward-to-go | 未来累积奖励 | 按定义决定是否折扣；勿与单步奖励混淆 |
| optimal policy | 最优策略 | — |
| optimal value function | 最优价值函数 | — |
| stationary policy | 平稳策略 | 亦称定常策略 |
| nonstationary policy | 非平稳策略 | — |
| deterministic policy | 确定性策略 | — |
| stochastic policy | 随机策略 | — |
| parameterized policy | 参数化策略 | — |
| Markov property | 马尔可夫性质 | — |
| Markov chain | 马尔可夫链 | — |
| Markov reward process | 马尔可夫奖励过程 | MRP |
| Markov decision process | 马尔可夫决策过程 | MDP |
| partially observable Markov decision process | 部分可观测马尔可夫决策过程 | POMDP |
| semi-Markov decision process | 半马尔可夫决策过程 | SMDP |
| constrained Markov decision process | 约束马尔可夫决策过程 | CMDP；亦译受约束 |
| contextual Markov decision process | 上下文马尔可夫决策过程 | CMDP 也可能指此，必须消歧 |
| belief state | 信念状态 | — |
| belief update | 信念更新 | — |
| observation function | 观测函数 | — |
| observation model | 观测模型 | — |
| fully observable | 完全可观测 | — |
| partial observability | 部分可观测性 | — |
| stationary distribution | 平稳分布 | — |
| state visitation distribution | 状态访问分布 | — |
| occupancy measure | 占用测度 | 不自动替换为归一化分布 |
| discounted occupancy measure | 折扣占用测度 | — |
| state-action occupancy measure | 状态-动作占用测度 | — |
| visitation frequency | 访问频率 | — |
| ergodicity | 遍历性 | — |
| mixing time | 混合时间 | — |
