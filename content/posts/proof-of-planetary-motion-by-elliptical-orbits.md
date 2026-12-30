---
date: '2026-11-23T10:39:53+08:00'
draft: false
title: 'Proof of Planetary Motion by Elliptical Orbits'
tags:
  - Physics
---

# 1 行星运动椭圆轨道证明

## 1.1 极坐标系构建

以中心天体为原点构建极坐标系，设行星位置矢量为 $\vec{r}$，其极坐标表示为 $(r,\theta)$，其中 $r$ 为径向距离，$\theta$ 为极角。定义单位矢量：

$$
\begin{cases}
\vec{r} = \cos\theta\,\vec{i} + \sin\theta\,\vec{j} \\[4pt]
\vec{\theta} = -\sin\theta\,\vec{i} + \cos\theta\,\vec{j}
\end{cases}
\tag{1}
$$

## 1.2 引力加速度分解

考虑 $\vec{r} = r\cdot\vec{r}$：

$$
\begin{aligned}
\vec{v} &= \frac{d\vec{r}}{dt} = \frac{dr}{dt}\vec{r} + r\frac{d\vec{r}}{dt} \\[4pt]
&= \frac{dr}{dt}\vec{r} + r\frac{d\vec{r}}{d\theta}\frac{d\theta}{dt} \\[4pt]
&= \frac{dr}{dt}\vec{r} + r\frac{d\theta}{dt}\vec{\theta} \\[4pt]
&= v_r\vec{r} + v_\theta\vec{\theta}
\end{aligned}
\tag{2}
$$

再对速度求导得到加速度：

$$
\begin{aligned}
\vec{a} &= \frac{d\left(v_r\vec{r} + v_\theta\vec{\theta}\right)}{dt} \\[4pt]
&= \frac{d^2r}{dt^2}\vec{r} + \frac{dr}{dt}\frac{d\vec{r}}{dt} + \left(\frac{dr}{dt}\frac{d\theta}{dt} + r\frac{d^2\theta}{dt^2}\right)\vec{\theta} - r\left(\frac{d\theta}{dt}\right)^2\vec{r} \\[4pt]
&= \left[\frac{d^2r}{dt^2} - r\left(\frac{d\theta}{dt}\right)^2\right]\vec{r} + \left[r\frac{d^2\theta}{dt^2} + 2\frac{dr}{dt}\frac{d\theta}{dt}\right]\vec{\theta} \\[4pt]
&= a_r\vec{r} + a_\theta\vec{\theta}
\end{aligned}
\tag{3}
$$

根据万有引力定律，引力加速度为：

$$
\begin{cases}
a_r = -\dfrac{GM}{r^2} = \dfrac{d^2r}{dt^2} - r\left(\dfrac{d\theta}{dt}\right)^2 \\[10pt]
a_\theta = 0 = r\dfrac{d^2\theta}{dt^2} + 2\dfrac{dr}{dt}\dfrac{d\theta}{dt}
\end{cases}
\tag{4}
$$

## 1.3 方程求解

考虑对 $r\dfrac{d^2\theta}{dt^2} + 2\dfrac{dr}{dt}\dfrac{d\theta}{dt} = 0$ 两边乘以 $r$ 并整理，得到：

$$
\frac{d\left(r^2\dfrac{d\theta}{dt}\right)}{dt} = 0 \;\Rightarrow\; \frac{d\theta}{dt} = \frac{k}{r^2} \quad (k\ \text{为常数})
\tag{5}
$$

$$
\frac{dr}{dt} = \frac{dr}{d\theta}\frac{d\theta}{dt} = \frac{k}{r^2}\frac{dr}{d\theta}
\tag{6}
$$

$$
\frac{d^2r}{dt^2} = \frac{d\left(\dfrac{k}{r^2}\dfrac{dr}{d\theta}\right)}{dt} = \frac{d\left(\dfrac{k}{r^2}\dfrac{dr}{d\theta}\right)}{d\theta}\cdot\frac{k}{r^2}
\tag{7}
$$

考虑变换变量 $u = \dfrac{1}{r}$，则有：

$$
\frac{du}{d\theta} = -\frac{1}{r^2}\frac{dr}{d\theta}
\tag{8}
$$

$$
a_r = -GMu^2 = -k^2u^2\frac{d^2u}{d\theta^2} - k^2u^3
\tag{9}
$$

化简得到：

$$
\frac{d^2u}{d\theta^2} + u = \frac{GM}{k^2}
\tag{10}
$$

$$
u = C_1\cos\theta + C_2\sin\theta + \frac{GM}{k^2}
\tag{11}
$$

$$
\begin{aligned}
r &= \frac{1}{C_1\cos\theta + C_2\sin\theta + \dfrac{GM}{k^2}} \\[10pt]
&= \frac{1}{\sqrt{C_1^2 + C_2^2}\cos\left(\theta - \arctan\dfrac{C_2}{C_1}\right) + \dfrac{GM}{k^2}} \\[10pt]
&= \frac{\dfrac{k^2}{GM}}{1 + \dfrac{k^2\sqrt{C_1^2 + C_2^2}}{GM}\cos\left(\theta - \arctan\dfrac{C_2}{C_1}\right)}
\end{aligned}
\tag{12}
$$

设 $\dfrac{k^2}{GM} = ep$，$\dfrac{k^2\sqrt{C_1^2 + C_2^2}}{GM} = e$，$\arctan\dfrac{C_2}{C_1} = \theta_0$ 则有：

$$
r = \frac{ep}{1 + e\cos(\theta - \theta_0)}
\tag{13}
$$

此为椭圆在极坐标系下的标准形式，证毕。