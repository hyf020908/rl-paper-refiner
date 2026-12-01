## 05 策略梯度、Actor–Critic 与最大熵 RL

参考检索入口：[S01](../bibliography.md#s01), [S08](../bibliography.md#s08), [S10](../bibliography.md#s10), [S11](../bibliography.md#s11)。

| English term | 推荐中文 | 缩写、变体或用法提示 |
|---|---|---|
| policy gradient | 策略梯度 | PG |
| policy gradient theorem | 策略梯度定理 | — |
| vanilla policy gradient | 基本策略梯度 | VPG |
| REINFORCE | REINFORCE 算法 | — |
| score function estimator | 得分函数估计量 | — |
| log-derivative trick | 对数导数技巧 | — |
| likelihood ratio | 似然比 | — |
| baseline | 基线 | 策略梯度中的减方差项不等于对比算法 |
| variance reduction | 方差缩减 | 亦称方差降低 |
| control variate | 控制变量 | 统计估计语境 |
| advantage estimation | 优势估计 | — |
| generalized advantage estimation | 广义优势估计 | GAE |
| advantage normalization | 优势归一化 | — |
| actor | 演员；执行者 | 网络可写策略网络，按作用决定 |
| critic | 评论家；评价器 | 网络可写价值网络，按作用决定 |
| actor loss | 策略网络损失 | actor loss |
| critic loss | 价值网络损失 | critic loss；若估计 Q 可写 Q 函数损失 |
| actor update | 策略网络更新 | — |
| critic update | 价值网络更新 | — |
| policy network | 策略网络 | — |
| value network | 价值网络 | — |
| Q-network | Q 网络 | — |
| policy optimization | 策略优化 | — |
| policy search | 策略搜索 | — |
| natural policy gradient | 自然策略梯度 | NPG |
| natural gradient | 自然梯度 | — |
| Fisher information matrix | 费舍尔信息矩阵 | FIM |
| trust region | 信赖域 | — |
| surrogate objective | 代理目标函数 | 亦译替代目标函数 |
| monotonic policy improvement | 单调策略改进 | — |
| policy improvement bound | 策略改进界 | — |
| Kullback–Leibler divergence | KL 散度 | KL divergence |
| forward KL | 正向 KL 散度 | 务必说明分布顺序 |
| reverse KL | 反向 KL 散度 | 务必说明分布顺序 |
| probability ratio | 概率比 | — |
| clipped surrogate objective | 裁剪代理目标函数 | — |
| policy clipping | 策略裁剪 | 需说明具体裁剪量 |
| entropy bonus | 熵奖励项 | — |
| policy entropy | 策略熵 | — |
| entropy regularization | 熵正则化 | — |
| entropy coefficient | 熵系数 | — |
| temperature parameter | 温度参数 | — |
| entropy temperature | 熵温度参数 | — |
| target entropy | 目标熵 | — |
| soft value function | 软价值函数 | — |
| soft Q-function | 软 Q 函数 | — |
| soft Bellman equation | 软贝尔曼方程 | — |
| soft policy iteration | 软策略迭代 | — |
| reparameterization trick | 重参数化技巧 | — |
| Gaussian policy | 高斯策略 | — |
| squashed Gaussian policy | 经压缩变换的高斯策略 | 译法不统一；通常 tanh 变换 |
| log probability | 对数概率 | — |
| log standard deviation | 对数标准差 | — |
| deterministic policy gradient | 确定性策略梯度 | DPG |
| asynchronous advantage actor–critic | 异步优势演员-评论家 | A3C |
| advantage actor–critic | 优势演员-评论家 | A2C |
| trust region policy optimization | 信赖域策略优化 | TRPO |
| proximal policy optimization | 近端策略优化 | PPO |
| deep deterministic policy gradient | 深度确定性策略梯度 | DDPG |
| twin delayed DDPG | 双延迟 DDPG | TD3；原论文表述 Twin Delayed Deep Deterministic policy gradient |
| soft actor–critic | 软演员-评论家 | SAC |
| target policy smoothing | 目标策略平滑 | — |
| delayed policy update | 延迟策略更新 | — |
| action noise | 动作噪声 | — |
| Ornstein–Uhlenbeck process | 奥恩斯坦-乌伦贝克过程 | OU process |
