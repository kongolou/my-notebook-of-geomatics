测量总是有误差的，误差的分配过程又被称为平差运算。简易测量平差指不涉及高等数学运算的平差运算。其研究对象往往是一段水准路线或者导线——对应一维坐标情形和二维坐标情形。

# 一维坐标情形

与坐标方位角类似，未知点的高程是通过已知点的高程和两者之间的高差推得的。

对于一段路线 A-1-2-3-B ，其起点 A 与终点 B 的高程已知，测得各段高差。现简述一维坐标情形下简易测量平差的步骤如下。

1. 计算坐标近似值

从 A 点开始，依次计算其余各点的高程。

$$
\begin{aligned}
  (H_1) &= H_A + (h_{A1}) \\
  (H_2) &= (H_1) + (h_{12}) \\
  (H_3) &= (H_2) + (h_{23}) \\
  (H_B) &= (H_3) + (h_{3B})
\end{aligned}
$$

2. 检核坐标闭合差

计算到 B 点时，其计算坐标将与已知坐标不符，其不符值称为坐标闭合差。

$$
\Delta_H=(H_B)-H_B= H_A+\sum_{1}^{n_h}{(h_i)}-H_B
$$

测量规定，坐标闭合差应小于给定的限差，否则需要重新测量。

$$
|\Delta_{H}| < \textrm{lim}
$$

3. 计算误差分配值

误差分配值又被称为观测值改正数。

在简易测量平差中，坐标闭合差只是被简单地均分了。

$$
v_{A1} = v_{12} = v_{23} = v_{3B} = -\frac{\Delta_H}{n_h}
$$

4. 计算高差改正值

接下来，依次对观测值进行平差。

$$
\begin{aligned}
  h_{A1} &= (h_{A1}) + v_{A1} \\
  h_{12} &= (h_{12}) + v_{12} \\
  h_{23} &= (h_{23}) + v_{23} \\
  h_{3B} &= (h_{3B}) + v_{3B}
\end{aligned}
$$

5. 计算坐标改正值

最后，利用高差改正值重新计算各点高程。

$$
\begin{aligned}
  H_1 &= H_A + h_{A1} \\
  H_2 &= H_1 + h_{12} \\
  H_3 &= H_2 + h_{23} \\
  H_B &\equiv H_3 + h_{3B}
\end{aligned}
$$

其中的恒等式称为终点坐标检核，即最终得到的 B 点坐标不应再产生坐标闭合差。

# 二维坐标情形

二维坐标情形下简易测量平差的步骤与一维坐标情形略有不同。

如图，对于一段导线 A-1-2-3-B ，已知 A 、 B 点坐标及起始边 A1 的坐标方位角 $\alpha_0$ ，各转角和距离的观测值已在图中标示。

![平面导线示意图](Fig1.2.png)

现简述二维坐标情形下简易测量平差的步骤如下。

1. 计算坐标方位角近似值

$$
\begin{aligned}
  (\alpha_{12}) &= \Big(\alpha_0 + (\beta_{1}) - 180\degree \Big) \bmod 360\degree \\
  (\alpha_{23}) &= \Big((\alpha_{12}) + (\beta_{2}) - 180\degree \Big) \bmod 360\degree \\
  (\alpha_{3B}) &= \Big((\alpha_{23}) + (\beta_{3}) - 180\degree \Big) \bmod 360\degree
\end{aligned}
$$

2. 正算坐标近似值

$$
\begin{aligned}
  (x_{1}) &= x_{A} + (S_{A1}) \times \cos{\alpha_{0}} \\
  (y_{1}) &= y_{A} + (S_{A1}) \times \sin{\alpha_{0}} \\
  (x_{2}) &= (x_{1}) + (S_{12}) \times \cos{(\alpha_{12})} \\
  (y_{2}) &= (y_{1}) + (S_{12}) \times \sin{(\alpha_{12})} \\
  (x_{3}) &= (x_{2}) + (S_{23}) \times \cos{(\alpha_{23})} \\
  (y_{3}) &= (y_{2}) + (S_{23}) \times \sin{(\alpha_{23})} \\
  (x_{B}) &= (x_{3}) + (S_{3B}) \times \cos{(\alpha_{3B})} \\
  (y_{B}) &= (y_{3}) + (S_{3B}) \times \sin{(\alpha_{3B})}
\end{aligned}
$$

3. 检核坐标闭合差

$$
\begin{aligned}
  \Delta_{x} &= (x_{B}) - x_{B} < \textrm{x-lim} \\
  \Delta_{y} &= (y_{B}) - y_{B} < \textrm{y-lim}
\end{aligned}
$$

4. 计算误差分配值

$$
\begin{aligned}
  v_{x_{1}} = v_{x_{2}} = v_{x_{3}} = v_{x_{B}} &= -\frac{\Delta_x}{n_x} \\
  v_{y_{1}} = v_{y_{2}} = v_{y_{3}} = v_{y_{B}} &= -\frac{\Delta_y}{n_y} \\
\end{aligned}
$$

5. 计算坐标改正值

$$
\begin{aligned}
  x_{1} &= (x_{1}) + v_{x_{1}} \\
  y_{1} &= (y_{1}) + v_{y_{1}} \\
  x_{2} &= (x_{2}) + v_{x_{2}} \\
  y_{2} &= (y_{2}) + v_{y_{2}} \\
  x_{3} &= (x_{3}) + v_{x_{3}} \\
  y_{3} &= (y_{3}) + v_{y_{3}} \\
  x_{B} &\equiv (x_{B}) + v_{x_{B}} \\
  y_{B} &\equiv (y_{B}) + v_{y_{B}}
\end{aligned}
$$

6. 反算坐标方位角改正值

$$
\begin{aligned}
  \alpha_{12} &= \alpha(x_1,\ y_1,\ x_2,\ y_2) \\
  \alpha_{23} &= \alpha(x_2,\ y_2,\ x_3,\ y_3) \\
  \alpha_{3B} &= \alpha(x_3,\ y_3,\ x_B,\ y_B)
\end{aligned}
$$

7. 反算边长改正值

$$
\begin{aligned}
  S_{12} &= \sqrt{(x_2-x_1)^2+(y_2-y_1)^2} \\
  S_{23} &= \sqrt{(x_3-x_2)^2+(y_3-y_2)^2} \\
  S_{3B} &= \sqrt{(x_B-x_3)^2+(y_B-y_3)^2}
\end{aligned}
$$

[目录](./../../README.md)
