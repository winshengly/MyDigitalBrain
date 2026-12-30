
# 领域：点云离散实现 / 矩阵计算与数据流

## 1. 邻域算子（Neighborhood Aggregation Operator）
论文中 \(L\) 实际实现的线性算子由三部分构成：
1. **邻域关系 \(\mathcal{N}(i)\)**：kNN、半径球或图连接。
2. **位置依赖核变换 \(k(\mathbf{x}_i,\mathbf{x}_j)\)**：每个邻居乘一个 \(C'\times C\) 权重矩阵。
3. **聚合**：对邻居变换结果求和（\(\sum\)）。

## 2. 普通逐点线性层 vs 邻域线性算子
| 维度 | 普通逐点线性层 | 邻域线性算子 |
|---|---|---|
| 公式 | \(y_i = W f(\mathbf{x}_i)\) | \(y_i = \sum_{j\in\mathcal{N}(i)} k(\mathbf{x}_i,\mathbf{x}_j) f(\mathbf{x}_j)\) |
| 整体矩阵结构 | 块对角矩阵 | 块稀疏矩阵 |
| 点间交互 | 无 | 有（gather neighbors） |
| 权重 | 固定矩阵 \(W\) | 随几何位置变化的核矩阵 |
| 计算实现 | 每点独立 GEMM | gather + 多次 GEMM + scatter-add |

## 3. 底层运算是否相同？
- **原子算术层面**：核心都是线性加权求和（矩阵乘法/乘加）。
- **计算图与数据依赖层面**：不同。
  - 逐点层只看单点特征；
  - 邻域算子需要整张 `[N,C]` 特征表、坐标及邻接索引，访存模式、乘法次数、权重生成方式均不同。
- **退化情形**：若 \(\mathcal{N}(i)=\{i\}\) 且 \(k(\mathbf{x}_i,\mathbf{x}_i)=W\)，两者完全等价。

## 4. 伪代码类比
```python
# 逐点 MLP / 普通线性层
y = f @ W.T                 # shape [N, C']，无邻域交互

# 邻域算子 [Lf](x_i)
# gather 邻居特征与核权重 -> 矩阵乘 -> scatter-add
y = neighborhood_conv(f, coords, adjacency)