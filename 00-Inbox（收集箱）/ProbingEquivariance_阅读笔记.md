# Probing Equivariance and Symmetry Breaking in Convolutional Networks——详细阅读笔记

> 阅读对象：Vadgama et al., *Probing Equivariance and Symmetry Breaking in Convolutional Networks*, arXiv:2501.01999v3 [cs.CV], 2 Jun 2025，27 页。
> 页码均为 PDF 页码（正文 1–10，参考文献 11–15，附录 16–27）。文中“论文未说明”指原文没有给出足够信息，不是对作者的贬义判断。

## 0. 阅读导航

一句话：论文用一个统一的群卷积架构 Rapidash，把“等变约束强度、模型容量、数据量、对称性破缺、等变性破缺”拆成可控变量，在分子、点云分割/生成、人体运动预测和分类任务上系统比较，结论是——**当归纳偏置与任务几何对齐时，更强的等变性更划算；单纯堆容量补不上架构层面的差距**。

原文链条：

| 章节 | 作用 |
|---|---|
| §1 Introduction | 摆出“严格等变是否过约束”的争论，提出 5 个研究问题（RQ1–RQ5），预告理论与实验贡献 |
| §2 Background | 定义点云上的线性层、正则/可导向群卷积、R³×S² 上的卷积，说明为什么只研究正则群卷积 |
| §3 Methodology | 3.1 表达力与约束；3.2 对称性破缺与泛化（pose entropy）；3.3 等变性破缺；逐个引出 RQ1–RQ5 |
| §4 Related Work | 群卷积谱系、受控破缺的相关工作、文献中互相冲突的证据 |
| §5 Experiments | QM9、ShapeNet3D、CMU 三个主实验，加上容量/数据效率分析 |
| §6 Discussion | 逐条回答 RQ，报告局限，收束结论 |
| App. A–F | 群论预备、Rapidash 细节、破缺来源分类、对称性破缺的理论分析、补充实验、实现细节 |

---

## 1. 论文基本信息

- 英文标题：*Probing Equivariance and Symmetry Breaking in Convolutional Networks*
- 中文标题（意译）：《探究卷积网络中的等变性与对称性破缺》
- 作者：Sharvaree Vadgama（AMLab, University of Amsterdam & New Theory AI）；Mohammad M. Islam（QurAI, University of Amsterdam）；Domas Buracas（New Theory AI）；Christian Shewmake（UC, Berkeley & New Theory AI）；Artem Moskalev（Independent Researcher）；Erik J. Bekkers（AMLab, University of Amsterdam）。
- 通讯作者：Sharvaree Vadgama（sharvaree.vadgama@gmail.com）。作者标注前两位为共同贡献（p. 1 脚注）。
- 发表身份：arXiv 预印本 v3，2025-06-02；PDF 页脚写“ArXiv Preprint.”（p. 1）。论文没有给出会议/期刊录用信息，不能当作已正式发表的会议论文。
- 评级：由于是预印本，CCF、CORE、JCR、中科院分区等“发表 venue”评级不适用；应评价论文本身，而不是猜测它将来会投到哪里。
- 论文类型：理论分析 + 方法/实证研究。核心资源贡献是一个统一架构 Rapidash，核心实证贡献是受控比较。
- 代码/数据/模型/许可证：论文正文和附录中没有给出代码仓库、项目页或模型下载链接；实验使用公开数据集（QM9、ShapeNet3D、CMU Motion Capture、ModelNet40），但论文未逐一说明这些数据集在本文使用方式下的许可证。**论文未提供**官方代码与许可证状态。这一点直接影响复现判断（见 §7）。

---

## 2. 摘要与核心贡献

### 2.1 摘要重构

- 背景：显式结构先验（尤其是群等变性）是否值得，存在争论。
- 问题：严格等变可能过约束；扩大容量和数据能否弥补？不同任务下应该如何取舍？
- 方法：理论分析 + 统一架构 Rapidash 的受控实证研究。
- 实验：分割、回归、生成，多数据集；比较不同等变约束、容量、数据量、对称性破缺和等变性破缺。
- 结论：与任务几何对齐时，更强约束的等变模型优于更弱约束的模型；增大表示容量不能完全消除差距；通过几何参考系做显式对称性破缺能稳定提升；通过几何输入特征破坏等变性只在任务几何合适时有帮助。

### 2.2 论文自称的贡献与证据位置

| 贡献 | 类型 | 支撑位置 | 阅读判断 |
|---|---|---|---|
| 形式化等变性与对称性破缺在表达力/泛化上的优势 | 理论 | §3.1–3.2、Cor. 3.1、Prop. D.2 | 主要是把已有结果（Bekkers et al. 2024；Lawrence et al. 2025b）接到本文设定上，新证明的增量有限但表述清楚 |
| 跨任务系统实证 | 实证 | §5、Tables 1–3、Figs. 1–5 | 论文最强的部分：同一架构内做受控比较 |
| Rapidash 统一架构 | 方法/资源 | App. B、Figs. 3、6 | 是 PØNITA 的工程扩展，强调灵活性与可控性，而非全新算子 |
| QM9 生成/性质预测与 CMU 运动预测达到 SotA | 实证声明 | Tables 1–2 | 在论文选定的指标和 baseline 下成立；但 baseline 未在同一预算下重跑，需谨慎外推 |

---

## 3. 正文顺序精读

### 3.1 原文 §1 Introduction（pp. 1–3）

作者先摆出两派：

- 一派认为严格等变会过约束、限制可扩展性，靠增大容量和数据可以补上（Qu and Krishnapriyan, 2024）；AlphaFold 通过数据增强“学”等变，是这一派的例子。
- 另一派指出只靠数据学对称性不可靠：Moskalev et al. (2023) 发现学到的对称性在分布外会迅速退化；Petrache and Trivedi (2023) 表明部分对称对齐也能改善泛化；Perin and Deny (2024) 从理论上说明 class orbit 稀疏时学习等变本身受限。

由此提出 5 个研究问题（p. 2）：

1. kernel 约束如何影响表达力与泛化；
2. 增大表示容量能否缩小强约束与弱约束模型之间的差距；
3. 数据规模如何影响两者的相对表现；
4. 何时“pose-informed symmetry breaking”有益；
5. 不同形式的等变性破缺如何影响性能。

理论部分的主张是：等变模型可以分解为保持对称性和破坏对称性的分量；泛化与 pose entropy、归纳偏置对齐程度有关（详见 §3.2 与 App. D）。

**Figure 1（p. 2）就地解读。** 横轴是训练时间（小时），纵轴是 QM9 分子生成的 molecule stability（%）。四条曲线分别是 SE(3)、SE(3)(inflated)、T₃、T₃(inflated)；虚线是 test data 的质量参考。读法：SE(3) 曲线在约 6 小时内就接近 95%，T₃ 曲线在 40 多小时后仍停在 90% 左右；把隐藏维度从 256 加到 512（inflated）只带来有限提升，T₃(inflated) 仍追不上 SE(3)。这张图同时支撑 RQ1 和 RQ2：约束合适时，收敛更快、上限更高；加容量不能完全补差距。它不能单独证明“所有任务都如此”，因为只展示了 QM9 生成一个任务。

**Figure 2（p. 2）就地解读。** 一个雷达图，比较 SE(3) 等变、SO(3)/T₃ 等变性破缺、SE(3)/SO(3) 等变性破缺三类模型在 ShapeNet 分割和生成上的表现；括号中的 60%/80%/100% 表示使用的训练数据比例。作者用两个箭头强调：等变模型在旋转测试集上泛化更好；破坏等变性有助于生成“非对称”的规范对齐形状。读图时要注意：雷达图的半径刻度很小、线条重叠，具体数值必须回 Table 2；这张图适合表达趋势，不适合单独引用精确结论。

贡献列表（p. 2）：理论分析、跨任务实证、统一架构、以及在 QM9 生成和 CMU 运动预测上的 SotA 声明。这里的“SotA”是作者在特定指标上的声明，后文需要核对 baseline 和预算。

**就近评价。** §1 的论证结构清晰，但“more constrained”并不是一个单一轴：R³ 各向同性核最受约束，R³×S² 次之，T₃ R³ 约束最少；而“SE(3) vs T₃”又和“R³ vs R³×S²”交叉。读者需要一直记住作者比较的是哪个轴，否则容易把不同结论混在一起。

### 3.2 原文 §2 Background（pp. 3–4）

设定：点云 \(X=\{x_1,\dots,x_N\}\subset\mathbb{R}^3\)，每个点有特征 \(f:X\to\mathbb{R}^C\)，邻域 \(\mathcal{N}(i)\)。一般线性层为

\[
[Lf](x_i)=\sum_{j\in\mathcal{N}(i)} k(x_i,x_j)f(x_j),
\]

其中 \(k(x_i,x_j)\in\mathbb{R}^{C\times C}\) 是核（Eq. 1, p. 3）。把线性层约束为等变，就得到群卷积：例如平移等变把核限制为相对位置 \(k(x_j-x_i)\)。

SE(3) 等变有两条路线：

- **Steerable / tensor field networks**：把特征嵌入群表示，非线性必须用专门的等变算子，否则会破坏等变性。
- **Regular group convolutions**：把特征“提升”到更大的域（如 \(\mathbb{R}^3\times SO(3)\) 或齐次空间 \(\mathbb{R}^3\times S^2\)），显式追踪群信息，因此可以直接用逐点非线性。

作者明确选择正则群卷积，理由是：本文要固定非线性等常规组件，只隔离线性层的等变约束影响（p. 3）。这是一个重要的实验设计决定——它让比较更干净，但也把结论限定在正则群卷积这一族。

正则群卷积在 \(\mathbb{R}^3\times SO(3)\) 上的形式为

\[
[Lf](x,R)=\int k(R_n^T(x-x'),R_n^TR)f(x',R)\,dx'\,dR,
\]

为了效率，本文在齐次空间 \(\mathbb{R}^3\times S^2\) 上做，积分域从 SO(3) 降到 S²，代价是核要满足一定的轴向对称约束（p. 3）。进一步简化是在 \(\mathbb{R}^3\) 上用只依赖距离的各向同性核 \(k(x_j-x_i)\)，这去掉了方向轴，但核约束更强、表达更受限。

**就近评价。** §2 把“约束强度”的几何来源讲清楚了：约束越强，假设空间越小；但“更强约束”不等于“更少参数”，因为 R³×S² 的特征图是 \(P\times O\times C\)，O 轴是结构化、相关的，不是独立通道。这一点是后文公平比较的关键，作者在 §3.1 又展开了一次。

### 3.3 原文 §3.1 Expressivity and Equivariance Constraint Analysis（pp. 3–5）

Rapidash 在 \(\mathbb{R}^3\times S^2\) 上处理 \(f:\mathbb{R}^3\times S^2\to\mathbb{R}^C\)，卷积核满足商空间 \(\mathbb{R}^3\times S^2\cong SE(3)/SO(2)\) 的对称性；这个约束通过把消息传递层条件在 Bekkers et al. (2024) 的几何不变量上自动满足（p. 3）。

**Proposition 3.1（Equivalence via Fourier Transform, p. 3）。** 在标量场 \(f:\mathbb{R}^n\times Y\to\mathbb{R}^C\)（\(Y=S^{n-1}\) 或 \(SO(n)\)）上的正则群卷积，可以先做球面 Fourier 变换、在不可约表示（irrep）系数上做 steerable 卷积、再做逆变换，从而等价实现。直观理解：S² 上的标量信号可以分解成球谐系数，这些系数按 SO(3) 的 irrep 变换；所以“正则视角”和“可导向视角”是同一件事的两种坐标。Remark 1 进一步说，Rapidash 原则上可以改写成 tensor field network，因此它继承了这一类模型的能力。

**Proposition 3.2（Universal Approximation, p. 4）。** Rapidash 作为 \(\mathbb{R}^3\times S^2\) 上的消息传递网络，在消息函数条件于双射不变量时，是 SE(3) 等变的通用逼近器；证明引用 Bekkers et al. (2024, Cor. 1.1)。这两条命题都是“继承性”结果，不是本文新证明的定理；本文的新意在于把它们用作比较框架的理论背书。

接着作者讨论计算代价与“真实表达力”。R³×S² 的特征图大小是 \(P\times O\times C\)（点数×方向数×通道），R³ 是 \(P\times C\)。即使把 \(O\times C\) 调成和加大后的 \(C\) 相当，O 轴上的特征也是结构化、相关的，不是独立通道。按假设空间大小排序（p. 4）：

\[
\text{T(3)-equivariant } \mathbb{R}^3 \text{ 卷积（约束最少）}
\;<\;
\text{SE(3)-equivariant } \mathbb{R}^3\times S^2 \text{ 卷积}
\;<\;
\text{isotropic SE(3)-equivariant } \mathbb{R}^3 \text{ 卷积（约束最多）}.
\]

注意这个排序是“约束强度/假设空间”的排序，不是参数量排序。公平比较必须在容量受控的前提下做，于是引出 RQ1–RQ3（p. 4）：

- RQ1：不同等变策略（按上述约束强弱）如何影响任务性能？
- RQ2：如果更强约束的 SE(3) 模型反而更好，增大 T(3) 模型的容量/训练时间能否补上差距？在“名义容量匹配”下如何比较？
- RQ3：数据规模如何改变 SE(3) 与 T(3) 的相对表现？在非 SE(3) 对称任务或低数据场景下，强加 SE(3) 约束是帮助还是阻碍？

**就近评价。** 这里的“约束强弱”排序有一个微妙点：T(3) R³ 的假设空间最大，但不一定包含任务需要的方向信息；SE(3) R³×S² 的假设空间较小，却把方向结构编码进去了。所以 RQ1 的本质不是“约束越少越好”，而是“约束是否与任务几何匹配”。作者在 §6 也是这么回答的。

### 3.4 原文 §3.2 Symmetry Breaking, and Generalization（pp. 4–5）

这一节借用 Lawrence et al. (2025b) 的 SymPE 框架：引入辅助变量 \(Z\)（例如 pose \(Z\in SO(3)\)），考虑随机模型 \(f(X,Z)\)，并要求联合不变性

\[
f(gX,gZ)=f(X,Z),\quad \forall g\in SO(3).
\]

模型利用 \(Z\) 的能力，体现在它隐含定义的条件分布 \(P(Z\mid X)\) 上。作者比较两种极端（p. 4）：

1. **已知 pose**：如果数据是对齐的（如 ShapeNet），\(P(Z\mid X)=\delta(Z-R_{\text{known}})\)，pose 信息是零熵的；模型 \(f(X,R_{\text{known}})\) 可以直接利用这个确定的方向。
2. **标准 SO(3) 不变模型**：不接收显式 pose，等价于 \(Z\) 服从最大熵（均匀）分布；模型无法利用任何具体方向信息。

由此得到 **Corollary 3.1（Expressivity Gain from Low-Entropy Pose Information, p. 5）**：若最优不变映射 \(f^\star(X,R)\) 非平凡地依赖规范方向 \(R\)，则 (a) 标准不变模型 \(f_{\text{inv}}(X)\)（最大熵 pose）无法表示 \(f^\star\)；(b) pose 条件模型 \(f_{\text{cond}}(X,R)\)（零熵 pose）可以表示 \(f^\star\)。

直观例子（App. D.3）：一张有 C4 对称性的桌子，标准等变分割模型无法区分四条“等价”的桌腿；如果给定规范参考系 \(R\)，\((X,R)\) 这个输入对通常不再具有原来的对称性，模型就可以区分“左前腿”和“右后腿”。生成任务同理（App. D.4）：纯 SO(3) 等变的去噪过程会保持噪声分布的 SO(3) 对称性，无法生成规范对齐的 ShapeNet 物体；把 \(R=I\) 作为条件输入，才能打破对称性、生成对齐样本。

泛化方面，作者引用 Lawrence et al. (2025b, Thm. 6.1) 的结果：联合等变的 pose 条件模型比同样输入但不等变的模型有更小的期望风险，差距来自非等变模型中与联合不变函数空间正交的分量（Prop. D.2, p. 23–24）。这是一个“有条件”的泛化结论，依赖正则性条件和分布假设，不是无条件的。

**RQ4（p. 5）**：引入显式几何信息（如 pose \(R\)）来促进对称性破缺，是否比不利用该信息的模型表现更好？

**就近评价。** 这一节把“对称性破缺”严格定义为“输出可以比输入更不对称，但模型仍保持联合等变”，与后面 §3.3 的“等变性破缺”是两件事。Cor. 3.1 本身是一个表达力命题（能否表示某个函数），不是泛化命题；泛化优势来自外部定理。阅读时不要把两者混成“pose 条件一定泛化更好”。

### 3.5 原文 §3.3 Equivariance breaking（p. 5）

Rapidash 的输入/输出层可以处理标量和向量特征：输入向量 \(v_i^{in}\)（初速度、法向等）可以被提升为球面信号，输出向量 \(v_i^{out}\)（位移等）可以从球面表示投影回来。如果这些输入被当作真正的几何对象、按 SE(3) 一致地变换，那么加入它们不会破坏整体 SE(3) 等变性，反而增强模型对几何上下文的理解。

但同一套接口也允许“受控地偏离严格等变”：把全局坐标或其他几何数据当作固定标量特征输入。标量不按 SE(3) 的向量表示变换，因此会破坏等变性（Figure 3, p. 5）。这就引出 RQ5：**在提供更多信息但牺牲等变性的代价下，性能是否提升？**

**Figure 3（p. 5）就地解读。** 图分两栏：上栏是“标量输入”→ 提升到 S² → Rapidash；下栏是“向量输入”→ 提升到 S² → Rapidash。左侧标注了每种输入对等变性的影响：坐标作为标量会破坏 SE(3)（红叹号，降到 SO(3), T(3)）；法向/速度作为标量会破坏 SO(3)（橙叹号）；全局参考系（global frame）是“对称性破缺”而非“等变性破缺”（绿叹号）。这张图是理解本文两个“破缺”概念的关键：**同一份几何信息，用标量喂进去是破坏等变性，用向量喂进去是保持等变性；而全局 frame 是在保持联合等变的前提下打破输出对称性。**

**就近评价。** §3.3 的标题叫“Equivariance breaking”，但它同时把 symmetry breaking 的接口讲完了；两个概念在 Figure 3 里并排出现，读者容易误以为是一回事。作者在 App. C 明确区分，建议阅读时先看 App. C.1–C.2 再回看 §3.3。

### 3.6 原文 §4 Related Work（p. 6）

- 群卷积谱系：从 LeCun et al. (2010) 的权值共享，到 Cohen and Welling (2016) 的 group equivariant CNN，再到 Ravanbakhsh et al. (2017)、Worrall et al. (2017)、Kondor and Trivedi (2018)、Bekkers et al. (2018)、Weiler et al. (2018)、Cohen et al. (2019)、Weiler and Cesa (2019)、Bekkers (2019)、Sosnovik et al. (2019)、Finzi et al. (2020) 等不同框架。
- 受控等变性破缺：Wang et al. (2022)、van der Ouderaa et al. (2022)、Kim et al. (2023)、Pertigkiozoglou et al. (2024) 表明适度放松等变约束可以提升性能；Petrache and Trivedi (2023) 表明部分/近似等变仍可能优于完全非等变；Xie and Smidt (2024) 做自发对称性破缺，Lawrence et al. (2025b) 用随机 canonicalization 做对称性破缺。
- 冲突证据：分子任务上高阶张量表示（NequIP、SEGNN 等）表现好；粒子物理中 Lorentz 等变模型没有明显优势（Thais and Murnane, 2023）；材料科学中大规模非等变模型可以竞争甚至更好（Qu and Krishnapriyan, 2024）；刚体模拟的 scaling 实验又支持等变模型（Brehmer et al., 2024）。作者把这些分歧归因于架构和数据设置不同，因此需要一个统一框架做受控比较——这就是 Rapidash 的定位。

**就近评价。** 这一节不是穷尽式综述，而是为“为什么要统一架构”做铺垫。它没有深入讨论“等变模型的容量效率”与“非等变模型的 scaling law”之间的理论关系，这部分留给 §6 的局限。

### 3.7 原文 §5 Experiments and Results（pp. 6–9）

#### 3.7.1 表格记号与实验目标（p. 6）

每个表格上半部分是 SE(3) 等变模型，下半部分是 T₃ 等变模型；红色/橙色叹号表示输入规格导致的等变性破缺（破坏 SE(3) 或破坏 T₃/SO(3)），加号/叉号表示选项是否使用，“-”表示该选项不可用。作者明确说：实验目标是回答 RQ，而不是刷 SotA；主表只放部分结果，完整表在附录（p. 6）。这一点很重要，评价时不能用“没超过所有 SotA”来否定论文。

**Figure 4（p. 6）就地解读。** 横轴是训练 step，纵轴是 ShapeNet 部件分割的 smoothed IoU（instance average）；曲线按“有效等变性 + 训练数据比例”编码。主要观察：SE(3)/SO(3) 曲线整体高于 T₃；使用更少训练数据时曲线下降，但强等变模型在低数据下仍保持优势；曲线随时间趋于饱和。这张图支撑 RQ3 的数据效率结论。

**Figure 5（p. 6）就地解读。** 横轴是训练时间（小时），纵轴是 QM9 性质预测的 MAE（\(\times 10^{-3}\)，越低越好）；比较 SE(3) R³×S²、SE(3) R³、T₃ R³ 等。主要观察：SE(3) R³×S² 在更短时间内达到更低 MAE；T₃ 曲线下降慢且上限高。它支撑 RQ1/RQ2：方向信息带来的收益不是靠训练更久就能补上的。

#### 3.7.2 QM9：分子性质预测与生成（p. 7）

数据：QM9（Ramakrishnan R., 2014），最多 9 个重原子、29 个原子（含氢）；使用 Gilmer et al. (2017) 的划分，train/val/test = 100K/18K/13K（p. 26）。性质预测用 MAE；生成用 atom stability、molecule stability，以及作者新定义的 discovery（jointly valid、unique、new 的比例）。baseline：EGNN、DimeNet++、SE(3)-Transformer；生成 baseline：EDM、PONITA、MuDiff。

**Table 1（p. 7）就地解读。** 行是模型变体，列包括 base type（R³ 或 R³×S²）、坐标作为标量/向量、有效等变性，以及回归 MAE（μ、α、ε_HOMO）和生成稳定性/discovery。关键数字：

| 变体 | 设置 | MAE μ ↓ | MAE α ↓ | MAE ε_HOMO ↓ | Atom stab ↑ | Mol stab ↑ | Discovery ↑ |
|---|---|---|---|---|---|---|---|
| 3 | R³×S², 坐标向量, SE(3) | **10.39** | 42.20 | 19.30 | **99.38** | **93.12** | 90.78 |
| 5 | R³×S², 坐标标量, none | 10.53 | **40.21** | **18.69** | 99.33 | 92.71 | **91.54** |
| 6 | R³, T₃ | 22.11 | 61.97 | 25.83 | 98.57 | 81.62 | 91.83 |
| 7 | R³, none | 21.40 | 58.18 | 24.54 | 98.40 | 78.48 | 89.26 |
| EGNN | 文献 | 29.0 | 71.0 | 29.0 | 98.7 | 82.0 | - |
| DimeNet++ | 文献 | 29.7 | 43.5 | 24.6 | - | - | - |
| MuDiff | 文献 | - | - | - | 98.8 | 89.9 | - |
| EGNN-EDM | 文献 | - | - | - | 99.3 | 90.7 | 89.5 |
| PONITA | 文献 | - | - | - | 98.9 | 87.8 | - |

读法：

- 性质预测：SE(3) 的 R³×S² 变体（3/4/5）明显优于 T₃ 的 R³ 变体（6/7），也优于 EGNN/DimeNet++ 的多数指标；R³×S² 比 R³-only 更好，说明方向输入和内部方向表示有用。
- 生成：变体 3 的 molecule stability 93.12 高于 MuDiff 89.9、EGNN-EDM 90.7、PONITA 87.8；atom stability 99.38 与 EGNN-EDM 99.3 基本持平；discovery 90.78 高于 EGNN-EDM 89.5。作者说“显著超过 SotA”，在 molecule stability 和 discovery 上成立，在 atom stability 上是小幅领先。
- 破坏等变性（坐标作为标量）：变体 5 相比变体 3，α 和 ε_HOMO 更好、discovery 更高，但 μ、atom stability、molecule stability 略差。这不是“全面更好”，而是任务相关。

作者解释：标量坐标有助于解决对称歧义，因此对某些性质/生成指标有利；T₃ 模型在生成上明显吃亏，尤其是 molecule stability（81.62 vs 93.12）。这个解释与 §3.2 的 pose entropy 逻辑一致，但 Table 1 本身没有做“有/无 global frame”的对照，symmetry breaking 的直接证据主要在 ShapeNet/CMU。

#### 3.7.3 ShapeNet3D：部件分割与形状生成（pp. 7–8）

数据：ShapeNet3D（Chang et al., 2015），16,881 个形状、16 类，每形状最多 6 个部件、共 50 类；使用 2,048 点采样和 Qi et al. (2017) 的划分（p. 26）。分割指标 mIoU（aligned / rotated）；生成指标 1-NNA（越低越好）。baseline：PointNeXt、DeltaConv、GeomGCNN（分割）；LION、PVD、DPM（生成）。

**Table 2（p. 8）就地解读。** 这张表信息量最大，建议按“行号 + 有效等变性 + 是否使用 global frame/标量坐标”来读。

关键对比（IoU aligned / rotated，CMU MSE）：

| 行 | 设置 | IoU aligned | IoU rotated | 说明 |
|---|---|---|---|---|
| 1 | R³, SE(3), 严格不变 | 79.08 | 79.08 | 不变模型对旋转不敏感，但绝对精度低 |
| 2 | R³, T₃ | 83.54 | 49.06 | 对齐数据尚可，旋转后崩 |
| 5 | R³×S², SE(3) | 84.27 | 84.17 | 旋转鲁棒性明显更好 |
| 7 | R³×S², SE(3), 坐标标量 | 84.75 | 84.65 | 对齐/旋转都略升 |
| 8 | 行 7 + global frame | 85.48 | 85.41 | 对称性破缺带来 +0.7 左右 |
| 11 | R³×S², SO(3), 坐标标量+向量 | 84.79 | 84.67 | — |
| 12 | 行 11 + global frame | **85.76** | **85.74** | 表中最佳之一，+0.97/+1.07 |
| 13 | R³×S², T₃ | 85.46 | 42.93 | 对齐高、旋转崩，典型 T₃ 模式 |
| 16 | R³, T₃ | 85.20 | 31.58 | 同上 |
| 17 | R³, T₃, 坐标向量 | 85.24 | 33.11 | 同上 |

主要观察：

1. **旋转鲁棒性**是区分 SE(3) 与 T₃ 的关键：SE(3) R³×S² 的 rotated IoU 多在 84–86，T₃/R³ 多在 31–49；严格不变的 R³ 模型（行 1）虽对旋转不敏感，但绝对精度只有 79。
2. **global frame（对称性破缺）稳定提升**：行 7→8、行 11→12 都提升约 0.7–1.1 IoU；CMU 上也有类似趋势（见下）。
3. **坐标作为标量（等变性破缺）**：在部分设置下对齐/旋转都略有提升（行 7 vs 行 5），但在另一些设置下旋转性能大幅下降（行 14、16–19 的 rotated 只有 31–36）。所以“标量坐标有用”不是普遍规律，取决于任务和基座。
4. **生成 1-NNA**：Rapidash 最好约 61.87（行 14），低于 DPM 62.30，但高于 LION 51.85、PVD 58.65（越低越好，所以这里不如 LION/PVD）。作者说“top generative results”是指在自己的变体中最好，不是说全面超过所有 SotA；引用时要注意。
5. **分割与文献对比**：Rapidash 最好 85.76/85.74，低于 GeomGCNN 89.10、PointNeXt 87.00、DeltaConv 86.90（aligned）。论文的目标是受控比较，不是刷榜；但这也说明“Rapidash 本身不是分割 SotA”。

#### 3.7.4 CMU Motion Capture：人体运动预测（p. 8）

数据：CMU Human Motion Capture（Gross and Shi, 2001），31 个等连接节点，预测 30 个时间步后的节点位置；按 Huang et al. (2022) 使用第 35 号受试者，200 个训练样本（p. 8、p. 27）。指标 MSE（\(\times 10^{-2}\)，越低越好）。

**Table 2 CMU 列就地解读。** 关键数字：

| 行 | 设置 | MSE | MSE rotated |
|---|---|---|---|
| 1 | R³, SE(3), 严格不变 | >100 | >100 |
| 2 | R³, T₃ | 4.95 | 24.62 |
| 7 | R³×S², SE(3) | 4.77 | 4.78 |
| 8 | 行 7 + global frame | **4.69** | **4.70** |
| 9 | R³×S², SO(3) | 8.07 | 8.05 |
| 10 | R³×S², SO(3) | 5.36 | 5.37 |
| 11 | R³×S², SO(3) | 5.21 | 5.22 |
| 12 | 行 11 + global frame | 4.88 | 4.89 |
| 13 | R³×S², T₃ | 4.73 | 32.47 |
| 16 | R³, T₃ | 5.56 | 52.68 |
| CSMPN | 文献 | 7.55 | - |
| CGENN | 文献 | 9.41 | - |
| EGNN | 文献 | 31.70 | - |
| TFN | 文献 | 66.90 | - |

观察：SE(3) R³×S² + 速度向量输入达到最低 MSE（约 4.69），优于 CSMPN 7.55；T₃ 模型在旋转测试集上 MSE 大幅上升（24–77），说明方向信息不可替代；行 1 的严格不变 R³ 模型无法预测非平凡变换的速度向量，MSE >100。global frame 在多数设置下进一步降低 MSE（行 7→8、行 11→12），支持 RQ4。

#### 3.7.5 表示容量与数据效率（p. 9）

作者把 R³ 模型的通道数放大，试图缩小与 R³×S² 的差距。Table 3（p. 8）实际比较的是“1× vs 10× normalized epoch time”（训练时长），不是容量；真正的容量对比在 App. Table 4（ShapeNet，C=256 vs C=2048）和 Table 5（CMU）。Table 3 的关键观察：

- 行 1（R³, SE(3)）：80.26/80.33 → 80.31/80.20，几乎不变；
- 行 2（R³, T₃）：83.95/52.09 → 83.87/49.63，10 倍训练时间没有提升旋转性能；
- 行 3/4（R³, none）：aligned 84.23/84.75 → 84.01/84.48，rotated 34.15/34.07 → 32.22/32.90，反而略降；
- 行 16–19（T₃/none）：同样没有实质性提升。

因此“加训练时间/容量不能补架构差距”在 ShapeNet 上是支持的；但要注意 Table 3 的标题写的是“inflated representation capacity”，表格里却只有 normalized epoch time，容量列在 App. Table 4。这是正文/附录之间的一个表述不一致，阅读时应以 App. Table 4 为准。

数据效率：Figure 4 和 App. Table 7 显示，使用 60%/80%/100% 训练数据时，强等变模型的退化更平缓；CMU 只有 200 个训练样本，SE(3) 仍能达到最低 MSE，说明低数据下等变先验更值钱。具体数字在 Table 7 中较难对齐行列，建议引用趋势而非单个数字。

#### 3.7.6 实验部分的小结

- 受控比较做得比较扎实：同一架构、同一训练流程，只改变等变约束/输入表示。
- 但“容量匹配”并不完全干净：R³ 模型通过加通道“inflated”，R³×S² 的 O 轴是结构化维度，二者不是同一意义的容量；作者用“名义容量”解释，但读者应保留疑问。
- 表格中的行号、颜色、叹号很多，主表可读性一般；精确结论要回原表。

### 3.8 原文 §6 Discussion and Conclusion（pp. 9–10）

作者逐条回答 RQ：

- **RQ1（kernel 约束）**：性能更多取决于归纳偏置是否合适、几何表达力是否足够，而不是“约束越少越好”。在 aligned ShapeNet 上，约束较少的 T₃ R³ 与更强的 SE(3) R³×S² 相当，而不是更好；在 SE(3) 关键任务（QM9 性质预测、CMU）上，R³×S² 显著优于 T₃ R³；在 SE(3) 内部，各向同性 R³ 核始终不如 R³×S²。结论：合适的归纳偏置最关键。
- **RQ2（容量）**：加容量对 T₃ 和 SE(3) 都有帮助，但不能稳定缩小 T₃ R³ 与 SE(3) R³×S² 的差距；SE(3) 往往在相同计算预算内更高效；性能随容量饱和，说明限制来自架构定义的假设空间，而不是单纯缺参数。
- **RQ3（数据）**：SE(3) 在低数据场景（CMU、减少的 ShapeNet）优势明显；即使 aligned ShapeNet 上严格 SO(3) 等变看似不必要，数据效率收益仍在。
- **RQ4（pose-informed symmetry breaking）**：global frame 在 ShapeNet 分割和 CMU 上稳定提升，符合 Cor. 3.1 的表达力解释。
- **RQ5（equivariance breaking）**：影响是任务相关的。坐标作为标量在 QM9 和 ShapeNet 生成上有帮助，可能因为捕捉了任务相关的非对称信息/绝对空间参考；但它不是万能策略，随意破坏等变性可能中性甚至有害。

局限（作者报告）：计算预算 modest（Fig. 1 每次运行 9 小时内，表格最多 1000 epochs），可能限制 RQ2 的 scaling law 探索；研究限于卷积架构和点云数据，Transformer 等其他模态留作未来工作。

结论：Rapidash 提供了一个可控比较的平台；结果给出了“何时偏好等变/非等变模型”的经验指南。

**就近评价。** §6 的回答与实验基本一致，但有两处需要保留：

1. “容量不能补差距”的证据主要来自训练时长（Table 3）和 App. Table 4 的通道放大；后者的对比是否真正“容量匹配”仍有解释空间。
2. RQ5 的“在非对齐 ShapeNet 分割上也有帮助”这句话，与 Table 2 中多数标量坐标模型 rotated IoU 大幅下降的结果并不完全一致；需要区分“某些设置/某些指标”与“普遍规律”。

---

## 4. 附录与补充材料顺序精读

### 4.1 Appendix A: Mathematical Prerequisites and Notations（p. 16）

- 群的定义与四条公理；SE(n) 的群乘法 \((x,R)(x',R')=(Rx'+x,RR')\)，单位元 \((0,I)\)。
- 群作用、传递作用、齐次空间、轨道；\(\mathbb{R}^3\) 是 SE(3) 的齐次空间；稳定子 \(H=\mathrm{Stab}_G(x_0)\)、左陪集 \(gH\)、商空间 \(G/H\)。
- 特征映射 \(f:X\to\mathbb{R}^C\) 作为齐次空间上的多通道信号；正则表示 \([\rho_X(g)f](x)=f(g^{-1}x)\)。
- 不可约表示（irrep）、球谐函数、Wigner-D 矩阵：SO(3) 的 irrep 是 \((2l+1)\times(2l+1)\) 的 Wigner-D 矩阵，中心列对应球谐 \(Y_m^{(l)}\)。
- 这一节是标准群论/表示论速览，为 §3 的 Fourier 等价和 App. B 的卷积定义服务。

### 4.2 Appendix B: Rapidash（pp. 17–19）

- Rapidash 基于 PØNITA（Bekkers et al., 2024）的 SE(3) 正则群卷积，扩展出三点灵活性：(i) 处理标量/向量输入输出；(ii) 多尺度处理（farthest point sampling）以扩展到大点云；(iii) 适配不同等变约束（SE(n) vs T(n)）。
- **B.1 Regular vs. Steerable**：正则群卷积在群/齐次空间上定义标量场，逐点非线性不破坏等变；可导向方法在 irrep 向量场上定义，非线性需要专门算子。本文选正则，理由是简单、可直接用 GELU/ReLU/SiLU、避免反复 Fourier 变换、概念上更接近标准 CNN（B.4）。
- **B.2**：给出 \(\mathbb{R}^3\times S^2\) 上的群卷积（Eq. 2）和离散形式（Eq. 3），以及三个不变量 \(a_{ij}^{(1)}=n_i^T(x_j-x_i)\)、\(a_{ij}^{(2)}=n_j^T(x_j-x_i)\)、\(a_{ij}^{(3)}=n_i^Tn_j\)（Eq. 4）。这些不变量保证核满足商空间对称性。
- **B.3**：Prop. B.1 / Cor. B.1 重申 Fourier 等价与通用逼近；证明引用 Bekkers et al. (2024)。
- **B.4**：正则视角的三个好处——激活简单、激活计算高效、概念简单；离散化 S² 带来“网格分辨率内的近似等变”，但作者认为实证上不影响性能。
- **B.5**：可分离群卷积：核分解为 \(k^{R^3}(x)k^{SO(3)}(R)k^{channel}\)，对应“空间交互 + 点wise SO(3) 卷积 + 点wise 线性层”，形成 depth-wise separable 的群卷积版本；Figure 6 对比标准 ConvNeXt block（左）与 \(\mathbb{R}^3\times S^2\) block（右），后者多了一个 Spherical Conv。实现用 LayerNorm + GELU。
- **就近评价**：Rapidash 的“新”主要在工程整合和可控性，而不是新的等变算子；论文也承认它建立在 PØNITA 上。对复现者来说，B.5 的块设计比公式更有用。

### 4.3 Appendix C: Sources of Equivariance Breaking（pp. 19–21）

这一节是全文概念区分的关键。

- **C.1 External equivariance breaking**：架构本身是 G-等变的，但输入以非等变方式给出（例如把向量坐标拆成标量三元组），导致 \(L(x_g)\neq g\cdot L(x)\)（Eq. 5）。反之，若输入按群作用正确变换，则 \(L(g\cdot v)=g\cdot L(v)\)（Eq. 6）；真正不变的特征（如 QM9 的原子类型 one-hot）满足 \(g\cdot x_{\text{inv}}=x_{\text{inv}}\)（Eq. 7），不会破坏整体不变性。
- **C.2 Internal equivariance breaking**：层内约束被放松/错误指定，例如混合等变与非等变分量、可学习偏差+正则、训练中渐进放松；可写成 \(L_{\text{broken}}=\lambda L_{\text{equiv}}+(1-\lambda)L_{\text{non-equiv}}\)（Eq. 8），\(\lambda\) 可退火。
- **C.3**：外部与内部破缺可能同时发生、相互作用；部分/近似等变仍可能优于完全非等变（Petrache and Trivedi, 2023）。
- **C.4**：本文主要研究外部破缺（输入表示，表格中的红/橙叹号）；选择 T₃ 层而不是 SE(3) 层，是“选择不同的对称群”这一架构决策，不是在同一层内放松约束。
- **C.5**：本文不做层内连续放松，只比较离散架构选择；因此与 Wang et al. (2022) 等“可学习放松”工作不同。

**与 §3.2 的对称性破缺对照**：App. C 开头明确说，Lawrence et al. (2025a) 或 App. D 的 pose-conditioning 是“保持联合等变、让输出更不对称”的 symmetry breaking；本附录讲的是“架构不再严格 G-等变”的 equivariance breaking。两词不能混用。

### 4.4 Appendix D: Analysis of Symmetry Breaking and Pose-Conditioning（pp. 21–24）

- **D.1 Prop. D.1**：若 \(f(X,Z)\) 联合 SO(3) 不变，且输出对 X 单独标准不变，则 \(f(X,Z)=f(X,I)\)，即模型完全不依赖 Z；等价于 Z 服从最大熵（Haar/uniform）分布。证明用联合不变性 + 标准不变性，三步消去 Z。这个命题说明“标准不变模型”可以看作“pose 条件模型在最大熵 pose 下的特例”。
- **D.2 Cor. 3.1 的证明**：若最优映射 \(f^\star(X,R)\) 非平凡依赖 R，则对固定 X，存在 \(R_1\neq R_2\) 使输出不同；标准不变模型 \(f_{\text{inv}}(X)\) 只能输出一个值，无法同时匹配；pose 条件模型 \(f_{\text{cond}}(X,R)\) 显式接收 R，且假设是联合不变连续函数的通用逼近器，因此可以表示。证明是表达力层面的，不涉及样本复杂度。
- **D.3 ShapeNet 分割**：标准 SO(3) 等变模型受 Curie 原理约束，输出必须尊重输入的对称性；对称桌子/近似对称飞机等会导致语义部位无法区分。给定 \(R\) 后，\((X,R)\) 的对称群通常变为平凡，模型可以区分“左前腿”“机翼上表面”。这是“确定性消歧”，与 Lawrence et al. (2025b) 的概率对称性破缺不同但效果类似。
- **D.4 ShapeNet 生成**：目标分布 \(p_1(x)\) 是规范对齐的，不是 SO(3) 不变的；纯等变去噪会保持噪声分布的对称性，无法生成对齐样本。把 \(R_{\text{target}}=I\) 作为条件输入，联合等变去噪 \(D(gx_t,t,gR)=gD(x_t,t,R)\) 可以打破对称性，生成对齐形状。这解释了为什么 global frame 对生成有帮助。
- **D.5 Prop. D.2**：在 \(P(X)\) 是 G-不变、\(P(Z|X)=\delta(Z-R)\) 等条件下，联合不变模型 \(f_{\text{cond}}\) 的期望风险不高于同样输入但不等变的 \(f_{\text{neq}}\)；差距来自 \(f_{\text{neq}}\) 中与联合不变函数空间正交的分量。这是把 Lawrence et al. (2025a, Thm. 6.1) 应用到本文设定。
- **就近评价**：D 节的理论链条完整，但依赖外部定理和“通用逼近”假设；Cor. 3.1 的证明本身不难，真正有分量的是“表达力收益”与“泛化收益”分开处理。作者没有给出有限样本下的泛化界，也没有实验直接测量 pose entropy，因此理论-实验之间仍是定性对应。

### 4.5 Appendix E: Additional Results and Discussion（pp. 24–27）

- **Table 4**：ShapeNet 分割，C=256（灰）vs C=2048（黑），比较 inflated 与 regular；趋势与主表一致：加容量有小幅提升，但不改变 SE(3) vs T₃ 的相对格局。
- **Table 5**：CMU 运动预测，inflated vs regular；同样显示容量不是主要瓶颈。
- **ModelNet40 分类（Table 6）**：9,843 训练 / 2,468 测试，40 类。关键数字：最佳 Rapidash 89.61（模型 8，R³×S², SE(3)），模型 19（R³, none）89.02，模型 4（R³, none）88.68；文献 PointNet 90.7、PointNet++ 93.0、DGCNN 92.6。作者观察：分类这种非等变关键任务上，等变模型最好，但等变破缺/非等变模型差距很小；这支持“任务几何相关性决定等变收益”。
- **Scaling 实验（Table 7）**：ShapeNet 分割用 60%/80%/100% 数据；强等变模型在数据减少时退化更平缓。表中行列较难对齐，建议只引用趋势。
- **实现细节（p. 25）**：PyTorch + PyTorch-Geometric，Weights & Biases；GPU 池 A100/A6000/A5000/1080 Ti；所有实验 7 层，R³ 的 fiber 维度 0，R³×S² 为 0 或 8；多项式次数 2；Adam，lr=1e-4，CosineAnnealing，warm-up 20 epochs。
- **数据集细节（pp. 26–27）**：QM9 划分 100K/18K/13K；ShapeNet 16,881 形状、2,048 点、Qi et al. 划分，500 epochs、lr=5e-3、wd=1e-8；CMU 31 节点、第 35 号受试者、200 训练样本、1000 epochs、lr=5e-3；ModelNet40 120 epochs、lr=1e-4；扩散模型用 Karras et al. (2022) 的随机采样器，特征/噪声 scaling + skip connection。
- **内部不一致（重要）**：p. 25 说所有实验用 lr=1e-4，但 p. 26–27 说 ShapeNet/CMU 用 lr=5e-3；p. 9 说“Tab. 3 and App. Tab. 5”支持容量结论，但 App. Table 5 是 CMU，容量表是 App. Table 4；Table 3 标题说“inflated representation capacity”，实际列是 normalized epoch time。这些不影响主结论，但会影响复现和细节核查。
- **Figure 7**：CMU 运动预测的实例示意（帧、目标、预测三条骨架）。
- **Figure 8**：任务几何复杂度谱：Classification/Regression → Segmentation → Dynamics → Generation，几何复杂度递增。这张图适合用来解释“为什么不同任务的等变收益不同”。

### 4.6 Appendix F: Implementation Details（p. 25）

与 E 节末尾重复：PyTorch、PyG、W&B、GPU 池、7 层、fiber 维度、多项式次数 2、Adam、CosineAnnealing、warm-up 20。**论文未说明**：随机种子数量、每张表的误差棒是 std 还是 sem、是否对每个 baseline 做同样的超参搜索、总计算量/总 GPU 小时、QM9 的具体训练 epoch 数、扩散模型的训练细节（噪声 schedule、采样步数等）。

---

## 5. 结果综合与假设回收

| 核心主张 | 支持证据 | 证据强度 | 结论 |
|---|---|---|---|
| 与任务几何对齐时，更强等变约束更好 | QM9 性质预测/生成；CMU；ShapeNet rotated；§6 RQ1 | 强（同一架构、多任务） | 得到支持，但“更强”需按具体轴理解（SE(3) vs T₃、R³×S² vs R³） |
| 增大容量不能完全消除差距 | Fig. 1、Table 3、App. Table 4/5、§6 RQ2 | 中强 | 支持“架构假设空间是瓶颈”，但容量匹配的定义有争议，计算预算有限 |
| 强等变更数据高效 | Fig. 4、Table 7、CMU 小数据 | 中强 | 支持，尤其低数据/旋转 OOD |
| global frame 的对称性破缺稳定有益 | Table 2 行 7→8、11→12；CMU | 中（效应量约 0.7–1.1 IoU / 0.1–0.3 MSE） | 支持，但缺少显著性检验和多 seed 统计 |
| 标量坐标的等变性破缺“任务相关” | Table 1 变体 3 vs 5；Table 2 行 5/7/9/10/14；§6 RQ5 | 中弱 | 部分支持；“有帮助”取决于任务/指标，存在反向证据 |
| Rapidash 在 QM9 生成/性质、CMU 达到 SotA | Tables 1–2 | 中 | 在论文选定指标和 baseline 下成立；baseline 未同预算重跑，生成指标口径需核对 |
| 理论分解为“保持/破坏对称性”分量 | §1、§3.2、App. D | 中 | 概念清晰，但形式结果多继承自外部工作；有限样本泛化界未给出 |

---

## 6. 结论、局限与批判性评价

### 6.1 论文结论（按证据范围重述）

在正则群卷积这一族内，当任务需要方向/几何信息时，SE(3) 等变（尤其 \(\mathbb{R}^3\times S^2\)）比 T₃/非等变更准确、更鲁棒、更数据高效；增大容量或训练时间不能稳定弥补架构层面的几何表达力差距；在保持联合等变的前提下引入规范参考系（symmetry breaking）可以稳定提升；而通过标量坐标等方式破坏等变性是否有效，取决于任务几何，不能一概而论。

### 6.2 主要优点

- **受控比较**：同一 Rapidash 架构、同一训练流程，系统地改变等变约束、输入表示、容量和数据量，这比跨论文比较更有说服力。
- **任务覆盖广**：分子性质/生成、点云分割/生成、人体运动、分类；既有不变任务也有等变任务，能显示“任务几何相关性”的调节作用。
- **概念区分清楚**：把 symmetry breaking 与 equivariance breaking 分开，并用 Figure 3/App. C 解释，这是本文对领域的概念贡献。
- **理论与实验有对应**：Cor. 3.1 的解释（pose entropy、对称歧义）与 ShapeNet/CMU 的 global frame 结果方向一致。
- **报告了误差棒和失败/无效结果**：例如 T₃ 在旋转下崩溃、标量坐标并非总有益、ModelNet40 上差距很小；没有只挑有利结果。
- **作者主动说明局限**：计算预算、架构范围、未来工作。

### 6.3 局限性

**作者报告的：**

- 计算预算 modest（9 小时/次，最多 1000 epochs），可能限制 scaling law 的探索。
- 只研究卷积架构 + 点云；Transformer、其他模态未覆盖。

**方法假设导出的：**

- 结论限定在正则群卷积、\(\mathbb{R}^3\times S^2\) 基座、SE(3)/SO(3)/T(3) 这一组对称群；不能直接外推到 steerable/tensor field 网络或一般非等变模型。
- “容量匹配”用通道数近似，R³×S² 的 O 轴是结构化维度，和 R³ 的 C 轴不是同一意义；这会影响 RQ2 的强结论。
- Cor. 3.1 / Prop. D.2 依赖通用逼近和正则性条件；没有有限样本泛化界。

**实验未覆盖/未说明的：**

- 随机种子数量、误差棒定义（std/sem）、显著性检验均未说明；表中小数点后的差异是否显著无法判断。
- baseline 没有在同一训练预算/同一数据增强下重跑；“SotA”是跨论文比较，受 baseline 调参影响。
- QM9 生成指标（atom/molecule stability、discovery）依赖采样器和后处理，论文没有给出足够细节；与 MuDiff/EGNN-EDM 的可比性需要保留。
- ShapeNet 生成 1-NNA 的对比不是全面 SotA（LION/PVD 更好），论文措辞基本谨慎，但读者容易误读“top generative results”。
- 数据许可证、代码/模型发布、总计算量未说明；复现门槛较高。

**内部一致性问题：**

- p. 25 的 lr=1e-4 与 p. 26–27 的 lr=5e-3 矛盾。
- p. 9 的“Tab. 3 and App. Tab. 5”与容量表实际位置（App. Table 4）不一致。
- Table 3 标题“inflated representation capacity”与表中 normalized epoch time 不一致。
- §6 说标量坐标“也 benefit 了 non-aligned ShapeNet segmentation”，但 Table 2 中多数标量坐标模型的 rotated IoU 明显低于对应的向量/SE(3) 模型；这句话需要更精确的限定。
- Figure 2 雷达图信息密度高、刻度小，难以支撑精确结论；应回 Table 2。

### 6.4 未来工作

**作者建议：** 把原则推广到其他模态/架构（如 Transformer）；更充分的 scaling law 研究。

**阅读者建议：**

- 在 steerable/tensor field 网络上重复同样的受控比较，检验“正则 vs 可导向”的结论是否一致。
- 引入有限样本泛化分析，把 pose entropy 与样本复杂度联系起来。
- 对 symmetry breaking 的效应做多 seed、显著性检验和效应量报告。
- 公开代码、训练配置和采样器，特别是 QM9 生成的后处理。
- 研究“何时该用标量坐标破坏等变性”的判别准则，而不是逐任务试错。

### 6.5 总体评价

真正增量：**用统一架构把“等变性强度”从一个跨论文的模糊概念变成可操控的实验变量，并给出任务相关的经验指南**。证据最强的是 QM9/CMU/ShapeNet rotated 上的“SE(3) R³×S² 优于 T₃ R³”，以及 global frame 的稳定增益；证据最弱的是“容量不能补差距”的强版本、标量坐标的普遍收益、以及生成任务的 SotA 声明。结论适用范围：正则群卷积、点云/分子/运动数据、SE(3) 相关任务；对图像、文本、Transformer 或非几何任务不能直接套用。

---

## 7. 复现与资源检查

| 项目 | 状态 | 说明 |
|---|---|---|
| 数据 | 公开 | QM9、ShapeNet3D、CMU Motion Capture、ModelNet40；论文未说明本文使用版本的许可证 |
| 代码 | **论文未提供** | 未找到官方仓库/项目页链接；Rapidash 基于 PØNITA，后者可能有公开实现 |
| 模型权重 | **论文未提供** | 未说明是否发布 |
| 训练配置 | 部分 | 层数、fiber 维度、多项式次数、优化器、学习率、epoch 数有零散说明；但 lr 存在矛盾，随机种子/数据增强/采样器细节缺失 |
| 评测代码 | **论文未提供** | 指标定义基本清楚，但生成指标的后处理未说明 |
| 硬件/计算 | 部分 | A100/A6000/A5000/1080Ti 池；Fig. 1 每次 9 小时内；总 GPU 小时未说明 |
| 复现判断 | **需要重要补充** | 仅凭论文难以完全复现；需要作者代码或大量工程补全 |

---

## 8. 关键信息索引

### 8.1 关键数字速查

| 任务/指标 | Rapidash 最佳（相关设置） | 对照 | 出处 |
|---|---|---|---|
| QM9 MAE μ ↓ | 10.39（R³×S², SE(3), 坐标向量） | EGNN 29.0；T₃ R³ 22.11 | Table 1, p. 7 |
| QM9 MAE α ↓ | 40.21（R³×S², none, 坐标标量） | EGNN 71.0；DimeNet++ 43.5 | Table 1, p. 7 |
| QM9 MAE ε_HOMO ↓ | 18.69（R³×S², none, 坐标标量） | EGNN 29.0；T₃ R³ 25.83 | Table 1, p. 7 |
| QM9 molecule stability ↑ | 93.12（R³×S², SE(3)） | MuDiff 89.9；EGNN-EDM 90.7；T₃ 81.62 | Table 1, p. 7 |
| QM9 discovery ↑ | 91.54（R³×S², none） | EGNN-EDM 89.5；T₃ 91.83 | Table 1, p. 7 |
| ShapeNet IoU rotated ↑ | 85.74（R³×S², SO(3)+global frame） | T₃ 42.93；R³ T₃ 31.58 | Table 2, p. 8 |
| ShapeNet IoU aligned ↑ | 85.76（R³×S², SO(3)+global frame） | GeomGCNN 89.10 | Table 2, p. 8 |
| ShapeNet 1-NNA ↓ | 61.87（R³×S², none） | LION 51.85；PVD 58.65；DPM 62.30 | Table 2, p. 8 |
| CMU MSE ↓ | 4.69（R³×S², SE(3)+global frame） | CSMPN 7.55；CGENN 9.41；T₃ 5.56 | Table 2, p. 8 |
| ModelNet40 acc ↑ | 89.61（R³×S², SE(3)） | PointNet++ 93.0；DGCNN 92.6 | Table 6, p. 25 |

### 8.2 图表导航

| 编号 | 位置 | 主题 | 支撑的主张 |
|---|---|---|---|
| Fig. 1 | p. 2 | QM9 分子稳定性 vs 训练时间 | 强等变更快、上限更高；加容量不补差距 |
| Fig. 2 | p. 2 | ShapeNet 分割/生成雷达图 | 等变泛化、破缺支持非对称生成 |
| Fig. 3 | p. 5 | Rapidash 输入变体 | 标量/向量输入与 symmetry/equivariance breaking |
| Fig. 4 | p. 6 | ShapeNet IoU vs steps | 数据效率、等变优势 |
| Fig. 5 | p. 6 | QM9 MAE vs 时间 | SE(3) R³×S² 更快更低 |
| Fig. 6 | p. 19 | ConvNeXt vs R³×S² block | Rapidash 的可分离群卷积实现 |
| Fig. 7 | p. 27 | CMU 骨架预测示例 | 任务示意 |
| Fig. 8 | p. 27 | 任务几何复杂度谱 | 解释任务相关性 |
| Table 1 | p. 7 | QM9 消融 | RQ1/RQ2/RQ5 |
| Table 2 | p. 8 | ShapeNet/CMU 消融 | RQ1/RQ3/RQ4/RQ5 |
| Table 3 | p. 8 | 训练时长对比 | RQ2（注意标题/列不一致） |
| Table 4/5 | p. 25 | 容量对比 | RQ2 |
| Table 6 | p. 25 | ModelNet40 | 分类任务上的趋势 |
| Table 7 | p. 26 | 数据比例 | RQ3 |

### 8.3 核心概念与缩写

| 术语 | 含义 |
|---|---|
| Equivariance / 等变性 | \(f(T_g x)=T'_g f(x)\)：输入变换，输出按对应表示变换 |
| Invariance / 不变性 | \(f(T_g x)=f(x)\)：输出不随输入变换 |
| Regular group convolution | 在群/齐次空间上定义标量场，逐点非线性安全 |
| Steerable / tensor field network | 在 irrep 向量场上定义，非线性需专门等变算子 |
| \(\mathbb{R}^3\times S^2\) | 位置-方向空间；Rapidash 的基座，\(\cong SE(3)/SO(2)\) |
| SE(3) / SO(3) / T(3) | 刚体变换 / 旋转 / 平移群；本文比较的三种约束 |
| Symmetry breaking | 保持联合等变，但让输出比输入更不对称（如 global frame） |
| Equivariance breaking | 架构不再严格 G-等变（如把坐标当标量） |
| Pose entropy / \(P(Z\mid X)\) | 模型隐含的 pose 不确定性；零熵=已知规范方向，最大熵=标准不变模型 |
| Curie's Principle | 等变映射不能产生比输入更低对称性的输出（用于解释生成/分割的对称歧义） |
| Rapidash | 本文的统一正则群卷积架构，基于 PØNITA |

### 8.4 后续可追问的问题

**背景/动机**

1. “严格等变过约束”这一派的最强证据是什么？本文是否遗漏了大规模非等变模型的最新结果？
2. 为什么只选正则群卷积？如果换成 steerable/tensor field，结论会变吗？

**方法/理论**

3. Cor. 3.1 的“表达力”结论在有限样本下如何转化为泛化优势？Prop. D.2 的正则性条件在实际模型中成立吗？
4. “容量匹配”如何定义才公平？O 轴的结构化容量与 C 轴通道容量如何换算？
5. Rapidash 与 PØNITA 的具体差异有多大？除了工程灵活性，是否有新的等变算子？

**实验**

6. 误差棒是 std 还是 sem？用了几个 seed？表中的小差异是否显著？
7. QM9 生成指标的后处理/采样器与 MuDiff、EGNN-EDM 是否完全一致？
8. 为什么 ShapeNet 生成 1-NNA 不如 LION/PVD，但作者仍称“top generative results”？
9. ModelNet40 上等变模型只比非等变高不到 1 个点，这是否说明分类任务不需要等变？
10. Table 2 中“标量坐标有助于非对齐分割”的具体行号是哪几行？与整体趋势是否矛盾？

**数据/复现**

11. 代码、模型、训练配置是否会公开？数据集许可证是什么？
12. 总计算量/总 GPU 小时是多少？9 小时/次的预算是否足以支撑 scaling 结论？

---

## 9. 一页纸总结

- **问题**：严格群等变是否值得？容量和数据能否替代架构先验？
- **方法**：Rapidash 统一架构，控制等变约束、输入表示、容量、数据量；理论用 pose entropy 解释 symmetry breaking。
- **最强证据**：SE(3) R³×S² 在 QM9/CMU/ShapeNet rotated 上显著优于 T₃ R³；10× 训练时间不能补差距；global frame 稳定提升；低数据下等变更高效。
- **最弱证据**：容量结论的“公平匹配”、标量坐标的普遍收益、生成任务的 SotA 声明、统计显著性。
- **一句话结论**：**等变性不是越多越好，而是要与任务几何对齐；当任务需要方向信息时，SE(3) R³×S² 是更划算的归纳偏置；对称性破缺（global frame）是稳定的增益，等变性破缺（标量坐标）则要看任务。**
