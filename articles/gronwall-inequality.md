# 定理

${}u(t){}$ を非負連続関数, ${}\alpha(t),\beta(t){}$ を非負可積分関数, ${}\alpha(t){}$ を単調非減少関数とするとき, 次が成り立つ.

$$
u(t)\le \alpha(t)+\int_{a}^t \beta(s)u(s)ds \implies u(t)\le \alpha (t)\exp\left( \int_{a}^t\beta(s)ds \right)
$$

# 証明

$$
I(t)=\int_{a}^t\beta(s)u(s)ds, E(t)=\exp\left( \int_{a}^t\beta(s)ds \right)
$$

とおく. ${}I(a)=0, E(a)=1{}$ である.

$$
I'(t)=\beta(t)u(t), \frac{d}{dt}E(t)^{-1}=-\beta(t)E(t)^{-1}
$$

より, ${}J(t)=E(t)^{-1}I(t){}$ とすると

$$
J'(t)=E(t)^{-1}(I'(t)-\beta (t)I(t))
$$

仮定の不等式に代入すると

$$
J'(t)\le \beta(t)E(t)^{-1}\alpha(t)
$$

${}[a,t]{}$ で積分すると

$$
\begin{aligned}
J(t) &\le \int_{a}^t\beta(s)E(s)^{-1}\alpha(s)ds \\
&\le \alpha(t)\int _{a}^t\beta(s)E(s)^{-1}ds \\
&= \alpha(t)[-E(s)^{-1}]_{a}^t \\
&=\alpha(t)(1-E(t)^{-1})
\end{aligned}
$$

$$
I(t)\le \alpha(t)(E(t)-1)
$$

$$
\begin{aligned}
u(t)&\le \alpha(t)+\alpha(t)(E(t)-1) \\
&=\alpha(t)E(t) \\
&=\alpha(t)\exp\left( \int_{a}^t \beta(s)ds \right)
\end{aligned}
$$

# 応用

## 微分方程式の解の一意性

リプシッツ条件 ${}|f(t,x)-f(t,y)|\le L|x-y|{}$ を満たしているとする.
微分方程式

$$
\begin{cases}
\dot{x}=f(t,x) \\
x(t_{0})=x_{0}
\end{cases}
$$

が解を少なくとも一つもつとする.
解を任意に ${}x(t), y(t){}$ ととる.

$$
\begin{cases}
x(t)=x_{0}+\displaystyle\int _{0}^tf(s,x(s))ds \\
y(t)=x_{0}+\displaystyle\int_{0}^tf(s,y(s))ds
\end{cases}
$$

より差をとると

$$
|x(t)-y(t)|\le\int_{0}^t|f(s,x(s))-f(s,y(s))|ds\le L\int_{0}^t|x(s)-y(s)|ds
$$
${}u(t)=|x(t)-y(t)|, \alpha=0,\beta=L{}$ としてグロンウォールの不等式を用いると

$$
|x(t)-y(t)|\le 0\cdot \exp\left( \int _{0}^tLds \right)=0
$$

より ${}x(t)=y(t){}$ から, リプシッツ条件を満たす微分方程式の解は存在するならば一意であることがわかった.

## 一次近似の正当性

### 問題

$$
\begin{cases}
\ddot{x}+a\dot{x}+bx+cx\dot x=0 \\
\ddot{y}+a\dot{y}+b\dot{y}=0 \\
x(0)=y(0) =x_{0} \\
\dot{x}(0)=\dot{y}(0) =v_{0}
\end{cases}
$$

で定まる運動をする粒子 ${}x,y{}$ の誤差を ${}z=x-y{}$ と定める. 
有限の時間において, 十分小さい初期値を定めることで, ${}|z|+|\dot{z}|=O(\varepsilon^2){}$ とできることを示せ.
ただし, ${}\varepsilon=|x_{0}|+|v_{0}{}$| とする.

### 解答

${}z{}$ は次の運動に従う.

$$
\begin{cases}
\ddot{z}+a\dot{z}+bz=-cx \dot{x} \\
z(0)=\dot{z}(0)=0
\end{cases}
$$

積分して

$$
\begin{cases}
z(t)=\displaystyle\int_{0}^t \dot{z}(s)ds \\
\dot{z}(t)=\displaystyle\int_{0}^t(-a\dot{z}(s)-bz(s)-cx(s)\dot{x}(s))ds
\end{cases}
$$

${}L=\max(1+\lvert a\rvert ,\lvert b\rvert){}$ ととれば,

$$
u(t)\le L\int_{0}^tu(t)ds+|c|\int_{0}^t|x(s)\dot{x}(s)|ds
$$

であるので, グロンウォールの不等式より

$$
u(t)\le|c|e^{Lt}\int_{0}^t|x(s)\dot{x}(s)|ds
$$

ここで, 以下を示す.

> 十分小さい ${}\varepsilon{}$ をとることで, ${}u(t)\le \varepsilon{}$ を全区間で保証できる.

${}u(t)\le \varepsilon{}$ を仮定する.
このとき, 線形微分方程式に従う ${}y{}$ は明らかに初期値に対して比例するので, 

$$
|x(t)|+|\dot{x}(t)|\le|y(t)|+|\dot{y}(t)|+u(t)=O(\varepsilon)
$$

が成り立つ.
AMGMより

$$
|x(t)\dot{x}(t)|=O(\varepsilon^2)
$$

である.
不等式に代入して

$$
u(t)\le|c|e^{Lt}\int_{0}^tO(\varepsilon^2)ds=O(\varepsilon^2)
$$

よって題意は示された.

