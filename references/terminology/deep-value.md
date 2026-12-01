## 04 深度价值学习、经验回放与训练实现

参考检索入口：[S01](../bibliography.md#s01), [S07](../bibliography.md#s07), [S08](../bibliography.md#s08), [S09](../bibliography.md#s09)。

| English term | 推荐中文 | 缩写、变体或用法提示 |
|---|---|---|
| deep Q-network | 深度 Q 网络 | DQN |
| deep Q-learning | 深度 Q 学习 | — |
| experience replay | 经验回放 | — |
| replay buffer | 回放缓冲区 | 亦称经验回放池 |
| experience buffer | 经验缓冲区 | — |
| replay ratio | 回放比率 | 应定义计算口径 |
| uniform replay | 均匀经验回放 | — |
| prioritized experience replay | 优先经验回放 | PER；亦译优先级经验回放 |
| sampling priority | 采样优先级 | — |
| importance sampling weight | 重要性采样权重 | — |
| minibatch | 小批量 | — |
| batch size | 批大小 | — |
| online network | 在线网络 | — |
| target network | 目标网络 | — |
| target Q-network | 目标 Q 网络 | — |
| target update | 目标网络更新 | — |
| hard update | 硬更新 | — |
| soft update | 软更新 | — |
| Polyak averaging | Polyak 平均 | — |
| exponential moving average | 指数移动平均 | EMA |
| Double DQN | Double DQN 算法 | 亦称双重 DQN，勿与双 Q 网络自动等同 |
| Dueling Network | Dueling 网络 | 亦称对偶架构，保留英文更稳妥 |
| value stream | 价值分支 | — |
| advantage stream | 优势分支 | — |
| Rainbow | Rainbow 算法 | — |
| Noisy Networks | 噪声网络 | NoisyNet |
| multi-step learning | 多步学习 | — |
| maximization bias | 最大化偏差 | — |
| overestimation bias | 高估偏差 | — |
| underestimation bias | 低估偏差 | — |
| value overestimation | 价值高估 | — |
| value underestimation | 价值低估 | — |
| clipped double Q-learning | 截断双重 Q 学习 | 也译裁剪双 Q 学习；TD3 语境 |
| critic ensemble | 评论家集成 | 也可写 Q 网络集成，需符合架构 |
| ensemble disagreement | 集成模型分歧 | — |
| Huber loss | Huber 损失 | — |
| mean squared error | 均方误差 | MSE |
| gradient clipping | 梯度裁剪 | — |
| reward clipping | 奖励裁剪 | — |
| reward scaling | 奖励缩放 | — |
| reward normalization | 奖励归一化 | — |
| observation normalization | 观测归一化 | — |
| input normalization | 输入归一化 | — |
| running mean and variance | 运行均值与方差 | — |
| learning rate | 学习率 | — |
| optimizer | 优化器 | — |
| weight decay | 权重衰减 | — |
| regularization | 正则化 | — |
| regularization coefficient | 正则化系数 | — |
| auxiliary loss | 辅助损失 | — |
| loss function | 损失函数 | — |
| objective function | 目标函数 | — |
| stop-gradient | 停止梯度 | 运算操作 |
| learning signal | 学习信号 | — |
| update-to-data ratio | 更新与数据之比 | UTD ratio；明确分子分母 |
| warm-up | 预热 | — |
| gradient step | 梯度更新步 | — |
| environment step | 环境交互步 | — |
| training step | 训练步 | 必须交代计数单位 |
| distributional target | 分布目标 | — |
| training stability | 训练稳定性 | — |
| learning instability | 学习不稳定性 | — |
| catastrophic interference | 灾难性干扰 | — |
| feature drift | 特征漂移 | — |
| soft target update | 软目标网络更新 | — |
| gradient norm | 梯度范数 | — |
| gradient explosion | 梯度爆炸 | — |
| vanishing gradient | 梯度消失 | — |
| mixed precision training | 混合精度训练 | — |
| parallel environments | 并行环境 | — |
| vectorized environment | 向量化环境 | — |
| actor-learner architecture | 演员-学习器架构 | 分布式 RL 语境 |
| policy lag | 策略滞后 | — |
| off-policy correction | 异策略校正 | — |
| experience collection | 经验收集 | — |
