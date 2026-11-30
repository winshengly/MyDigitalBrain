---
created: 2026-11-30
updated: 2026-11-30
tags: [科研, 文献阅读, 对称破缺, 等变神经网络]
---

# Clebsch-Gordan积

> 上级：[[2025-PNAS-等变神经网络原理]]

> [!info] 来源
> ChatGPT 对话整理：https://chatgpt.com/c/6b0a3b43-54a0-83e8-adc2-f2022974f0ff

## 五、Clebsch–Gordan 积：论文最核心的内容

这一部分建议重点理解，因为它实际上回答了等变网络如何在保持对称性的前提下，实现不同类型特征之间的信息交互。

### 5.1 为什么需要 Clebsch–Gordan 积？

前面我们已经知道：

等变线性层无法直接混合不同的不可约表示。

例如：

- 标量特征不能直接通过普通线性层变成向量特征；
- 向量特征不能直接通过普通线性层变成二阶角向特征；
- 不同阶数的 Irrep 之间不能直接进行任意线性混合。

如果网络只包含这些线性操作，那么不同 Irrep 通道实际上会形成相互独立的计算分支。

这显然限制了网络的表达能力。

所以，我们需要一种新的操作：

**让不同 Irrep 类型的特征发生交互，同时保证交互结果仍然满足等变性。**

Clebsch–Gordan 积正是解决这一问题的核心方法。

### 5.2 从张量积出发

假设有两个特征：

$$
u\in\mathbb C^{d_1}
$$
 
$$
v\in\mathbb C^{d_2}
$$

它们分别按照不可约表示 $\rho$ 和 $\rho'$ 变换：

$$
u\rightarrow \rho(g)u
$$
 
$$
v\rightarrow \rho'(g)v
$$

现在对它们进行张量积：

$$
u\otimes v
$$

根据张量积的性质：

$$
u\otimes v
\rightarrow
(\rho(g)\otimes\rho'(g))(u\otimes v)
$$

这里有一个关键问题：

虽然张量积仍然具有等变性，但它通常不再是不可约表示。

因此，我们需要进一步对它进行分解。

根据 Peter–Weyl 定理，可以找到一个酉矩阵 $C_{\rho,\rho'}$ ，使得：

$$
\boxed{
\rho\otimes\rho'
\simeq
\bigoplus_i\rho_i
}
$$

这就是 Clebsch–Gordan 分解。

其中：

- $\rho,\rho'$：两个输入表示；
- $\rho_i$ ：张量积所分解出的不可约表示；
- $C_{\rho,\rho'}$ ：Clebsch–Gordan 变换矩阵。

### 5.3 Clebsch–Gordan 积的定义

将张量积转换到不可约表示对应的空间：

$$
[u\otimes v]_i
=
C_{\rho,\rho'}^i(u\otimes v)
$$

其中 $C_{\rho,\rho'}^i$ 表示 Clebsch–Gordan 变换矩阵中对应第 $i$ 个不可约表示的部分。

于是：

$$
u\otimes v
\quad\longrightarrow\quad
\left(
[u\otimes v]_1,\ldots,
[u\otimes v]_k
\right)
$$

这就是 Clebsch–Gordan 积：

$$
\boxed{
u\otimes_{\mathrm{CG}}v
=
\left(
C_{\rho,\rho'}^1(u\otimes v),
\ldots,
C_{\rho,\rho'}^k(u\otimes v)
\right)
}
$$

它有一个非常重要的性质：

每个输出分量都按照对应的不可约表示变换。

因此，整个操作既具有非线性，又能够保持等变性。

**Clebsch–Gordan 积的计算流程**

**输入特征 u**

Irrep ρ

**输入特征 v**

Irrep ρ'

**张量积**

$$
u\otimes v
$$

**Clebsch–Gordan 变换**

将可约表示分解为不可约表示

**输出 1**

Irrep ρ₁

**输出 2**

Irrep ρ₂

**输出 k**

Irrep ρₖ

所有输出分量仍然满足相应的群等变关系。

### 5.4 以 SO(3) 为例理解 CG 积

对于三维旋转群 $SO(3)$ ，不可约表示可以用阶数 $\ell$ 表示。

两个不可约表示的张量积满足：

$$
\boxed{
\ell_1\otimes\ell_2
=
\bigoplus_{\ell=|\ell_1-\ell_2|}^{\ell_1+\ell_2}
\ell
}
$$

例如：

$$
1\otimes1=0\oplus1\oplus2
$$

也就是说，两个向量特征进行张量积之后，可以分解出：

- $\ell=0$ ：标量特征；
- $\ell=1$ ：向量特征；
- $\ell=2$ ：五维二阶不可约特征。

这意味着两个向量特征可以通过 CG 积，产生不同类型的几何信息。

从直观角度来看：

两个方向向量之间的相互作用，不仅可以产生一个标量关系，还可以产生向量和更高阶的方向关系。

这正是等变网络能够学习复杂几何关系的数学基础。

### 5.5 CG 积还有哪些重要作用？

论文第 8 页还讨论了 CG 积的一些特殊情况。

例如：

**（1）标量与向量相乘**

普通的标量乘向量：

$$
y=su
$$

实际上可以理解为向量特征与平凡表示（Trivial Representation）对应的标量特征进行 CG 积。

**（2）计算向量模长**

向量与其共轭特征进行 CG 积，并提取平凡表示对应的分量，可以构造旋转不变量。

因此，CG 积不仅能够构造复杂的高阶特征，还可以实现一些常见的物理操作。

论文还指出，紧群作用下的多项式不变量环可以由 CG 积生成。这说明 CG 积并不是一种偶然的设计技巧，而是构造多项式等变映射时具有基础地位的数学操作。

核心结论

**CG 积使不同 Irrep 特征之间能够发生非线性交互，同时保证交互结果仍然具有明确的等变变换规律。**

## 🔗 相关

- 上级：[[2025-PNAS-等变神经网络原理]]
- 上一节：[[04-等变神经元与Schur引理]]
- 下一节：[[06-等变网络与GNN]]

- 学习路线：[[等变神经网络学习路线]]
