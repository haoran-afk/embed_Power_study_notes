# 工作原理
## 物理基础
1. buck电路的物理基础是电感储能原理：电感在导通状态下，将电流通过电感中心核心的磁场转化为磁能，并将磁能存储在电感中；在断开状态下，由于电感的自感作用，磁场会产生电压，将电磁能转化为电能，并通过输出端向负载供电。
2. 电感期间的开关主要依靠功率器件（MOS等）实现：微控制器***调节输出的PWM波的占空比***，控制开关管的导通时间和断开时间，使得输出电压保持在预定范围内。
3. 基础拓扑结构中的电容起到平滑输出电压的作用，通过在开关管导通状态下储存电能，在断开状态下释放电能，平滑输出电压波动。
4. BUCK电路的控制通常采用***负反馈控制***，通过对输出电压进行采样，反馈给微控制器，然后微控制器调节输出的PWM波的占空比
## 经典电路
### 经典电路组成
|元件|作用|典型器件|
|---|---|---|
|功率开关管 (S)|控制能量传递时序，高频通断|N 沟道 MOSFET|
|续流二极管 (D)|开关关断时为电感电流提供回路|肖特基二极管 / 快恢复二极管|
|储能电感 (L)|存储与释放能量，平滑电流|功率电感 (带磁芯)|
|输出滤波电容 (C)|平滑输出电压，抑制纹波|电解电容 / 陶瓷电容|
|PWM 控制器|调节占空比，实现稳压|专用 IC (如 LM2596)|
### 基础拓扑结构
![[Pasted image 20260423214038.png]]
## 核心理论
### 工作原理
BUCK 电路通过开关管的周期性通断，结合电感的**[[伏秒平衡]]**原理实现降压稳压，分为不断重复的三个工作阶段：
1. 导通阶段：当开关管导通时，电感储存电能，电容充电。
   - **电流路径**：Vin → S → L → C / 负载 → GND
   - **电感状态**：电感两端电压$V_{L} = V_{in} - V_{out} > 0$,电流$\frac{di}{dt}=\frac{V_{in} - V_{out}}{L}$
   - **电容状态**：电容充电，维持输出电压稳定
1.  关断阶段:当开关管关闭时，**电感和电容之间的能量**被传递到负载上，此时电感中的电流仍然存在，它会继续流向负载。
   - **电流路径**：L → C / 负载 → D → L（续流回路）
   - **电感状态**：电感电流不能突变，电压极性反转，$V_L = -V_{out} < 0$，电流 $i_L$ 线性下降（$\frac{di}{dt} = -\frac{V_{out}}{L}$），释放储存能量
   - **电容状态**：电容放电，补偿电感电流下降，维持输出电压
1. 续流阶段：在电感电流流向负载后，开关管关闭，此时电感中的电流无法立即消失，会逐渐消失为0，也就是会逐渐变小，因此由公式$V_{L} = L\frac{di}{dt}$知，电感两端电压会随着电感电流的减小变为负值，直至二极管被导通，同时电流要有回路，因此就相当于电感通过自身的特性使二极管导通，对负载续流放能。
### 工作模式
根据电感电流是否连续，BUCK 电路分为三种工作模式
#### 连续导通模式（CCM）
- **定义**：电感电流 i_L 在整个开关周期内始终大于 0，无归零时刻
- **适用场景**：中高负载（大电流），输出纹波小，控制稳定性好
#### 断续导通模式（DCM）
- **定义**：开关管关断后期，电感电流下降至零并保持至下一周期开始
- **适用场景**：轻负载，效率可能更高，但纹波较大
#### 临界导通模式（BCM）
- **定义**：CCM 与 DCM 的边界状态，电感电流仅在开关周期结束瞬间归零
- **适用场景**：负载范围宽的高效设计，如 LED 驱动、适配器
- **关键特性**：
    - 兼具 CCM 与 DCM 的部分优点，开关损耗较低
    - 控制器需检测电感电流过零信号，实现同步开通
#### 模式判断与临界电感
BUCK 电感电流 $I_{L}​$ 是**三角波**：
- 开关开通：电流**上升**
- 开关关断：电流**下降**

|模式|电感电流特征|
|---|---|
|**CCM 连续**|一个周期结束，电流**始终＞0**，从不断流|
|**BCM 临界**|周期**刚好结束那一刻**，电流降到 **=0**|
|**DCM 断续**|周期还没结束，电流就提前降到 0，后面一段没电流|
因此:
- 负载越轻（输出电流越小），越容易断流、进 DCM；
- 想要**全负载范围都工作在 CCM**，必须保证：**最轻负载时，也不会断流**。
电感电压电流关系：
$$
\Delta{I}=\frac{V*\Delta{t}}{L}
$$
^1f0ae7
- V：电感两端电压
- $\Delta{t}$：作用时间
- L 越大 → 电流变化越**慢**
- L 越小 → 电流变化越**快**
因此,我们可以通过BCM临界模式得到临界电感:电感电流从峰值降到**刚好为 0**，波形是完整三角波。
电流此时的状态:
- 电感**平均电流** = 输出负载电流
- 三角波从 0 到 $\Delta{I}​$，平均值：$I_{out(min)}=\frac{\Delta{I_{L}}}{2}$
- $\Delta{I_{L}}$:**电感一整个周期，电流从最高点跌到最低点的变化幅度**。
在关断(续流阶段)下,V可以近似为$V_{out}$
因此,临界电感为:
$$
L_{crit}=\frac{V_{out}*T_{off}}{(2*I_{out(min)}}
$$
# [[伏秒平衡]]与输出电压公式
由于工业上往往使用CCM模式,这里包括之后的研究仅针对CCM工作模式展开
## 前提
- 工作在 **CCM 连续导通模式**（工业常规用法）
- 理想器件：忽略 MOS 管压降、二极管压降、线路损耗
- 电路**稳态**：一个周期结束后，电感电流、电压波形完全重复
- 开关周期：$T_{s}=T_{ON}+T_{off} ,f_{s}=\frac{1}{T_{s}}$
- 占空比定义:$D=\frac{T_{on}}{T_{s}},1-D=\frac{T_{off}}{T_{s}}$ ^481745
## 开关导通电压
通过电路分析可知:
$$
V_{L_{on}}=V_{in} - V_{out}
$$

^7709fd

## 开关关断电压
通过电路分析可知:
$$
V_{L_{off}}= - V_{out}
$$
## 输出电压公式
[[伏秒平衡#^fcc89a|基于伏秒平衡的基本定理,可知:周期内电感两端电压之积分为零]],即:
$$
V_{on}*T_{on}+V_{off}*T_{off} = 0
$$
带入后可以推得:
$$
V_{out} = D*V_{in}
$$
# BUCK电路纹波计算
BUCK 电感电流是**直流 + 三角波动**：
- 直流分量 = 负载平均电流$I_{out}$
- 交流波动分量 = **电流纹波 $\Delta{L}$​**（峰峰值）
- 稳态 CCM：开关导通电流上升、开关关断电流下降，**上升幅度 = 下降幅度**。
## 电流纹波
[[#^1f0ae7|由于电感与电流的关系]],以及[[#^7709fd|导通状态下的电压方程]],以及[[#^481745|占空比的定义]]我们可以得到,此时的电流纹波:
$$
\Delta{I_{L}} =\frac{(V_{in}-V_{out})*D}{L*f_{s}} 
$$
## 电压纹波
实际输出纹波由**两项叠加**：$\Delta{V_{out}=\Delta{V_{C}}+\Delta{V_{ESR}}}$
其中:
- $\Delta{V_{C}}$:电容纯充放电纹波（理想电容）
- $\Delta{V_{ESR}}$:电容等效串联电阻纹波（**工业主要成分**）
### 纯电容充放电纹波
电感电流是**三角波**，交流分量全部流入 / 流出输出电容。
三角波对电容充放电，电荷变化量：
$$
\Delta{Q} = \frac{1}{8}\cdot{\frac{\Delta{I_{L}}}{f}}
$$
电压与电荷的关系:
$$\Delta{V_{C}} = \frac{\Delta{Q}}{C}$$
联立可得:
$$\Delta{V_{C}} = \frac{\Delta{I_{L}}}{8\cdot{f\cdot(C)}}$$
### ESR 电阻纹波
实际电容存在串联等效电阻 ESR，波动电流$\Delta{I_{L}}$时:
$$\Delta{V_{ESR}} = \Delta{I_{L}}\cdot{R_{ESR}}$$
### 总的电压纹波
$$\Delta{I_{L}} =\frac{(V_{in}-V_{out})*D}{L*f_{s}}$$
$$\Delta{V_{C}} = \frac{\Delta{I_{L}}}{8\cdot{f\cdot(C)}}$$
$$\Delta{V_{ESR}} = \Delta{I_{L}}\cdot{R_{ESR}}$$
联立可得:
$$\Delta{V} =\frac{(V_{in}-V_{out})*D}{L*f_{s}^2*C}+\frac{(V_{in}-V_{out})*D*R_{{ESR}}}{L*f_{s}}$$
# BUCK电路的效率计算
效率计算方法
$$\eta = \frac{P_{out}}{P_{in}}*100\% $$
$$\eta = \frac{P_{out}}{P_{out}+P_{lost}}*100\% $$
1. 上管 MOS 导通损耗:$P_{Q} = I_{out}^2*R_{ds(on)}*D$
2. 续流二极管损耗:$P_{D} = V_{down}*I_{out}*(1-D)$(这是主要的损耗)
3. 电感 DCR 铜损:$P_{D} = I_{out}^2*R_{DCR}$
4. 开关损耗:$P_{sw}=\frac{1}{2}V_{in}I_{out}(t_{r}+t_{f})f_{sw}$(由于开关管的损耗往往忽略,这一项建议清零)
则,总损耗为:
$$\eta = \frac{P_{out}}{I_{out}^2*R_{ds(on)}*D+V_{down}*I_{out}*(1-D)}+ I_{out}^2*R_{DCR}$$
# 同步BUCK电路
由于两者基本原理相同,仅是用mos管替换了二极管,这里不再赘述,仅列出不同:

|对比项|异步 BUCK（经典版）|同步 BUCK（优化版）|
|:--|:--|:--|
|核心差异|续流依靠二极管|用下管 MOSFET（同步管）替代续流二极管|
|续流元件|肖特基二极管 / 快恢复二极管|N 沟道 MOSFET（低 Rds (on)）|
|功率器件数量|1 个上管 MOSFET + 1 个续流二极管|2 个 MOSFET（上管 + 下管同步管）|
|核心损耗项|续流二极管正向压降损耗（PD​=VF​⋅Iout​⋅(1−D)）|下管 MOS 导通损耗（Pcond_L​=Iout2​⋅Rds(on)L​⋅(1−D)）+ 死区体二极管损耗|
|控制复杂度|低，无需死区时间设计，单路 PWM 驱动|高，需设计死区时间（防上下管直通），双路 MOS 驱动（上管需自举 / 电荷泵）|
|死区时间|无|必须有（tdead​），需匹配 MOS 开关延迟|
|电流方向|单向（仅正向电流，最低为 0）|双向（支持负电流，可反向续流）|
|效率表现|中低（80%-85%），大电流下因二极管损耗急剧下降|高（90%-95%），低压大电流场景优势显著，损耗远低于异步|
|输出纹波|较大（二极管正向压降波动）|较小（MOS 导通电阻稳定，无二极管压降波动）|
|适用场景|高压小电流（如 12V→5V/1A）、低成本、低复杂度设计|低压大电流（如 12V→1.8V/20A）、高效率需求（服务器、CPU 供电）、高频应用|
|典型器件搭配|上管 MOS + 肖特基二极管（如 SS34）|上管 MOS + 低 Rds (on) 下管 MOS（如 AO3401）/ 集成 DrMOS|

# BUCK电路小信号建模
## 前提约束与建模思路
### 建模思路
1. 由于电路中存在开关器件这一个非线性的电路器件,而其导通状态和关断状态可以视为线性状态,故而我们将其分开进行状态研究
2. 这里因循守旧,采用状态空间建模平均法的方法,至于为什么大家可以自行去网上检索一下,嘻嘻
3. 我们在电路建模中一般选取电感和电容上的进行建模
### 建模前提
- **工作模式约束**：电路必须工作在**连续导通模式（CCM）**，电感电流在整个开关周期内始终大于 0，无断续阶段（状态空间平均法对 DCM 模式不适用，工业电源也默认采用 CCM）。
- **理想器件假设**：忽略功率开关管、续流二极管的压降与寄生参数，忽略线路寄生电感、电阻，仅考虑线性 RLC 元件。
- **频率约束**：**开关频率$f_{s}$远高于控制环路带宽（即小信号扰动频率）**，保证状态变量的周期平均值是 “慢变信号”，在单个开关周期内近似不变，平均过程有效。
- **线性元件约束**：电感、电容工作在线性区，无磁饱和、介质非线性等问题，参数 L、C、R 为常数。在高精度场景中可以通过**温度传感器实现温变补偿**
- **小信号假设**：所有扰动量远小于其直流稳态值，因此可以忽略二阶小量（两个扰动量的乘积项），实现系统线性化。
### 符号约束
| 符号 / 表达式                     | 含义说明                                                                                                |
| :--------------------------- | :-------------------------------------------------------------------------------------------------- |
| $i_{L}(t)$                   | 电感电流（状态变量）                                                                                          |
| $u_{0}(t)$                   | 输出电容电压（即输出电压，状态变量）                                                                                  |
| $T_{s}(t)$​                  | 开关周期，Ts​=1/fs​，fs​ 为开关频率                                                                            |
| $\langle x(t) \rangle_{T_s}$ | 变量 x(t) 在一个开关周期内的时间平均值，定义为$\langle x(t) \rangle_{T_s} =\frac{1}{T_{s}}\int_{t}^{T_{s}}x(\tau)d\tau$ |
| $X$（大写）                      | 变量的直流稳态值                                                                                            |
| $\hat{x}(t)$                 | 变量的小信号扰动量，如 $\hat{i_{L}}$、$\hat{u_{o}}$、$\hat{u_{in}}$、$\hat{d}$                                    |
| $x(t) = X + \hat{x}(t)$      | 变量的分解形式，满足$\hat{x}(t)\ll X$                                                                         |
| $d(t) = D + \hat{d}(t)$      | 占空比的分解形式，D=Ton​/Ts​ 为稳态占空比，$\hat{d}$为占空比扰动                                                          |

## 同步BUCK电路的时域建模
![[Pasted image 20260425003059.png]]
### 分阶段建模
#### 导通情况
电流走向如下图所示
![[Pasted image 20260425003218.png]]
基于基尔霍夫电压公式:
$$ 
\begin{cases}  
 V_{in} = L \cdot \dfrac{di_L}{dt} + V_c  \\
 V_c = R \left( i_L - C \cdot \dfrac{dV_c}{dt} \right)  \\
 V_o = V_c  
\end{cases} 
 $$
 此时我们可以列写出状态空间矩阵的形式:
 $$ 
\begin{cases}  
 \dfrac{di_L}{dt} = -\frac{1}{L} V_c +\frac{1}{L}V_{in}  \\
 \dfrac{dV_c}{dt}  = \frac{1}{C} \cdot i_L - \frac{1}{R \cdot C} \cdot V_c  \\
 V_o = V_c  
\end{cases} 
 $$
 列写出矩阵形式
 $$
\begin{cases}  
\begin{bmatrix}\dot{i}_{L} \\\dot{V}_{C}\end{bmatrix}=\begin{bmatrix}0 &-\frac{1}{L} \\\frac{1}{C} &- \frac{1}{R \cdot C}\end{bmatrix}\cdot\begin{bmatrix}i_{L} \\V_{C}\end{bmatrix}+\begin{bmatrix} \frac{1}{L}\\0\end{bmatrix}V_{in} \\
V_{o}=\begin{bmatrix} 0&1\end{bmatrix}\cdot\begin{bmatrix}i_{L} \\V_{C}\end{bmatrix}
\end{cases} 
 $$
#### 关断状态
 电流走向如下图所示
 ![[Pasted image 20260425004321.png]]
 基于基尔霍夫电压公式
 $$ 
\begin{cases}  
-L \cdot \dfrac{di_L}{dt} =  V_c  \\
 V_c = R \left( i_L - C \cdot \dfrac{dV_c}{dt} \right)  \\
 V_o = V_c  
\end{cases} 
$$
此时我们可以列写出状态空间矩阵的形式:
$$
\begin{cases} \dfrac{di_L}{dt} = -\frac{1}{L} V_c \\ \dfrac{dV_c}{dt} = \frac{1}{C} \cdot i_L - \frac{1}{R \cdot C} \cdot V_c \\ V_o = V_c \end{cases} 
$$
列写出矩阵形式
$$ \begin{cases} \begin{bmatrix}\dot{i}_{L} \\\dot{V}_{C}\end{bmatrix}=\begin{bmatrix}0 &-\frac{1}{L} \\\frac{1}{C} &- \frac{1}{R \cdot C}\end{bmatrix}\cdot\begin{bmatrix}i_{L} \\V_{C}\end{bmatrix}+\begin{bmatrix} 0 \\0\end{bmatrix}V_{in} \\ V_{o}=\begin{bmatrix} 0&1\end{bmatrix}\cdot\begin{bmatrix}i_{L} \\V_{C}\end{bmatrix} \end{cases} $$
### 状态空间平均法建模
定义平均状态方程算子:$\langle x(t) \rangle_{T_s} =\frac{1}{T_{s}}\int_{t}^{T_{s}}x(\tau)d\tau$ 
定义常数矩阵:
$$
 \begin{cases}
A_{1} = \begin{bmatrix}0 &-\frac{1}{L} \\\frac{1}{C} &- \frac{1}{R \cdot C}\end{bmatrix},B_{1} = \begin{bmatrix} \frac{1}{L}\\0\end{bmatrix},C_{1} = \begin{bmatrix} 0&1\end{bmatrix}\\
A_{2} = \begin{bmatrix}0 &-\frac{1}{L} \\\frac{1}{C} &- \frac{1}{R \cdot C}\end{bmatrix},B_{2} = \begin{bmatrix} 0\\0\end{bmatrix},C_{2} = \begin{bmatrix} 0&1\end{bmatrix}
\end{cases}
$$
定义状态变量:
$$
x = \begin{bmatrix}i_{L} \\V_{C}\end{bmatrix},\dot{x}=\begin{bmatrix}\dot{i}_{L} \\\dot{V}_{C}\end{bmatrix}
$$
由平均状态方程算子，我们可以得到在不同占空比的下的方程：
$$
A = DA_{1} + (1-D)A_{2} 
$$
$$
B = DB_{1} + (1-D)B_{2}
$$
$$
C = DC_{1} + (1-D)C_{2}
$$
可以得到:
$$
A = A_{1} = A_{2} = \begin{bmatrix}0 &-\frac{1}{L} \\\frac{1}{C} &- \frac{1}{R \cdot C}\end{bmatrix}
$$
$$
B = \begin{bmatrix} \frac{D}{L}\\0\end{bmatrix}
$$
$$
C=C_{1} = C_{2} = \begin{bmatrix} 0&1\end{bmatrix}
$$
依据状态空间的一般形式,可以得到总的状态空间:
$$
\begin{cases}
\dot{X} = A \cdot{X}+B\cdot{U}  \\
Y = C\cdot X + E\cdot U
\end{cases}
$$
由于在直流工作下,当电路处于稳态的状态下,变化量的倒数为零,因此可以得到余下:
$$
\begin{cases}
Y = -C\cdot A^{-1}\cdot B\cdot U + E \cdot U \\
U = V_{in} \\
A^{-1} = \begin{bmatrix}-\frac{L}{R} & C \\-L&0\end{bmatrix} \\
B = \begin{bmatrix} \frac{D}{L}\\0\end{bmatrix} \\
C = \begin{bmatrix} 0&1\end{bmatrix} \\
E = 0
\end{cases}
$$
将A B C D E带入可以解得:
$$
Y = D\cdot V_{in}
$$
这与我们对buck电路的理论推导相同
## 小信号建模
实际工况中,哪怕工作期间处于稳态,也会有各式各样的扰动、直流分量等，故而我们依靠小信号建模的基本知识对电路进行小信号建模
小信号建模的本质是：**将开关变换器的非线性大信号方程，在稳态工作点处线性化，得到适用于控制设计的线性时不变模型**。
步骤分为 3 步：
1. **变量分解**：将所有变量拆分为「直流稳态分量」+「交流小信号扰动分量」；
2. **代入大信号方程**：将分解后的变量代入平均状态方程；
3. **线性化化简**：抵消稳态项、忽略二阶小量（扰动乘积项），得到线性的小信号状态方程。
### 信号分解
$$
\begin{cases}
X = X_0 + \hat{x} = \begin{bmatrix} I_L \\ V_C \end{bmatrix} + \begin{bmatrix} \hat{i}_L \\ \hat{v}_c \end{bmatrix} \\
U = U_0 + \hat{u} = V_{in} + \hat{v}_{in} \\
D = D_0 + \hat{d} \\
Y = Y_0 + \hat{y} = V_o + \hat{v}_o \\
B(D) = B_0 + \hat{b},\quad B_0 = D_0 B_1,\quad \hat{b} = B_1 \hat{d}
\end{cases}
$$
尤其需要注意B对应的化简:B矩阵是占空比D的函数，因此B也需要分解为稳态项 + 扰动项
### 带入并线性化
大信号的状态空间方程:$\dot{X} = A \cdot{X}+B\cdot{U}$
带入后得到:
$$
\dot{(X_0 + \hat{x})} = A(X_0 + \hat{x}) + (B_0 + \hat{b})(U_0 + \hat{u})
$$
接下来逐项进行化简:
- 左边:由于在直流稳态的情况下$\dot{X_0}$为零,但是小信号变化变量快,无法进行忽略,因此等式左边仅剩下$\dot{\hat{x}}$
-  右边展开后获得:$A X_0 + A \hat{x} + B_0 U_0 + B_0 \hat{u} + \hat{b} U_0 + \hat{b} \hat{u}$
	- 稳态下的变化量为零,那么[[#状态空间平均法建模|由于之前的结论]]我们可以得到:$A X_0 + B_0 U_0 = 0,\quad \dot{X_0}=0$
	- 基于小信号建模的基本理论,我们可以忽略掉二阶小信号:$\hat{b} \hat{u} \approx 0$

通过化简之后,我们可以得到小信号建模的方程
$$
\dot{\hat{x}} = A \hat{x} + B_0 \hat{v}_{in} + B_d \hat{d}
$$
其中$B_d = B_1 V_{in} = \begin{bmatrix} \dfrac{V_{in}}{L} \\ 0 \end{bmatrix}$
而,$Y = C X + E U,\quad E=0$,我们带入小信号量之后可以得到:$\hat{y} = C \hat{x}$
结合之后就会得到小信号的空间模型:
$$
\begin{cases} \dot{\hat{x}} = \underbrace{ \begin{bmatrix} 0 & -\dfrac{1}{L} \\ \dfrac{1}{C} & -\dfrac{1}{RC} \end{bmatrix} }_{ A } \hat{x} + \underbrace{ \begin{bmatrix} \dfrac{D_0}{L} \\ 0 \end{bmatrix} }_{ B_{0} } \hat{v}_{in} + \underbrace{ \begin{bmatrix} \dfrac{V_{in}}{L} \\ 0 \end{bmatrix} }_{ B_{d} } \hat{d} \\[6pt] \hat{v}_o =\underbrace{  \begin{bmatrix} 0 & 1 \end{bmatrix} }_{ C } \hat{x} \end{cases}
$$
# 传递函数以及控制
## 控制对象的传递函数推导
对小信号状态方程做零初始条件的**拉普拉斯变换**,即$\dot{\hat{x}}(s) = s \hat{x}(s)$,可得到:
$$
s \hat{x}(s) = A \hat{x}(s) + B_0 \hat{v}_{in}(s) + B_d \hat{d}(s)
$$
整理一下可以得到:
$$
(sI - A) \hat{x}(s) = B_0 \hat{v}_{in}(s) + B_d \hat{d}(s)
$$
其中:
$$
I=\begin{bmatrix}1&0\\0&1\end{bmatrix}
$$
$$
sI - A = \begin{bmatrix} s & \dfrac{1}{L} \\ -\dfrac{1}{C} & s + \dfrac{1}{RC} \end{bmatrix}
$$
此时,我们就要依靠根据[[#分阶段建模|基尔霍夫电压公式得到的状态空间的表达式]]进行下一步的推导
### 占空比->电感电流控制
我们可以先忽略输入电压扰动(在输入电压上加上一些电容滤波或者干脆加上软件滤波即可):$\hat{x}(s) = (sI - A)^{-1} B_d \hat{d}(s)$
我们以占空比为输入,可以得到电感电流的传递函数:
$$
G_{id}(s) = \frac{\hat{i}_L(s)}{\hat{d}(s)} = \begin{bmatrix} 1 & 0 \end{bmatrix} \cdot (sI - A)^{-1} B_d
$$
带入可得传递函数:
$$
G_{id}(s) = \frac{\dfrac{V_{in}}{L} \left( s + \dfrac{1}{RC} \right)}{s^2 + \dfrac{1}{RC} s + \dfrac{1}{LC}}
$$
### 占空比->输出电压的传递模型
$$
G_{vd}(s) = \frac{\hat{v}_o(s)}{\hat{d}(s)} = C \cdot (sI - A)^{-1} B_d
$$
带入可得:
$$
G_{vd}(s) = \frac{V_{in}}{LC s^2 + \dfrac{L}{R} s + 1}
$$
### 输入电压->输出电压
$$
G_{vg}(s) = \frac{\hat{v}_o(s)}{\hat{v}_{in}(s)} = \frac{D_0}{LC s^2 + \dfrac{L}{R} s + 1}
$$
### 电感电流->输出电压
$$
G_{vi}(s) = \frac{\hat{v}_o(s)}{\hat{i}_L(s)} = \frac{R}{RCs + 1}
$$
## 同步buck电路双环设计
### 电流内环
#### 电流内环被控对象
控制器输出 → 电感电流:
$$
G_{i\_obj}(s) = \frac{1}{U_c} \cdot G_{id}(s) = \frac{V_{in} (RCs + 1)}{U_c (RLCs^2 + Ls + R)}
$$
此时这个内环的输入为,电流环 PI 控制器的输出控制量
- 它不是直接的占空比 d(s)，而是**调制波控制量**：在模拟电路里是调制波电压，在数字控制里是定时器比较寄存器（CCR）的数值。
- 它需要经过 PWM 调制环节才能转换成实际的占空比 d(s)。
- Uc​ 是 **PWM 调制环节的载波幅值**，也就是三角波 / 锯齿波的峰值
#### 电流内环的控制器
采用PI控制:
$$
G_i(s) =  k_{ip} + \frac{k_{ii}}{s}
$$
#### 电流内环的传递函数
电流环开环传递函数（含电流采样系数$K_{Li}$）
$$
G_{i\_ol}(s) = G_i(s) \cdot G_{i\_obj}(s) \cdot K_{Li}
$$
闭环传递函数:
$$
G_{i\_cl}(s) = \frac{G_i(s) \cdot G_{i\_obj}(s)}{1 + G_i(s) \cdot G_{i\_obj}(s) \cdot K_{Li}}
$$
#### 理解
1. 输入为误差:电感电流误差信号(参考值-实际值)
	- 参考值为电压环的输出,或者实际设定值
	- 实际值为电感电流通过**分流电阻 + 运放差分放大**，转换成 MCU ADC 量程内（比如 0~3.3V）的电压信号，送入 MCU 的 ADC 引脚,然后再用采样系数转化为实际值$i_{Lf} = ADC_{val} *K_{Li}$($K_{Li}$由分流电阻、运放增益、ADC 参考电压共同决定）
2. 电流环 PI 控制器的**直接输出是PWM 调制控制量** 后续经过 1/Uc​转换为占空比
	- 输出的PWM 调制控制量,也就是CCR,而Uc​也就是ARR,占空比就是CCR/ARR
3. 当电流环稳定时,电流环的闭环传递函数可以近似为1,这样电压环的传递函数就变成了一个一阶环节
### 电压外环
#### 电压环被控对象
电流环闭环后,其被控对象为
$$
G_{u\_obj}(s) = G_{i\_cl}(s) \cdot G_{vi}(s)
$$
工程时,将电流闭环检测为1
$$
G_{u\_obj}(s) \approx \frac{R}{RCs + 1}
$$
#### 电压环控制器
$$
G_u(s) = \frac{k_{up} (s + z_u)}{s} = k_{up} + \frac{k_{iu}}{s}
$$
#### 电压环传递函数
电压环开环传递函数（含电压采样系数K_u）
$$
G_{u\_ol}(s) = G_u(s) \cdot G_{u\_obj}(s) \cdot K_u
$$
电压环闭环传递函数
$$
G_{u\_cl}(s) = \frac{G_u(s) \cdot G_{u\_obj}(s)}{1 + G_u(s) \cdot G_{u\_obj}(s) \cdot K_u}
$$
# 相关参数计算
## 前置参数定义
### 主功率参数 
 $V_{in}$：输入直流电压 
 $V_o$：额定输出电压 
 $L$：滤波电感 
 $C$：输出滤波电容 
 $R$：额定负载电阻 
### 控制时序参数 
$f_s$：PWM开关频率 
$T_s$= $\dfrac{1}{f_s}$：
### 开关周期 
$U_c$ = ARR：PWM定时器自动重装值(载波峰值) 
采样系数 
$K_{Li}$：电感电流采样换算系数 
$K_u$：输出电压采样换算系数
## 电流内环 PI 参数设计
### 控制对象
$$
G_{i\_obj}(s) = \frac{1}{U_c} \cdot \frac{V_{in} (RCs + 1)}{RLCs^2 + Ls + R} \cdot K_{Li}
$$
### PI控制器形式
$$
G_i(s) = \frac{k_{ip} (s + z_i)}{s} = k_{ip} + \frac{k_{ii}}{s}
$$
其中:
- $k_{ip}$：电流环比例系数
- $k_{ii}$:电流环积分系数
- $z_i$:PI 零点角频率,$z_i = \frac{k_{ii}}{k_{ip}}$对应频率$f_{iz} = \frac{z_{i}}{2\pi}$
### 穿越频率与零点频率设计
按照电力电子通用规则设置频率参数：
$$
\begin{cases} f_{ic} = \frac{f_s}{10} \\ f_{iz} = \frac{f_{ic}}{3} \end{cases}
$$
### 参数求解
电流环开环传递函数：
$$
G_{i\_ol}(s) = G_i(s) \cdot G_{i\_obj}(s)
$$
穿越频率处开环模值为 1：
$$
\left| G_{i\_ol}(j\omega_{ic}) \right| = 1
$$
代入展开计算：
$$
\left| \frac{k_{ip} (j\omega_{ic} + z_i)}{j\omega_{ic}} \cdot \frac{1}{U_c} \cdot \frac{V_{in} (j\omega_{ic}RC + 1)}{RLC(j\omega_{ic})^2 + L j\omega_{ic} + R} \cdot K_{Li} \right| = 1
$$
求解得到比例系数，积分系数计算公式：
$$
k_{ip} = \frac{U_c}{V_{in} \cdot K_{Li}} \cdot \frac{\omega_{ic}}{\sqrt{\omega_{ic}^2 + z_i^2}} \cdot \frac{\sqrt{\left(R-LC\omega_{ic}^2\right)^2 + \left(L\omega_{ic}\right)^2}}{\sqrt{\left(\omega_{ic}RC\right)^2 + 1}}
$$
$$
k_{ii} = k_{ip} \cdot z_i
$$
$$
f_{ic} = \frac{f_s}{10},\quad f_{iz} = \frac{f_{ic}}{3},\quad  \omega_{ic}=2\pi f_{ic},\quad z_i=2\pi f_{iz}
$$
## 电压内环PI参数设计
### 电压环闭环近似
电流环带宽远高于电压环，闭环传递函数近似为 1：
$$
G_{i\_cl}(s) \approx 1
$$
$$
G_{u\_obj}(s) = \frac{1}{K_{Li}} \cdot \frac{R}{RCs + 1} \cdot K_u
$$
### PI控制器
$$
G_v(s) = \frac{k_{vp} (s + z_v)}{s} = k_{vp} + \frac{k_{vi}}{s}
$$
其中:
- $k_{vp}$：电流环比例系数
- $k_{vi}$:电流环积分系数
- $z_v$:PI 零点角频率,$z_v = \frac{k_{vi}}{k_{vp}}$对应频率$f_{vz} = \frac{z_{v}}{2\pi}$ 
### 穿越频率与零点频率设置
双环带宽隔离规则：
$$
\begin{cases} f_{uc} = \frac{f_{ic}}{4} \\ f_{uz} = \frac{f_{uc}}{3} \end{cases}
$$
### 参数求解
电压环开环传递函数：
$$
G_{u\_ol}(s) = G_u(s) \cdot G_{u\_obj}(s)
$$
穿越频率处开环模值为 1：
$$
\left| G_{u\_ol}(j\omega_{uc}) \right| = 1
$$
带入计算:
$$
\left| \frac{k_{up} (j\omega_{uc} + z_u)}{j\omega_{uc}} \cdot \frac{1}{K_{Li}} \cdot \frac{R K_u}{j\omega_{uc}RC + 1} \right| = 1
$$
得到:
$$
k_{vp} = \frac{K_{Li}}{R\,K_u} \cdot \frac{\omega_{uc}}{\sqrt{\omega_{uc}^2+z_v^2}} \cdot \sqrt{(\omega_{uc}RC)^2+1}
$$
$$
k_{vi} = z_v \cdot k_{vp}
$$
$$
f_{uc} = \frac{f_{ic}}{4},\quad f_{uz} = \frac{f_{uc}}{3},\quad \omega_{uc}=2\pi f_{uc},\quad z_v=2\pi f_{uz}
$$
联立电流环的频率参数可以得到
$$
f_{uc} = \frac{f_s}{40},\quad f_{uz} = \frac{f_s}{120},\quad \omega_{uc}=2\pi f_{uc},\quad z_v=2\pi f_{uz}
$$
# 各级限幅以及保护
## 电压外环限幅
### 输出限幅
电压环 PI 输出 = 电流环参考电流$i_{ref}$，防止过流、电感饱和
最大允许电感电流（1.2~1.5倍额定）
$$
I_{L\_max} = (1.2 \sim 1.5) \cdot I_{o\_rated}
$$
最小电流限制（防止断流、电感电流断续）
$$
I_{L\_min} = 0
$$
电压环输出硬限幅
$$
i_{ref\_out} = \begin{cases} I_{L\_max} & ,\; i_{ref} > I_{L\_max} \\ i_{ref} & ,\; I_{L\_min} \le i_{ref} \le I_{L\_max} \\ I_{L\_min} & ,\; i_{ref} < I_{L\_min} \end{cases}
$$
### 电压环积分项抗饱和限幅
抑制 PI 积分饱和，重载 / 突卸负载无超调
$$
I_{u\_int\_lim} = \pm 0.2 \cdot I_{L\_max}
$$
## 电流内环限幅
### 电流环输出限幅
电流环 PI 输出 = 单片机 PWM 比较寄存器数值
$$
CCR_{out} = \begin{cases} CCR_{max} & ,\; CCR > CCR_{max} \\ CCR & ,\; CCR_{min} \le CCR \le CCR_{max} \\ CCR_{min} & ,\; CCR < CCR_{min} \end{cases}
$$
### 电流环积分项抗饱和限幅
$$
I_{i\_int\_lim} = \pm 0.3 \cdot CCR_{max}
$$
## 占空比全域硬限幅计算
同步 Buck 必须预留**死区 + 防直通裕量**，通用工程取值：
- 安全占空比上下限:$D_{max} = 0.93,\quad D_{min} = 0.05$
- 换算为寄存器数值:$CCR_{max} = D_{max} \cdot U_c$,$CCR_{min} = D_{min} \cdot U_c$
- 实时占空比约束: $D = \frac{CCR}{U_c} \in \left[ D_{min},\; D_{max} \right]$
## 保护阈值计算
### 过流保护 OCP
#### 软件限流
$$
I_{ocp\_soft} = 1.5 \cdot I_{o\_rated}
$$
#### 硬件急停保护
$$
I_{ocp\_hard} = 1.8 \cdot I_{o\_rated}
$$
### 输出过压保护 OVP
防止负载开路、反馈异常炸负载
$$
V_{ovp} = 1.15 \cdot V_{o\_rated}
$$
### 输出欠压保护 UVP
防止负载短路、功率级失效
$$
V_{uvp} = 0.85 \cdot V_{o\_rated}
$$
### 输入母线欠压保护 UVLO
防止低压大电流烧毁 MOS、电感磁饱和
$$
V_{uvlo} = 0.70 \cdot V_{in\_rated}
$$
## 保护动作逻辑
$$
\begin{cases}
% 过流触发 
i_{Lf} \ge I_{ocp\_soft} \Rightarrow 强制钳位\;i_{ref}=I_{L\_max} \\i_{Lf} \ge I_{ocp\_hard} \Rightarrow 封锁PWM+故障锁存 \\
% 电压类保护 
V_o \ge V_{ovp} \Rightarrow 封锁PWM \\V_o \le V_{uvp} \Rightarrow 封锁PWM \\V_{in} \le V_{uvlo} \Rightarrow 封锁PWM
\end{cases}
$$
# 工程参数计算
## 全局参数定义
$$
\begin{cases} V_{in\_min}, V_{in\_nom}, V_{in\_max} & \text{输入电压范围/额定值} \\ V_o & \text{目标输出电压} \\ \Delta V_{o\_max} & \text{最大允许输出电压纹波} \\ I_{o\_min} & \text{最小负载电流（CCM保证）} \\ I_{o\_nom} & \text{额定输出电流} \\ f_s & \text{PWM开关频率} \\ U_c & \text{PWM载波峰值（ARR）} \\ K_{Li} & \text{电感电流采样系数} \\ K_u & \text{输出电压采样系数} \\ R_{ESR} & \text{输出电容等效串联电阻} \end{cases}
$$
## 功率器件参数设计步骤
1. 额定负载电阻:$R = \frac{V_o}{I_{o\_nom}}$
2. 开关周期与最小占空比:$T_s = \frac{1}{f_s}, \quad D_{min} = \frac{V_o}{V_{in\_max}}$
3. CCM 临界电感（保证最小负载不断流）:$L_{crit} = \frac{V_o \cdot (1-D_{min})}{2 \cdot I_{o\_min} \cdot f_s}$
4. 实际电感计算:$L = 1.2 \cdot L_{crit} \quad (\text{工程裕量，全工况CCM})$
5. 电感电流纹波:$\Delta I_L = \frac{(V_{in\_max}-V_o) \cdot D_{min}}{L \cdot f_s}$
6. 输出滤波电容:
	1. $\Delta V_C = \frac{\Delta I_L}{8 \cdot f_s \cdot C},\quad \Delta V_{ESR} = \Delta I_L \cdot R_{ESR}$
	2. $\Delta V_o = \Delta V_C + \Delta V_{ESR} \le \Delta V_{o\_max}$
	3. $C \ge \frac{\Delta I_L}{8 \cdot f_s \cdot (\Delta V_{o\_max} - \Delta I_L \cdot R_{ESR})}$
## 双环 PI 控制器参数设计步骤
1. 电流环频率参数:
	1. $f_{ic} = \frac{f_s}{10},\quad f_{iz} = \frac{f_{ic}}{3}$
	2. $\omega_{ic}=2\pi f_{ic},\quad z_i=2\pi f_{iz}$
2. 电流环 PI 参数:
	1. $k_{ip} = \frac{U_c}{V_{in\_nom} \cdot K_{Li}} \cdot \frac{\omega_{ic}}{\sqrt{\omega_{ic}^2 + z_i^2}} \cdot \frac{\sqrt{\left(R-LC\omega_{ic}^2\right)^2 + \left(L\omega_{ic}\right)^2}}{\sqrt{\left(\omega_{ic}RC\right)^2 + 1}}$
	2. $k_{ii} = k_{ip} \cdot z_i$
3. 电压环频率参数
	1. $f_{uc} = \frac{f_{ic}}{4},\quad f_{uz} = \frac{f_{uc}}{3}$
	2. $\omega_{uc}=2\pi f_{uc},\quad z_v=2\pi f_{uz}$
4. 电压环 PI 参数
	1. $k_{vp} = \frac{K_{Li}}{R \cdot K_u} \cdot \frac{\omega_{uc}}{\sqrt{\omega_{uc}^2+z_v^2}} \cdot \sqrt{(\omega_{uc}RC)^2+1}$
	2. $k_{vi} = k_{vp} \cdot z_v$
## 限幅与保护参数设计
1. 电压外环限幅
	1. $I_{L\_max}=1.5 I_{o\_nom},\quad I_{L\_min}=0$
	2. $I_{u\_int\_lim} = \pm 0.2 I_{L\_max}$
	3. $i_{ref\_out} = \begin{cases} I_{L\_max} & i_{ref} > I_{L\_max} \\ i_{ref} & I_{L\_min} \le i_{ref} \le I_{L\_max} \\ I_{L\_min} & i_{ref} < I_{L\_min} \end{cases}$
2. 电流内环 & 占空比限幅
	1. $D_{max}=0.93,\quad D_{min}=0.05$
	2. $CCR_{max}=D_{max} \cdot U_c,\quad CCR_{min}=D_{min} \cdot U_c$
	3. $I_{i\_int\_lim} = \pm 0.3 \cdot CCR_{max}$
3. 保护阈值
	1. 过流保护:$I_{ocp\_soft}=1.5I_{o\_nom},\quad I_{ocp\_hard}=1.8I_{o\_nom}$
	2. 输出电压保护:$V_{ovp}=1.15V_o,\quad V_{uvp}=0.85V_o$
	3. 输入欠压保护:$V_{uvlo}=0.7 \cdot V_{in\_nom}$

