# Why do we need state estimation?

One might think control engineering is all about designing control strategies. True enough—but no control strategy can exist without access to the system’s states.  
You probably learned that before doing anything, we ask: *Is the system controllable?* That tells us whether our control action can even hope to achieve the desired objective.  
Yet there’s another question just as crucial: *Can we actually measure the state we want to control?*  
If the answer is no—and it often is—we need to **estimate** the state. In other words, we must create a *virtual sensor* capable of reconstructing the values of the unmeasurable states we rely on to compute our control law.  
This process is the essence of **state estimation**, a cornerstone of modern control engineering.

Let us see some examples in different domains.

### Automotive
Have you ever heard of **vehicle speed sensors**? Not the ones in your car that (under-)estimate speed from wheel rotations. I'm talking about the really fancy ones, the kind that can cost **tens of thousands of dollars**—so basically only for prototyping.  
Turns out, a big part of **vehicle dynamics control** is estimating vehicle speed, and you often need the **sideslip angle** too. Both rely on **advanced state estimation algorithms**, which we’ll get to in this chapter.

### Aerial Robotics
Suppose one day you wake up and decide to make your **quadrotor fly**. You did your homework and equipped it with one or more **IMUs** (accelerometer, gyroscope, and magnetometer). So reading yaw, pitch, and roll should be easy… right?  
Wrong. **Gyros drift**, **accelerometers lie**, and the **magnetometer** can get confused by your phone’s magnetic case. The estimator will have to make your drone look stable rather than possessed.

### Chemical Process Control
What's more important than **temperature** in a chemical reaction? Since it’s crucial, let’s put a **temperature sensor inside the reactor**—just make sure it can float in the possibly corrosive compound you’re dealing with :)  
Jokes aside, sometimes sensors **cannot be physically placed**. In those cases, engineers design **model-based observers** to allow safe operation and **optimal control**.


# State estimators and observers overview

Years of control theory have produced a state estimator for every need.

## Classical linear observers

**Case without disturbances**

![alt](https://github.com/guidosassaroli/controlbasics/blob/main/Figures/Est_no_dist.drawio.svg)

Let us start with the simplest observers, built upon classical control theory. We start from a linear state-space model without disturbances of the form

$`
\begin{cases}
\dot x(t)=Ax(t)+Bu(t)\\
y(t)=Cx(t)+Du(t)
\end{cases}
`$

and we want to build an estimate of this system:

$`
\begin{cases}
\hat{\dot x}(t)=A\hat x(t)+Bu(t)+L\big(y(t) - \hat y(t)\big)\\
\hat y(t)=C\hat x(t)+Du(t)
\end{cases}
`$

by updating the state estimate with a feedback given by the measurement error $y(t) - \hat y(t)$.  
Therefore, the estimation error $e(t)$ can be computed as $e(t)=x(t)-\hat x(t)$, and its dynamics can be computed as

$`
\dot e(t)=\dot x(t)-\hat{\dot x}(t)=Ax(t)+Bu(t)-A\hat x(t)-Bu(t)-L\big(y(t) - \hat y(t)\big)=A\big(x(t)-\hat x(t)\big)-L\big(Cx(t)+Du(t)-C\hat x(t)-Du(t)\big)=(A-LC)e(t)
`$

We can see that making the estimation error asymptotically go to zero reduces to finding a matrix $L$ such that $(A-LC)$ has eigenvalues with negative real parts.  
The difference between the Luenberger observer and the Kalman filter lies in how $L$ is built.


**Case with disturbances**

When there are disturbances, we first update the state-space model as

$`
\begin{cases}
\dot x(t)=Ax(t)+Bu(t)+Md(t)\\
y(t)=Cx(t)+Du(t)+Nd(t)
\end{cases}
`$

Then, we need to distinguish two cases:

_1. Measurable disturbances_

In this case, all we need to do is update the estimator equation as

$`
\dot{\hat x}(t)=A\hat x(t)+Bu(t)+Md(t)+L\big[y(t)-C\hat x(t)-Du(t)-Nd(t)\big]
`$

Since disturbances are known, they can be cancelled out, and we will still obtain an estimation error going to zero:
$`
\dot e(t)=(A-LC)e(t) \Longrightarrow \hat x\rightarrow x
`$

_2. Non-measurable disturbances_

In this case, things get a bit more complicated. If we leave everything as it is, we will have an estimator expression where we can’t compensate for disturbances:

$`
\dot{\hat x}(t)=A\hat x(t)+L\big[y(t)-C\hat x(t)-Du(t)\big]
`$

Consequently, the estimation error can’t go to zero, not even with constant $d$:

$`
\dot e(t)=(A-LC)e(t)+(M-LN)d(t) \Longrightarrow \hat x\ \cancel\rightarrow\ x
`$

However, there’s a solution for cases where $d$ is constant, or at least constant for long periods of time: **state extension**.

![alt](https://github.com/guidosassaroli/controlbasics/blob/main/Figures/Est_dist.drawio.svg)

The trick is to first assign dynamics to the disturbance:

$`
\dot d(t)=0,\ \ d(0)=\overline d\in\mathbb R^r
`$

and then enlarge the system:

```math
\begin{cases}

\begin{bmatrix}
\dot x(t)\\
\dot d(t)
\end{bmatrix}

=
\overbrace{\begin{bmatrix}
A & M\\
0 & 0
\end{bmatrix}}^{\overline A}
\begin{bmatrix}
x(t)\\
d(t)
\end{bmatrix}+
\begin{bmatrix}
B\\
0
\end{bmatrix}u(t)

\\

y(t)=
\underbrace{\begin{bmatrix}
C & N
\end{bmatrix}}_{\overline C}
\begin{bmatrix}
x(t)\\
d(t)
\end{bmatrix}+
Du(t)

\end{cases}
```

The condition for it to be possible to use an observer for the enlarged system is that the pair $(\overline A,\overline C)$ is observable.

We will now see how what we’ve discussed in this section applies to the two classical observers addressed here. Note that this wiki does not intend to replace a full graduate course on state estimation but rather to give some practical insights into how things work. Therefore, we will skip all computational details.

### Luenberger observer

The Luenberger observer works just like pole placement, with the difference that it is applied to an observer instead of a controller. In practice, when implementing a Luenberger observer, we can decide where to place poles according to our specifications and then use the "pole placement" function usually available in control engineering libraries to design $L$ such that $(A-LC)$ has the desired poles.

One thing to keep in mind when placing Luenberger observer poles: when placing poles for control, we should be careful not to change the system dynamics too much for stability reasons. With observer pole placement, we have a little more freedom because we are not directly impacting a physical system but an algorithm. However, poles cannot be infinitely fast; we need to keep in mind constraints such as sensor acquisition speed and computational speed for our estimation algorithm to be successful.

### Kalman filter

If the Luenberger observer can be seen as the pole placement application to state estimation, the Kalman filter is analogous to LQR instead.

The Kalman filter assumes a system with Gaussian disturbances:

$`
\begin{cases}\dot x(t)=Ax(t)+Bu(t)+v_x(t)\\
y(t)=Cx(t)+v_y(t)
\end{cases}
`$

The noise weights are

$`
V=\begin{bmatrix}
\tilde Q & Z\\
Z' & \tilde R
\end{bmatrix},
\ \ \tilde Q\in\mathbb R^{n,n},
\ \ \tilde R\in\mathbb R^{p,p},
\ \ \tilde Z\in\mathbb R^{n,p}
`$

for state, output, and cross-covariance noise respectively.

In this case, the update matrix is $L(t)=\tilde P(t)C'\tilde R^{-1}$, where $\tilde P(t)$ is the solution to the Riccati equation:

$`
\dot{\tilde P}(t)=A\tilde P(t)+\tilde P(t)A'+\tilde Q-\tilde P(t)C'\tilde R^{-1}C\tilde P(t)
`$

In practice, when designing a Kalman filter, we focus on choosing $\tilde Q$ and $\tilde R$.  
$\tilde R$ represents sensor noise and is often provided by sensor manufacturers.  
$\tilde Q$ is more difficult to choose, but it can be used as a tuning parameter to obtain faster or slower state estimation.


## Nonlinear extensions

### Extended Kalman filter (EKF)

### Unscented Kalman filter (UKF)

### Ensemble Kalman filter (EnKF)

## Robust and adaptive observers

### Sliding Mode Observer (SMO)

### Adaptive Observers

### H$`\infty`$ Observer

## Data-Driven and Modern Variants

### Moving Horizon Estimator (MHE)

### Particle Filter (PF)

### Neural or Learning-Based Observers


# Down to the equations

## Luenberger observer


## Kalman filters

### (Linear) Kalman Filter

### Extended Kalman Filter

### Unscented Kalman Filter