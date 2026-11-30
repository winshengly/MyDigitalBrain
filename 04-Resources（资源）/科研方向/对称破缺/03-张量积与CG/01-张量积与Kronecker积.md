---
created: 2026-11-30
updated: 2026-11-30
tags: [科研, 对称破缺, 等变神经网络, 群表示论]
---

# 张量积与Kronecker积

> 所属：[[张量积与Clebsch-Gordan分解]]

> [!info] 来源
> Gemini 对话：https://gemini.google.com/app/75cd1bebb9178bf2

> **问：** 张量积是什么？

---

**张量积（Tensor Product，符号为 $\otimes$ ） **是一种把两个或多个向量空间、向量、矩阵或线性映射“组合”成更高维结构的方法，用来表达** 成对或多元的联合关系** 。

与点积（把信息压缩成一个标量）不同，张量积 **不急着求和合并** ，而是把所有分量两两相乘的交互结果完整保留下来。

## 1\. 直观例子：两个向量的张量积（外积）

设 $\mathbf{u} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} \in \mathbb{R}^2$ ， $\mathbf{v} = \begin{bmatrix} 3 \\ 4 \\ 5 \end{bmatrix} \in \mathbb{R}^3$ 。它们的张量积 $\mathbf{u} \otimes \mathbf{v}$ 是一个 $2 \times 3$ 的矩阵（二阶张量），第 $(i, j)$ 个元素为 $u_i v_j$ ：

$$
\mathbf{u} \otimes \mathbf{v} = \begin{bmatrix} 1 \times 3 & 1 \times 4 & 1 \times 5 \\ 2 \times 3 & 2 \times 4 & 2 \times 5 \end{bmatrix} = \begin{bmatrix} 3 & 4 & 5 \\ 6 & 8 & 10 \end{bmatrix}
$$

注意两个特点：

- **不要求维度匹配** ：普通矩阵乘法要求前者的列数等于后者的行数；张量积对任意维度都能做，结果维度是各输入维度的乘积（ $2 \times 3$ ）。
- **双线性性（Bilinear）** ：对每个参数都是线性的，即 $(\alpha \mathbf{u}_1 + \beta \mathbf{u}_2) \otimes \mathbf{v} = \alpha(\mathbf{u}_1 \otimes \mathbf{v}) + \beta(\mathbf{u}_2 \otimes \mathbf{v})$ ，对 $\mathbf{v}$ 同理。

## 2\. 矩阵的张量积：克罗内克积（Kronecker Product）

当把两个矩阵看作块结构的组合时，张量积表现为 **克罗内克积** 。若 $A$ 是 $m \times n$ 矩阵， $B$ 是 $p \times q$ 矩阵，则 $A \otimes B$ 是 $(mp) \times (nq)$ 的分块矩阵：

$$
A \otimes B = \begin{bmatrix} a_{11}B & \cdots & a_{1n}B \\ \vdots & \ddots & \vdots \\ a_{m1}B & \cdots & a_{mn}B \end{bmatrix}
$$

例如，令 $A = \begin{bmatrix} 1 & 2 \end{bmatrix}$ 、 $B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ，则：

$$
A \otimes B = \begin{bmatrix} 1 \cdot B & 2 \cdot B \end{bmatrix} = \begin{bmatrix} 0 & 1 & 0 & 2 \\ 1 & 0 & 2 & 0 \end{bmatrix}
$$

## 3\. 常见运算对比

| 运算 | 典型输入（以向量/矩阵为例） | 关键特性 | 常见用途 |
| --- | --- | --- | --- |
| **点积 / 内积** | $\mathbf{u}, \mathbf{v} \in \mathbb{R}^d$ | 同维输入，乘积后求和输出标量 | 相似度、投影、线性打分 |
| **矩阵乘法** | $A \in \mathbb{R}^{m \times k}, B \in \mathbb{R}^{k \times n}$ | 内维 $k$ 必须相等，沿 $k$ 求和 | 线性变换复合、全连接层 |
| **张量积 $\otimes$** | $V$ （维数 $m$ ）、 $W$ （维数 $n$ ） | 维度相乘（ $mn$ ），保留全部交叉项 | 特征交叉、多体系统、群表示组合 |

## 4\. 为什么在机器学习与代数中重要？

- **特征交叉与高阶表达** ：线性模型只能对特征做加权求和；通过张量积构造交叉项，可以把“年龄”与“收入”等特征的联合效应显式表达出来。
- **向量空间与群表示的组合** ：若 $V$ 和 $W$ 是向量空间，张量积空间 $V \otimes W$ 的维数为 $\dim(V)\dim(W)$ 。在对称性与等变网络中，两个群表示 $(\rho_1, V)$ 和 $(\rho_2, W)$ 的张量积表示 $(\rho_1 \otimes \rho_2, V \otimes W)$ 描述了联合状态在群作用下的变换，并常进一步拆分为不可约表示的直和。

Want me to walk through a concrete feature-交叉 or group representation example?

## 🔗 相关

- 导读：[[张量积与Clebsch-Gordan分解]]
- 下一节：[[02-张量积表示]]

- 学习路线：[[等变神经网络学习路线]]
