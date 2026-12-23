---
title: "开篇：用博客记录手推方程与仿真优化"
date: 2026-12-23T11:00:00+08:00
draft: false
tags: ["随笔", "物理仿真", "数值优化"]
summary: "第一篇测试文章：验证 KaTeX 公式渲染、代码块高亮与目录导航，顺便记下日常写作流程。"
math: true
ShowToc: true
---

这里是个人笔记与复习空间，主要用来记录：

- 论文里的关键方程**手推补全**；
- 从公式到代码的工程落地与数值稳定性坑点；
- 物理仿真（例如毛发仿真、约束求解、碰撞优化）里的实测对比与直觉复盘。

---

## 1. 公式渲染测试（KaTeX + Goldmark Passthrough）

行内公式测试：设节点位置为 $\mathbf{x}_n \in \mathbb{R}^{3N}$，时间步长为 $h = \Delta t$，预测位置为 $\tilde{\mathbf{x}} = \mathbf{x}_n + h \mathbf{v}_n + h^2 \mathbf{M}^{-1}\mathbf{f}_{\text{ext}}$。

块级多行对齐公式测试（隐式欧拉的优化形式 / Incremental Potential）：

$$
\begin{aligned}
\mathbf{x}_{n+1} &= \arg\min_{\mathbf{x}} \, g(\mathbf{x}) \\
g(\mathbf{x}) &= \frac{1}{2 h^2} (\mathbf{x} - \tilde{\mathbf{x}})^T \mathbf{M} (\mathbf{x} - \tilde{\mathbf{x}}) + E(\mathbf{x}) \\
\nabla g(\mathbf{x}) &= \frac{1}{h^2} \mathbf{M} (\mathbf{x} - \tilde{\mathbf{x}}) + \nabla E(\mathbf{x}) = \mathbf{0}
\end{aligned}
$$

对应的牛顿步线性系统为：

$$
\left(\frac{1}{h^2}\mathbf{M} + \nabla^2 E(\mathbf{x}^{(k)})\right) \Delta \mathbf{x} = -\nabla g(\mathbf{x}^{(k)})
$$

---

## 2. 代码块与高亮测试

```cpp
// 极简位置预测示例
for (int i = 0; i < numNodes; ++i) {
    x_tilde[i] = x[i] + dt * v[i] + (dt * dt) * gravity;
}
```

---

## 3. 日常写作备忘

推荐用 **Page Bundle** 目录方式新建文章（把图片/仿真 GIF 放在同目录下即可直接引用）：

```powershell
# 新建一篇文章目录
hugo new posts/hair-rod-derivation/index.md

# 本地实时预览（含草稿）
hugo server -D
```

文章确认没问题后，把 front matter 里的 `draft: true` 改成 `draft: false`，然后 `git add .` → `git commit` → `git push`，GitHub Actions 会在约 1 分钟内自动更新线上站点。
