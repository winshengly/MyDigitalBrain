# 领域：几何深度学习 / 3D点云 / 群等变网络

## 1. 核心问题设定
- **研究对象**：3D 点云等变深度学习中的线性层设计。
- **点云定义**：\(\mathcal{X} = \{\mathbf{x}_1, \dots, \mathbf{x}_N\} \subset \mathbb{R}^3\)，索引集 \(\mathcal{V}=\{1,\dots,N\}\)。
- **特征场**：\(f: \mathcal{X} \to \mathbb{R}^C\)，每个点对应一个 \(C\) 维特征向量。
- **邻域连接**：\(\mathcal{N}(i)\) 表示点 \(\mathbf{x}_i\) 的邻域点集合。
- **控制变量思路**：固定激活函数等常规非线性组件，仅改变线性层（核形式与约束），以单独分离等变性对线性层的影响。

## 2. 一般线性层公式
\[
[Lf](\mathbf{x}_i) = \sum_{j \in \mathcal{N}(i)} k(\mathbf{x}_i, \mathbf{x}_j) f(\mathbf{x}_j)
\]
- \(k(\mathbf{x}_i, \mathbf{x}_j) \in \mathbb{R}^{C' \times C}\)：核矩阵，将输入 \(C\) 维特征映射到 \(C'\) 维输出通道。

## 3. 等变约束与群卷积
- **平移等变性（Translation Equivariance）**：要求核只依赖相对位置，即 \(k(\mathbf{x}_j - \mathbf{x}_i)\)。
- **SE(3) 等变性**：3D 刚体变换群（平移 \(\mathbb{R}^3\) + 旋转 \(\mathrm{SO}(3)\)）下的等变性。
- **SE(3) 等变两大主流路线**：
  1. **正则群卷积（Regular Group Convolutions）**
     - 将特征提升到扩展域（如 \(\mathbb{R}^3 \times \mathrm{SO}(3)\)），显式跟踪群信息。
     - 允许使用常规逐点非线性（如标准 ReLU）。
  2. **可操纵/可控群卷积（Steerable Group Convolutions / Tensor Field Networks）**
     - 将特征嵌入群表示（Group Representations）。
     - 非线性操作必须特化为等变算子，否则破坏等变性质。
- **本文选择**：正则群卷积（因固定常规非线性组件）。

## 4. 正则群卷积的空间与公式
### 4.1 全群空间 \(\mathbb{R}^3 \times \mathrm{SO}(3)\)
\[
[Lf](\mathbf{x}, \mathbf{R}) = \iint k(\mathbf{R}^T(\mathbf{x}' - \mathbf{x}), \mathbf{R}^T \mathbf{R}') f(\mathbf{x}', \mathbf{R}') \, d\mathbf{x}' d\mathbf{R}'
\]
- 同时积分位置（3D）与完整朝向（3D），计算代价高。

### 4.2 齐性空间简化：\(\mathbb{R}^3 \times S^2\)（本文策略）
\[
[Lf](\mathbf{x}, \mathbf{n}) = \iint k(\mathbf{R_n}^T(\mathbf{x}' - \mathbf{x}), \mathbf{R_n}^T \mathbf{n}') f(\mathbf{x}', \mathbf{n}') \, d\mathbf{x}' d\mathbf{n}'
\]
- \(\mathbf{n}, \mathbf{n}' \in S^2\)：球面单位方向（2 自由度）。
- \(\mathbf{R_n} \in \mathrm{SO}(3)\)：将标准轴对齐到方向 \(\mathbf{n}\) 的旋转矩阵。
- **代价**：引入适度核对称性约束（如轴对称），将旋转积分域从 3 维 \(\mathrm{SO}(3)\) 降为 2 维 \(S^2\)。

### 4.3 极端简化：各向同性核（Isotropic Kernels）
\[
k(\|\mathbf{x}_j - \mathbf{x}_i\|)
\]
- 只依赖欧氏距离，不依赖方向。
- 消除朝向轴，但约束更强（无方向性）。

## 5. 关键术语速查
- **SE(3)**：3D 特殊欧几里得群（平移 + 旋转）。
- **SO(3)**：3D 特殊正交群（旋转群）。
- **S²**：二维单位球面。
- **齐性空间（Homogeneous Space）**：群作用下的传递空间；\(\mathrm{SO}(3)/\mathrm{SO}(2) \cong S^2\)。
- **群表示（Group Representation）**：将群元素映射为线性变换矩阵的表示方法。
- **轴对称约束（Axial Symmetry）**：忽略绕主轴自旋的差异。