## 03 经典动态规划、MC、TD 与函数逼近

参考检索入口：[S01](../bibliography.md#s01), [S02](../bibliography.md#s02), [S03](../bibliography.md#s03)。

| English term | 推荐中文 | 缩写、变体或用法提示 |
|---|---|---|
| Bellman equation | 贝尔曼方程 | — |
| Bellman expectation equation | 贝尔曼期望方程 | — |
| Bellman optimality equation | 贝尔曼最优方程 | — |
| Bellman operator | 贝尔曼算子 | — |
| Bellman optimality operator | 贝尔曼最优算子 | — |
| Bellman backup | 贝尔曼备份 | 亦称贝尔曼回溯更新 |
| Bellman update | 贝尔曼更新 | — |
| Bellman target | 贝尔曼目标 | — |
| Bellman error | 贝尔曼误差 | — |
| Bellman residual | 贝尔曼残差 | 与 sampled TD error 不必等价 |
| Bellman consistency | 贝尔曼一致性 | — |
| fixed point | 不动点 | — |
| contraction mapping | 压缩映射 | — |
| contraction property | 压缩性质 | — |
| supremum norm | 上确界范数 | — |
| principle of optimality | 最优性原理 | — |
| dynamic programming | 动态规划 | DP |
| policy iteration | 策略迭代 | PI |
| value iteration | 价值迭代 | VI |
| generalized policy iteration | 广义策略迭代 | GPI；与 successor features 的 generalized policy improvement 区分 |
| iterative policy evaluation | 迭代策略评估 | — |
| asynchronous dynamic programming | 异步动态规划 | — |
| synchronous update | 同步更新 | — |
| full backup | 完整备份 | — |
| sample backup | 采样备份 | — |
| Monte Carlo method | 蒙特卡洛方法 | MC |
| first-visit Monte Carlo | 首次访问蒙特卡洛 | — |
| every-visit Monte Carlo | 每次访问蒙特卡洛 | — |
| Monte Carlo return | 蒙特卡洛回报 | — |
| Monte Carlo control | 蒙特卡洛控制 | — |
| exploring starts | 探索性起始 | 教材术语，中文译法不统一 |
| temporal-difference learning | 时序差分学习 | TD；亦译时间差分学习 |
| temporal-difference error | 时序差分误差 | TD error |
| TD target | 时序差分目标 | — |
| TD(0) | TD(0) 算法 | — |
| TD(λ) | TD(λ) 算法 | — |
| n-step TD | n 步时序差分 | — |
| n-step return | n 步回报 | — |
| one-step return | 单步回报 | — |
| multi-step return | 多步回报 | — |
| λ-return | λ 回报 | — |
| bootstrapping | 自举 | 用现有估计构造目标；不是统计 bootstrap resampling |
| eligibility trace | 资格迹 | 亦称资格迹线 |
| accumulating trace | 累积迹 | — |
| replacing trace | 替换迹 | — |
| forward view | 前向视角 | — |
| backward view | 后向视角 | — |
| Q-learning | Q 学习 | — |
| Sarsa | Sarsa 算法 | state–action–reward–state–action |
| Expected Sarsa | 期望 Sarsa | — |
| Double Q-learning | 双重 Q 学习 | — |
| tabular method | 表格型方法 | — |
| Q-table | Q 表 | — |
| function approximation | 函数逼近 | — |
| linear function approximation | 线性函数逼近 | — |
| nonlinear function approximation | 非线性函数逼近 | — |
| value function approximation | 价值函数逼近 | — |
| function approximator | 函数逼近器 | — |
| approximation error | 逼近误差 | — |
| semi-gradient method | 半梯度方法 | — |
| gradient TD | 梯度时序差分 | GTD |
| least-squares temporal difference | 最小二乘时序差分 | LSTD |
| least-squares policy iteration | 最小二乘策略迭代 | LSPI |
| fitted Q-iteration | 拟合 Q 迭代 | FQI |
| fitted value iteration | 拟合价值迭代 | FVI |
| projected Bellman equation | 投影贝尔曼方程 | — |
| projected Bellman error | 投影贝尔曼误差 | — |
| mean squared Bellman error | 均方贝尔曼误差 | MSBE |
| mean squared projected Bellman error | 均方投影贝尔曼误差 | MSPBE |
| mean squared TD error | 均方时序差分误差 | — |
| state aggregation | 状态聚合 | — |
| tile coding | 瓦片编码 | 亦译分块编码 |
| feature vector | 特征向量 | — |
| feature map | 特征映射 | — |
| basis function | 基函数 | — |
| deadly triad | 致命三元组 | 函数逼近、自举、异策略学习同时存在 |
| true online TD(λ) | 真正在线 TD(λ) | 保留英文消歧 |
| emphatic temporal-difference learning | 强调式时序差分学习 | ETD；译名不统一 |
| emphatic weighting | 强调权重 | 保留英文 |
| expected update | 期望更新 | — |
| differential value function | 差分价值函数 | — |
