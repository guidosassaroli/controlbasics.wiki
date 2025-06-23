Pole placement is a method of calculating the optimum gain matrix used to assign closed-loop poles to specified locations, thereby ensuring system stability. Closed-loop pole locations have a direct impact on time response characteristics such as rise time, settling time, and transient oscillations.
The following system describe the state-space system and the output equation: 

$$
\dot{x}=Ax + Bu
$$
$$
y = Cx + Du
$$

with $x\in {\rm R}^n$ and $u\in {\rm R}^m$.
The control law is: 

$$
u = -Kx + \gamma
$$

with $K\in {\rm R}^{m,n}$ and $\gamma \in {\rm R}^m$.
The objective is to design a feedback matrix $K$ such that the closed loop system

$$
\dot{x}=(A-BK)x+B\gamma
$$

has prescribed eigenvalues of the matrix $A-BK$.

The additional input $\gamma$ does not play any role, but it can be useful to design external loops, while $K$ is used for stabilization. Inner feedback used to stabilize, while $R$ used for performance.



**Remark:** We are assuming that the state is measurable (not realistic in many cases). This limitation can be practically addressed by using a state observer, which estimates the system's internal states based on available outputs.

## Example
In the Python notebook `PolePlacement.jpynb` an implementation of Pole Placement control technique is implemented.
In the Notebook a simple second-order plant in state-space form is designed. Then, two controllers with different pole placements are designed and the step responses are compared.

The plant in the example could represent a simple rotational mechanical system, like a DC motor with inertia and no damping. The states might represent angular velocity and angular position. The input $u$ could be voltage applied to the motor. The output $y$ is the angular position. So, the pole placement control the motor to reach a desired position.
