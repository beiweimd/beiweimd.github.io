---
title: "最优化算法速成"
date: 2026-12-25T09:00:00+08:00
cover: "/images/covers/optimization-crash-course.jpg"
description: "有无约束下的最值求解"
categories: ["学习"]
tags: ["最优化", "算法", "学习笔记"]
draft: false
math: true
---

> 考试范围：第 1–5 章 + 第 8 章（第 8 章只有一个考点）。
>
> 约定：默认所有向量都是列向量；记 $g_k=\nabla f(x^k)$，$H_k=\nabla^2 f(x^k)$。

## 第一章 梯度、Hesse 矩阵与凸性

### 1.1 梯度与 Hesse 矩阵

- **梯度** $\nabla f(x)$：一阶偏导数组成的列向量。
- **Hesse 矩阵** $\nabla^2 f(x)$：二阶偏导数矩阵（梯度的偏导）：

$$
\nabla^2 f(x)=
\begin{pmatrix}
\frac{\partial^2 f}{\partial x_1^2} & \frac{\partial^2 f}{\partial x_1\partial x_2}\\[4pt]
\frac{\partial^2 f}{\partial x_2\partial x_1} & \frac{\partial^2 f}{\partial x_2^2}
\end{pmatrix}
$$

**例**：$f(x)=x_1^2+2x_2^2-2x_1x_2-2x_1-6x_2$，则

$$
\nabla f(x)=
\begin{pmatrix}
2x_1-2x_2-2\\
4x_2-2x_1-6
\end{pmatrix},\qquad
\nabla^2 f(x)=
\begin{pmatrix}
2 & -2\\
-2 & 4
\end{pmatrix}.
$$

**二次函数**：

$$
f(x)=c^T x+\frac12 x^T H x+d
\quad\Longleftrightarrow\quad
\nabla f(x)=c+Hx,\qquad \nabla^2 f(x)=H.
$$

### 1.2 凸函数

- **定义**：对任意 $x,y$ 及 $\lambda\in(0,1)$，

$$
f\big(\lambda x+(1-\lambda)y\big)\le \lambda f(x)+(1-\lambda)f(y).
$$

若取严格小于号，则为**严格凸函数**。

- **直观理解**：任取两点，函数图像必然在这两点连线（割线）的下方。
- **一阶条件**：对可微凸函数，有

$$
f(y)\ge f(x)+\nabla f(x)^T(y-x).
$$

### 1.3 正定、半正定与不定（Hesse 矩阵的定性）

| 类型 | 特征值 | 判定方法 |
|---|---|---|
| 正定 | 全部大于 $0$ | 各阶顺序主子式全大于 $0$ |
| 半正定 | 全大于等于 $0$，可能有特征值等于 $0$ | — |
| 不定 | 有正有负 | — |

### 1.4 局部极小点的判定

- 必要条件：$\nabla f(x^*)=0$（驻点）。
- 充分条件：$\nabla f(x^*)=0$ 且 $\nabla^2 f(x^*)$ **正定**，则 $x^*$ 是严格局部极小点。
- 下降方向的充要条件：对当前点 $x$，若 $\nabla f(x)^T d<0$，则 $d$ 为下降方向（反之亦然）。

## 第二章 步长与方向

迭代格式：

$$
x^{k+1}=x^k+\alpha_k d_k,
$$

其中 $d_k$ 为搜索方向，$\alpha_k$ 为步长。

- **方向 $d_k$**：最速下降法、牛顿法、共轭梯度法、拟牛顿法。
- **步长 $\alpha_k$**：（非）精确线搜索法。

### 2.1 精确线搜索

给定方向 $d_k$，寻找该方向上的最佳步长，即求一元函数的极小值问题：

$$
\varphi(\alpha)=f(x^k+\alpha d_k),\qquad
\varphi'(\alpha)=0.
$$

> 手写批注："一元函数求最值"、"基本只考这个"。

常用直接求解方法：

- 黄金分割法
- 二次插值法

### 2.2 非精确线搜索

- Wolfe 准则（两个准则）
- Armijo 准则

## 第三章 最速下降法与牛顿法

### 3.1 最速下降法（梯度下降法）

- 搜索方向：$d_k=-g_k$，其中 $g_k=\nabla f(x^k)$。
- 精确线搜索下的步长（设 $H$ 为二次函数的 Hesse 矩阵）：

$$
\alpha_k=\frac{g_k^T g_k}{g_k^T H g_k}.
$$

- 题型：求步长。写出 $\varphi(\alpha)=f(x^k+\alpha d_k)$，由 $\varphi'(\alpha)=0$ 解出 $\alpha_k$（即"精确梯度下降"）。

### 3.2 牛顿法

**普通牛顿法**：用 Hesse 矩阵修正方向，取

$$
d_k=-H_k^{-1}g_k,\qquad \alpha_k=1.
$$

**阻尼牛顿法（修正牛顿法）**：步长 $\alpha_k$ 改由线搜索确定（手写标注："混合算法"，"应该不考"）。手写稿中方向列举了 $-g_k$ 与 $-H_k^{-1}g_k$。

**修正**（当 $H_k$ 不是正定，"走不了"时）：令

$$
B_k=H_k+\mu_k I,
$$

只要 $\mu_k$ 足够大，$B_k$ 必然正定，此时取

$$
d_k=-B_k^{-1}g_k.
$$

## 第四章 共轭方向法与共轭梯度法

### 4.1 共轭方向

设 $G$ 为对称正定矩阵（这里就是 Hesse 矩阵 $H$）。若

$$
d_i^T G d_j=0\qquad(i\ne j),
$$

则称 $d_1,\dots,d_m$ 关于 $G$ 共轭。

### 4.2 共轭方向法

- 找一组非零的相互 $G$-共轭方向 $d_0,d_1,\dots,d_{m-1}$，满足 $d_i^T G d_j=0$。
- 依次沿所有方向作（精确）线搜索：

$$
x^{(1)}=x^{(0)}+\alpha_0 d_0,\quad
x^{(2)}=x^{(1)}+\alpha_1 d_1,\quad
x^{(3)}=x^{(2)}+\alpha_2 d_2,\ \dots
$$

### 4.3 共轭梯度法

引入待定系数 $\beta_k$：

$$
\beta_k=\frac{g_{k+1}^T g_{k+1}}{g_k^T g_k},
$$

$$
d_{k+1}=-g_{k+1}+\beta_k d_k.
$$

- 手写注：用梯度作为 $d_0$（即 $d_0=-g_0$），并由上式维持共轭形式得到 $d_1,\dots,d_{n-1}$。

## 第五章 拟牛顿法（BFGS）

> 手写标注："考这个"（BFGS），"公式会给"。

### 5.1 基本思想

- 与共轭方向法类似，核心是找到一个性质好的矩阵 $B_k$，替代阻尼牛顿法中的 Hesse 矩阵 $H_k$。
- 牛顿方程由

$$
-H_k^{-1}g_k=d
\quad\longrightarrow\quad
-B_k^{-1}g_k=d
\quad\Longleftrightarrow\quad
B_k d=-g_k.
$$

这样不必求 $H_k$ 的逆，更好算。

### 5.2 BFGS 修正公式

记

- 点差：$s_k=x^{(k+1)}-x^{(k)}$
- 梯度差：$y_k=g_{k+1}-g_k$

则

$$
B_{k+1}
=B_k-\frac{B_k s_k s_k^T B_k}{s_k^T B_k s_k}
+\frac{y_k y_k^T}{y_k^T s_k}.
$$

## 第八章 约束优化：KT 点

> 本章只有一个考点：验证给定点为 KT 点。

### 例题

约束优化问题

$$
\begin{aligned}
\min\quad & f(x)=x_1\\
\text{s.t.}\quad & h(x)=x_1^2+(x_2-2)^2-4=0\\
& g(x)=16-(x_1-4)^2-x_2^2\ge 0
\end{aligned}
$$

试验证 $x^*=(0,0)^T$ 为 KT 点。

### 练习

约束优化问题

$$
\begin{aligned}
\min\quad & f(x)=(x_1-2)^2+(x_2-3)^2\\
\text{s.t.}\quad & h(x)=2x_1-x_2-1=0\\
& g(x)=(x_1-2)^2-x_2\ge 0
\end{aligned}
$$

试验证 $x^*=(1,1)^T$ 为 KT 点。
