## 20 实验评估、统计报告与消融

参考检索入口：[S46](../bibliography.md#s46), [S47](../bibliography.md#s47), [S48](../bibliography.md#s48)。

| English term | 推荐中文 | 缩写、变体或用法提示 |
|---|---|---|
| benchmark | 基准 | benchmark suite 可译基准测试套件 |
| baseline method | 基线方法 | 亦译对比方法 |
| state of the art | 当前最先进水平 | SOTA；须有可比证据 |
| performance metric | 性能指标 | — |
| evaluation protocol | 评估协议 | — |
| experimental setup | 实验设置 | — |
| training protocol | 训练协议 | — |
| evaluation episode | 评估回合 | — |
| evaluation rollout | 评估轨迹采样 | — |
| evaluation frequency | 评估频率 | — |
| evaluation horizon | 评估时域 | — |
| evaluation return | 评估回报 | — |
| episode return | 回合回报 | — |
| average return | 平均回报 | — |
| mean return | 平均回报 | — |
| normalized return | 归一化回报 | — |
| normalized score | 归一化得分 | 不同基准公式可能不同 |
| success rate | 成功率 | — |
| failure rate | 失败率 | — |
| episode length | 回合长度 | — |
| learning curve | 学习曲线 | — |
| training curve | 训练曲线 | — |
| evaluation curve | 评估曲线 | — |
| asymptotic performance | 渐近性能 | — |
| final performance | 最终性能 | — |
| peak performance | 峰值性能 | — |
| area under the learning curve | 学习曲线下面积 | AUC；须说明积分横轴 |
| sample budget | 样本预算 | — |
| interaction budget | 交互预算 | — |
| compute budget | 计算预算 | — |
| wall-clock time | 实际耗时 | 亦译墙钟时间 |
| inference latency | 推理延迟 | — |
| training time | 训练耗时 | — |
| throughput | 吞吐量 | — |
| random seed | 随机种子 | — |
| independent run | 独立运行 | 亦称独立实验 |
| multiple seeds | 多个随机种子 | — |
| mean | 均值 | — |
| median | 中位数 | — |
| interquartile mean | 四分位均值 | IQM；亦译四分位距内均值，保留中间 50% 的均值 |
| interquartile range | 四分位距 | IQR，Q3−Q1 |
| standard error | 标准误 | SE |
| standard error of the mean | 均值标准误 | SEM |
| bootstrap resampling | 自助重采样 | 亦称自举重采样；区别 TD bootstrapping |
| stratified bootstrap | 分层自助重采样 | — |
| percentile bootstrap interval | 百分位自助法区间 | — |
| error bar | 误差棒 | 必须定义其含义 |
| confidence band | 置信带 | — |
| uncertainty interval | 不确定性区间 | — |
| performance profile | 性能剖面 | rliable 语境 |
| probability of improvement | 改进概率 | — |
| optimality gap metric | 最优性差距指标 | rliable 语境按其定义 |
| statistical significance | 统计显著性 | — |
| statistical test | 统计检验 | — |
| effect size | 效应量 | — |
| p-value | p 值 | — |
| null hypothesis | 零假设 | — |
| multiple comparisons | 多重比较 | — |
| paired comparison | 配对比较 | — |
| paired test | 配对检验 | — |
| ablation study | 消融实验 | — |
| sensitivity analysis | 敏感性分析 | — |
| hyperparameter sensitivity | 超参数敏感性 | — |
| hyperparameter tuning | 超参数调优 | — |
| hyperparameter search | 超参数搜索 | — |
| grid search | 网格搜索 | — |
| random search | 随机搜索 | — |
| validation set | 验证集 | — |
| test set | 测试集 | — |
| held-out test set | 留出的测试集 | — |
| training set | 训练集 | — |
| train–test split | 训练-测试划分 | — |
| data leakage | 数据泄漏 | — |
| cherry-picking | 选择性挑选结果 | 学术语境应避免 |
| selection bias | 选择偏差 | — |
| reporting bias | 报告偏差 | — |
| reproducibility | 可复现性 | 也译可重复性，定义依规范 |
| replicability | 可重复性 | 也译可复现性；不要机械互换 |
| robustness check | 稳健性检验；鲁棒性检查 | — |
| fair comparison | 公平比较 | — |
| implementation details | 实现细节 | — |
| evaluation checkpoint | 评估检查点 | — |
| model selection | 模型选择 | — |
| early stopping | 提前停止 | — |
| checkpoint selection | 检查点选择 | — |
| aggregate performance | 汇总性能 | — |
| per-task performance | 逐任务性能 | — |
| across-seed variance | 跨随机种子的方差 | 普通统计描述，不是新算法名 |
| across-domain variation | 跨域变异 | 普通统计描述；非随机种子方差 |
| descriptive statistics | 描述性统计 | — |
| confidence level | 置信水平 | — |
| standard error of the estimate | 估计值的标准误 | — |
| statistical power | 统计功效 | — |
| aggregate score | 汇总得分 | — |
| human-normalized score | 人类水平归一化得分 | Atari 语境 |
| evaluation budget | 评估预算 | — |
| training budget | 训练预算 | — |
| benchmark task | 基准任务 | — |
| baseline implementation | 基线实现 | — |
| ablation variant | 消融变体 | — |
| learning dynamics | 学习动态 | — |
| convergence behavior | 收敛行为 | — |
| test environment | 测试环境 | — |
| training environment | 训练环境 | — |
| held-out environment | 留出的环境 | 描述性译法 |
| validation environment | 验证环境 | — |
| outlier | 离群值 | — |
| inter-run variability | 运行间变异性 | 普通描述 |
| sensitivity to random seeds | 对随机种子的敏感性 | 普通描述 |
