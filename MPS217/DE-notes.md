# Differential Equations

## Classification

### Independant or Dependent Variables

```math
\frac{dy}{dx}=x^{2}
```

Here, $y$ depends on $x$, so $x$ is the independent and $y$ is the dependant variable

### Ordinary or Partial

```math
\frac{dy}{dx}=x^{2}
```

This is an ordinary differential equation because there is only one independent variable

```math
\frac{\partial y}{\partial x}=\frac{1}{c^{2}} \frac{\partial^{2}y}{\partial t^{2}}
```

This is a partial differential equation becauses there is more than one independent variables

### Linear or Non-Linear

```math
\frac{dy}{dx}=x^{2}
```

An equation is linear if the highest power of the dependent variable or any of its derivatives is one

```math
\frac{dy}{dx}=y^{2}
```

A non-linear equation contains higher powers:

```math
\frac{dy}{dx} = \, \text{sin} \, y
```

This is also non linear because of the taylor expansion that has higher powers of increasing $y$

### Order of an Equation

```math
\frac{dy}{dx}=y^{2}
```

This is a first order because it contains the first derivative of y, however:

```math
\frac{d^{2}y}{dx^{2}}+ \frac{dy}{dx} +y = 0
```

Is second order

### Homogenous or Inhomogeneous

```math
\frac{d^{2}y}{dx^{2}}+ \frac{dy}{dx} +y = 0
```

This is homogeneous because all terms contain the dependant variable $y$

```math
\frac{dy}{dx}=x^{2}
```

This is inhomogeneous because RHS does not have the dependent variable

## First Order DEs

Use the separation of variables method to solve these

```math
\frac{d^{2}y}{dx^{2}}=x^{2}
```

```math
\frac{dy}{dx}=\frac{x^{3}}{3}+A
```

```math
y = \int \left(\frac{x^{3}}{3}+A\right)dx = \frac{x^{4}}{12}+Ax+B
```

> Remember constant if indefinite

## Second Order DEs: Homogeneous

### Superposition Principle

If $f(x)$ and $g(x)$ are solutions to the equation then so is the linear combination

```math
y=Af(x)+Bg(x)
```

> A, B are arbitrary constants

We can say that the general solution to an equation is an arbitrary linear combination of two possible solutions

For first order DEs, there is mainly just one solution so the superposition principle is less useful here compared to second order DEs

## Constant Coefficients

For an equation like this:

```math
a\frac{d^{2}x}{dt^{2}} + b\frac{dx}{dt} + cx = 0
```

It has solutions of the form $x = e^{mt}$:

```math
\frac{dx}{dt} = me^{mt} = mx \qquad \frac{d^{2}x}{dt^{2}} = m^{2}e^{mt} = m^{2}x
```

```math
am^{2}+bm+c=0
```

Solve for $m$, then write generel solution as:

```math
x=Ae^{m_{1}t}+Be^{m_{2}t}
```

This forms the idea for the auxiliary equation which could imply that the roots of $m$ are:

1. Real and distinct
2. Real and identical
3. Complex and in a conjugate pair

> use discriminant to determine which option best describes $m$

### General Solutions 1

#### Real and Distinct

```math
x(t) = Ae^{m_{1}t} + Be^{m_{2}t}
```

#### Real and Identical

```math
x(t) = (A + Bx)e^{mt} \qquad m=m_{1}=m_{2}
```

#### Complex Roots

```math
x(t) = e^{\alpha t}(A' \, \text{cos} \,(\beta t) + B' \, \text{sin} \,(\beta t)) \qquad m = \alpha \pm i\beta
```

## Boundary Conditions

Uses boundaries to find the values of the arbitrary constants, they are made explicit in the question with bounds like:

```math
x(0) = k \quad x'(0) = v_{0}
```

### Complementary Functions and Particular Integrals

> $D$ is the differential operator

Complementary functions refer to the LHS with the second order DE whilst the Particular integral refers to the RHS that it equals. It is the inhomogeneous term.

```math
x = x_{c}+x_{p}
```

For Example:

```math
\frac{d^{2}x}{dt^{2}}+4x =  \, \text{sin} \,t
```

Find Auxiliary

```math
m^{2}+4=0
```

We find that $m=\pm 2i$, so the complementary function is

```math
x_{c}(t) = A \, \text{sin} \,2t + B \, \text{cos} \,2t
```

Particular integral takes the form:

```math
x_{p} = a \, \text{cos} \, t + b \, \text{sin} \, t
```

Differentiate:

```math
\frac{dx_{p}}{dt} = -a  \, \text{sin} \, t + b  \, \text{cos} \, t \qquad \frac{d^{2}x}{dt^{2}} = -a \, \text{cos} \, t - b \, \text{sin} \, t
```

Substitute into the DE:

```math
(-a  \, \text{cos} \,t - b \, \text{sin} \,t)+4(a \, \text{cos} \,t + b \, \text{sin} \, t) =  \text{sin} \,t
```

Compare coefficients:

```math
-a + 4a = 0 \qquad -b + 4b = 1
```

```math
x_{p}=\frac{1}{3} \, \text{sin} \, t
```

The full solution is now

```math
x(t) = x_{c}(t) + x_{p}(t) = A \,\text{sin}\, 2t + B \,\text{cos}\, 2t + \frac{1}{3} \, \text{sin} \, t
```

#### Complex case

```math
x_{p}(t) = ae^{2it}
```

then there will be only one arbitrary constant to be found

## Partial DEs

### Examples

#### The Wave Equation

```math
\nabla^{2}u = \frac{1}{c^{2}} \frac{\partial^{2u}}{\partial t^{2}}
```

$u$ is the displacement of the wave. $\nabla^{2}$ is the Laplacian operator which is $\frac{\partial^{2}u}{dx^{2}}$ in one dimension and $c$ is the speed of the wave

#### The Laplace Equation

```math
\nabla^{2}u = 0
```

Applies to many systems i.e., $u$ is a potential in electrostatics, gravitation, hydrodynamics

#### The Diffusion Equation

```math
\nabla^{2}u = \frac{1}{h^{2}}\frac{\partial u}{\partial t}
```

Describes the diffusion of gases, heat. $u$ is the density or temperature. $h^{2}$ is the diffusion constant

#### The Schrödinger Equation

```math
-\frac{\hbar^{2}}{2m} \nabla^{2} \psi + V\psi = i\hbar \frac{\partial \psi}{\partial t}
```

Where $\psi$ is the wavefunction, $V(r)$ is the potential, $m$ is the particle mass and $\hbar$ is Planck's constant divided by $2\pi$

## Wave Equation in 1D

Consider the one dimensional wave equation:

```math
\frac{\partial^{2}u}{\partial x^{2}} = \frac{1}{c^{2}} \frac{\partial^{2}u}{dt^{2}}
```

Where $u(x,t)$ is the displacement of the string. Speed of the wave $c = \sqrt{T/\mu}$. Consider the boundaries $x=0$ and $x=L$ which makes $u(0,t) = 0 = u(L, t)$

### Separating Variables

The boundary conditions must be satisfied at special values of $x$ but for all values of $t$. Let our solution take the form:

```math
u(x,t) = X(x)T(t)
```

Where $X$ is a function of only $x$ and $T$ is a function of only $t$. Sub in this solution and separate:

```math
\frac{1}{X(x)} \frac{d^{2}X(x)}{dx^{2}} = \frac{1}{c^{2}} \frac{1}{T(t)}\frac{d^{2}T(t)}{dt^{2}}
```

Because X and T are made up of one same variable, you can drop the partials:

```math
\frac{1}{X} \frac{d^{2}X}{dx^{2}} = \frac{1}{c^{2}T}\frac{d^{2}T}{dt^{2}}
```

The only way that this equation is satisfied is if LHS and RHS equal a constant, $N$:

```math
\frac{d^{2}X}{dx^{2}} = NX \qquad \frac{d^{2}T}{dt^{2}} = Nc^{2}T
```

> If $N<0$ then it is a harmonic oscillator, if $N>0$ then the solutions are exponentially growing or decaying, these signs can be found when thinking about the underlying physics or more mathematically by satisfying boundary conditions

### Satisfy the Boundary Conditions

From our own bouyndary conditions, we see that there are two 0 points which mean that out solution is harmonically oscillating, therefore, $N<0$. Exponential functions cannot have two 0 points.

Rule out $N=0$ solution as it would take form of $X(x) = Ax + B$ which would need $A = 0 = B$ which is a trivial solution for all $x$

If $N>0$ like $N = k^{2}$ with k real, the general solution would be $X(x) = Ae^{-kx}+Be^{-kx}$ which can also only be satisfied if $A = 0 = B$ giving $X(x)=0$ for all $x$

Therefore N must be negative, let $N = -k^{2}$:

```math
\frac{d^{2}X}{dx^{2}} = -k^{2}X
```

With general solution:

```math
X(x) = A\text{cos}kx + B\text{sin}kx
```

Use the boundary conditions $X(0) = A \rightarrow A = 0$ and $X(L) = B \text{sin}(kL)$.

$B \neq 0$ as that would be the trivial solution so $\text{sin}(kL) = 0$ giving:

```math
k = k_{n} = \frac{n\pi}{L}
```

Where $n$ is any integer but 0

```math
X_{n}(x) = B_{n} \text{sin} \left(\frac{n\pi x}{L}\right) \qquad \text{for} \; n = 1,2,3,...
```

With values of $k$ and now $N$

```math
\frac{d^{2}T}{dt^{2}} = Nc^{2}T = -k^{2}_{n}c^{2}T = -\frac{n^{2}\pi^{2}c^{2}}{L^{2}}T = -omega_{n}^{2}T
```

This has the form of a harmonic oscillator as well so:

```math
T_{n}(t) = C_{n}\text{sin}(\omega_{n}t) + D_{n}\text{cos}(\omega_{n}t) \qquad \text{or} \qquad C_{n}\text{cos}(\omega_{n}t + \phi_{n})
```

More constraints are necessary to solve further, that being, initial conditions

```math
u_{n}(x,t) = X_{n}(x)T_{n}(t) = B_{n} \text{sin} (k_{x}x) \text{cos}(\omega_{n}t + \phi_{n}) = B_{n} \text{sin} \left(\frac{n\pi x}{L}\right) \text{cos}\left(\frac{n\pi ct}{L} + \phi_{n}\right)
```

These solutions desscribe the fundamental and harmonics of the standing waves on a string.

### General Solution

Use the superposition principle to form the most general solution that satisfies the boundary conditions

> Superposition principle applies to any linear and homogeneous differential equation - the dependent variable ($u$ in the wave equation) and its derivatives only appear as the first power.
>
> It states that if $u_{1}$ and $u_{2}$ are solutions to the equation, then $u = c_{1}u_{1} + c_{2}u_{2}$ with both $c$ as arbitrary constants, is also a solution.

Thus, any linear combiation of our sstanding wave solutions will also be a solution to the wave equation, satisfying the same boundary conditions:

```math
u(x,t) = \sum^{\infty}_{n=1} B_{n} \text{sin} \left(\frac{n\pi x}{L}\right) \text{cos}\left(\frac{n\pi ct}{L} + \phi_{n}\right)
```

> This form is no longer separable in the form $u(x,t) = X(x)T(t)$

### Satisfy the Initial Conditions

To find the values of the arbitrary constants we need to know what the function is doing at a point in time i.e., $t=0$.

Take for axample, the string being held initially in a triangular shape, displaced by a distance $d$ at $L/2$ before being released:

$$
u(x,0) =
\begin{cases}
  2dx/L & 0 \leq x \leq L/2 \\
  2dx/(1-x/L) & L/2 \leq x \leq L
\end{cases}
$$

Calculating the velocity:

```math
\frac{\partial u}{\partial t} = \sum^{\infty}_{n=1} -B_{n} \frac{n\pi c}{L} \text{sin} \left(\frac{n\pi x}{L}\right) \text{sin}\left(\frac{n\pi ct}{L} + \phi_{n}\right)
```

For velocity to be zero everywhere at $t=0$, $\phi_{n} = 0$

```math
u(x,t) = \sum^{\infty}_{n=1} B_{n} \text{sin} \left(\frac{n\pi x}{L}\right) \text{cos}\left(\frac{n\pi ct}{L}\right)
```

```math
u(x,0) = \sum^{\infty}_{n=1} B_{n} \text{sin} \left(\frac{n\pi x}{L}\right)
```

This is close to a Fourier series, more specifically, a half-range sine Fourier series, hence, we can use the same expansions to calculate our $B_{n}$:

```math
B_{n} = \frac{2}{L} \int_{0}^{L} f(x) \text{sin} \left(\frac{n\pi x}{L}\right) dx
```

This calculates as:

$$
B_{n} =
\begin{cases}
  -\frac{8d}{\pi^{2}}\frac{1}{n^{2}}(-1)^{(n+1)/2} & \text{for odd }n \\
  0 & \text{for even }n
\end{cases}
$$

### Summary

```math
\frac{1}{X(x)} \frac{d^{2}X(x)}{dx^{2}} = \frac{1}{c^{2}} \frac{1}{T(t)}\frac{d^{2}T(t)}{dt^{2}}
```

1. Look for a seperable solution $u(x,t) = X(x)T(t)$ and write the wave equation as above
2. Consider boundary conditions, decide the sign of N. If negative, $N = -k^{2}$. Solve for X(x) finding the allowed values of $k$ and so, $k_{n}$
3. Use $k_{n}$ to find $T(t)$
4. Apply superposition principle to express the general solution as a linear combination of the separable solutions which gives the most general solution for our BC
5. Use a Fourier expansion to determine the arbitrary constants in the general solution from the initial conditions

> This is not the only method to solving PDE's, in fact D'Alembert uses a different approach to find the solution using completely arbitrary functions

## Similar Wave Problems

### Changing the Initial Condition

Another possibility would be to have 0 displacement, $u(x, 0 )=0$ but some initial velocity profile $v(x,0)=f(x)$. We could hit the string with a hammer, as in a piano. We start from the GS:

```math
u(x,t) = \sum^{\infty}_{n=1} B_{n} \text{sin} \left(\frac{n\pi x}{L}\right) \text{cos}\left(\frac{n\pi ct}{L} + \phi_{n}\right)
```

```math
u(x,0) = \sum^{\infty}_{n=1} B_{n} \text{sin} \left(\frac{n\pi x}{L}\right) \text{cos}\left(\phi_{n}\right)
```

We can make $u(x,0)=0$ by making all $\phi_{n}=-\pi/2$.

> Remembering that $\text{cos}(\theta-\pi/2) = \text{sin} \theta$.

```math
u(x,t) = \sum^{\infty}_{n=1} B_{n} \text{sin} \left(\frac{n\pi x}{L}\right) \text{sin}\left(\frac{n\pi ct}{L}\right)
```

> We could also write GS for $T(t)$ as $\text{sin} (\omega_{n}t + \phi_{n})$ and chosen $\phi_{n} = 0$

Differentiate to find velocity

```math
v(x,t) = \sum^{\infty}_{n=1} B_{n} \left(\frac{n\pi c}{L}\right) \text{sin} \left(\frac{n\pi x}{L}\right) \text{cos}\left(\frac{n\pi ct}{L}\right)
```

Let $t=0$, $v(x,0) = f(x)$

```math
v(x,t) = \sum^{\infty}_{n=1} B_{n} \left(\frac{n\pi c}{L}\right) \text{sin} \left(\frac{n\pi x}{L}\right) = f(x) = \sum^{\infty}_{n=1} b_{n} \text{sin} \left(\frac{n\pi x}{L}\right)
```

Where $b_{n}$ are the coefficients in the galf-range sine series for $f(x)$, Equating the coefficients, we see that the $B_{n}$ we require to complete the solution to $u(x,t)$ are

```math
B_{n} = \left(\frac{L}{n\pi c}\right)b_{n}
```

### Changing the Boundary Conditions

> Previous examples have had both ends of the string fixed. This is not the only case, for a 1D rod, there can be one or both unrestrained. The BC here would be for the gradient $\partial u/ \partial x=0$

The $\partial u/ \partial x = 0$ BC applies for sound waves at the open end of a pipe, such as an organ pipe. This solution is for when $\partial u/ \partial x=0$ is at both ends $x=0$ and $x=L$

Separation of variables is exactly the same as before:

```math
X(x) = A\text{cos}kx + B\text{sin}kx
```

We require $dX/ dx = 0$ for $x=0$ and $x=L$, so differentiate

```math
\frac{dX}{dx} = - Ak ~\text{sin}~ kx + Bk ~\text{cos}~ kx
```

If $x=0$, we get $Bk$, so $B=0$. For $x=L$, we require $-Ak Ak ~\text{sin}~ kL=0$. So for non-trivial, $\text{sin}~ kL=0$ and $kL=n\pi$:

```math
X(x) = A ~\text{cos}~ \left(\frac{n\pi x}{L}\right) \qquad n=0,1,2,...
```

> Do not omit $n=0$ as it gives non-trivial $X(0) = A$, constant displacement, which makes sense if the gradient is fixed, then displacing the whole rod/ string still satisfies the conditions.

For rigor, putting $X(0) = 0$ into $\frac{d^{2}X(x)}{dx^{2}} = NX$:

```math
\frac{d^{2}X}{dx^{2}} = 0
```

This has GS $X(x) = A + Bx$, for the BCs, we must have $B=0$, so $X(x)=A$ is correct. (Many cases where both terms are needed)

Having found the values of $k$, solve $T(t)$,

```math
\frac{d^{2}T}{dt^{2}} = Nc^{2}T = -k^{2}_{n}c^{2}T = -\frac{n^{2}\pi^{2}c^{2}}{L^{2}}T = -\omega^{2}_{n}T
```

For $n>0$, the solutions are identical to previous:

```math
T_{n}(t) = C_{n}~\text{cos}~(\omega_{n}t+\phi_{n}) = C_{n}~\text{cos}\left(\frac{n\pi ct}{L}t+\phi_{n}\right)
```

Again, the $n=0$ GS is different:

```math
T_{0}(t) = A_{0} + B_{0}t
```

Assemble the full GS from the separable solutions with the superposition principle

```math
u(x,t) = A_{0} + B_{0}t + X(x)T(t) = A_{0} + B_{0}t + \sum_{n=1}^{\infty} A_{n} ~\text{cos}\left(\frac{n\pi x}{L}\right)\text{cos}\left(\frac{n\pi ct}{L}t+\phi_{n}\right)
```

The Fourier series will be a half-range cosine series

### Periodic Boundary Conditions

Take a loop without any physical stopping bounds, the only BC we can have is that the displacement is continuous as we go round the loop. Switch to angular coordinates for clarity

> $x =a \theta$ where $a$ is the radius of the hoop and $\theta$ is the angle

Wave equation then becomes:

```math
\frac{1}{a^{2}}\frac{\partial ^{2}u}{\partial \theta^{2}} = \frac{1}{c^{2}}\frac{\partial ^{2}u}{\partial t^{2}}
```

Separation of variables is similar, $u(\theta,t)=H(\theta)T(t)$

```math
\frac{d^{2}H}{d\theta^{2}} = -k^{2}H \qquad \frac{d^{2}T}{dt^{2}} = -k^{2}\frac{c^{2}}{a^{2}}T
```

GS for $H$:

```math
H(\theta) = A~\text{cos}~(k\theta + \phi)
```

BC where $H(0) = H(2\pi)$:

```math
H(0) = A ~\text{cos}~ \theta = H(2\pi) = A~\text{cos}~ (2\pi k + \phi ) \qquad n = 0,1,2,...
```

$n=0$ is fine here, BCs are satisfied for any values of $A$ and $\phi$

```math
H_{n}(\theta) = A_{n} ~\text{cos}~(n\theta + \phi_{n}) = A_{n}' ~\text{cos}~n\theta + B_{n}'~\text{sin}~n\theta
```

Second form may be more useful for FS, solving T(t) gives the same but with $\omega_{n}=nc/a$. GS is now:

```math
u(\theta, t) = A_{0}' + \sum_{n=1}^{\infty}(A_{n}' ~\text{cos}~n\theta + B_{n}'~\text{sin}~n\theta)~\text{cos}\left(\frac{nct}{a} + \phi_{n}\right)
```

Full range FS needed to solve.

### Damped Waves

Introduce the samping term to wave equation

```math
\frac{d^{2}u}{dx^{2}} = \frac{1}{c^{2}} \left(\frac{\partial^{2}u}{\partial t^{2}} + 2\kappa \frac{\partial u}{\partial t}\right)
```

$\kappa$ is a constant which determines the strength of the damping. Solve this with fixed BC $u(0,t)=0=u(L,t)$

> Not the only way of adding damping

Find separable solutins in the form $u(x,t) = X(x)T(t)$

```math
\frac{1}{X}\frac{d^{2}X}{dx^{2}} = \frac{1}{Tc^{2}}\left(\frac{d^{2}T}{dt^{2}} + 2\kappa\frac{dT}{dt}\right)
```

This can only happen if they are equal to a constant

```math
\frac{d^{2}X}{dx^{2}} = -k^{2}X \qquad \frac{d^{2}T}{dt^{2}} + 2\kappa\frac{dT}{dt} + c^{2}k^{2}T = 0
```

$X$ equation is the same as for undamped:

```math
X_{n}(x) = B_{n}~\text{sin}\left(\frac{n\pi x}{L}\right) = B_{n}~\text{sin}~(k_{n}x) \qquad n = 1,2,...
```

Solve with standard homogeneous method with constant coefficients (auxiliary)

```math
m^{2}+2\kappa m + c^{2}k_{n}^{2} = 0
```

This has solution

```math
m = -\kappa\pm\sqrt{\kappa^{2}-c^{2}k_{n}^{2}}
```

Consider the case that the argument of the square root is negative, then all modes of the system are underdamped, we can write $m = -\kappa \pm i\omega_{n}$ where $\omega_{n}^{2} = c^{2}k_{n}^{2} - \kappa^{2}$. GS is now:

```math
T_{n}(t) = C_{n}e^{-\kappa t} ~\text{cos}~ (\omega_{n}t+\phi_{n})
```

Full GS:

```math
u(x,t) = e^{-\kappa t} \sum_{n=1}^{\infty}B_{n}~\text{sin}\left(\frac{n\pi x}{L}\right)\text{cos}~(\omega_{n}t + \phi_{n})
```

The damping causes the amplitud e of the motion to decay and the frequencies $\omega_{n}$ are modified

## The Diffusion Equation in Depth

1D Diffusion takes the form

```math
\frac{\partial^{2} F}{\partial x} = \frac{1}{D}\frac{\partial F}{\partial t}
```

> $F\rightarrow T$ Temperature. Thermal Diffusivity $D=\frac{K}{\rho c}$, $K$ is the thermal conductivity. It is convenient to define $h = \sqrt{D}$

```math
\frac{\partial^{2} T}{\partial x} = \frac{1}{h^{2}}\frac{\partial T}{\partial t}
```

### Thermal Relaxation in a Rod

#### Both Ends Held at $T=0$

Assume perfectly insulated, heat only flows through the ends. Not in thermal equilibrium, at $t=0$ the temperature distribution is given by $f(x)$. Same triangular distribution.

$$
u(x,0) =
\begin{cases}
  2T_{0}x/L & 0 \leq x \leq L/2 \\
  2T_{0}x/(1-x/L) & L/2 \leq x \leq L
\end{cases}
$$

Intitial condition $T(x,0)=f(x)$, BCs $T(0,t)=0=T(L,t)$. Separate through $T(x,t)=X(x)\theta(t)$ ($T$ is temperature so use $\theta$)

```math
\frac{1}{X} \frac{d^{2}X}{dx^{2}} = \frac{1}{h^{2}\theta} \frac{d\theta}{dt}
```

```math
\frac{d^{2}X}{dx^{2}} = -k^{2}X \quad \implies \quad X(x) = A~\text{cos}~kx + B~\text{sin}~kx
```

```math
\frac{d\theta}{dt} = -h^{2}k^{2}\theta \quad \implies \quad \theta(t)= Ce^{-h^{2}k^{2}t}
```

With $X(0)=0=X(L)$ and $A=0$, $k=n\pi/ L$

```math
T_{n}(x,t) = X(x)\theta(t) = B_{n}~\text{sin}\left(\frac{n\pi x}{L}\right)e^{-t/\tau_{n}} \qquad \tau_{n} = \frac{1}{h^{2}k^{2}}=\left(\frac{L}{n\pi h}\right)^{2}
```

By superposition

```math
T(x,t) = \sum_{n} T_{n}(x,t) = \sum_{n} B_{n}~\text{sin}\left(\frac{n\pi x}{L}\right)e^{-t/\tau_{n}}
```

This solution satisfies the diffusion equation and the BCs at either end of the bar. Next is to satisfy the IC $T(x,0)=f(x)$. Let $t=0$:

```math
T(x,0) = \sum_{n} B_{n}~\text{sin}\left(\frac{n\pi x}{L}\right) = f(x)
```

Find the half-ranged FS for a sine wave

```math
B_{n} = \frac{2}{L} \int_{0}^{L}dx~f(x)~\text{sin}~\left(\frac{n\pi x}{L}\right)
```

```math
= \frac{2}{L} \frac{2T_{0}}{L} \left(\int_{0}^{L/2}dx~x~\text{sin}~\left(\frac{n\pi x}{L}\right) + \int_{L/2}^{L}dx(L-x)~\text{sin}~\left(\frac{n\pi x}{L}\right)\right)
```

Compute to find

```math
B_{n} = \frac{2}{L}\frac{2T_{0}}{L}\frac{2L^{2}}{n^{2}\pi^{2}}~\text{sin}\left(\frac{n\pi}{2}\right) = \frac{8T_{0}}{n^{2}\pi^{2}}~\text{sin}\left(\frac{n\pi}{2}\right)
```

The sine portion is zero for even $n$, for odd $n$, it alternates in sign +1 for $n=1,5,9,...$ and -1 for $n=3,7,11,...$ which can be expressed as $(-1)^{(n-1)/2}$

Complete Solution

```math
T(x,t) = \sum_{n} B_{n}~\text{sin}\left(\frac{n\pi x}{L}\right)e^{-t/\tau_{n}} = \frac{8T_{0}}{\pi^{2}} \sum_{\text{odd n}} \frac{1}{n^{2}}(-1)^{(n-1)/2}~\text{sin}~\left(\frac{n\pi x}{L}\right)e^{-t/\tau_{n}}
```

As $t\rightarrow \infty$, $T(x,t)\rightarrow 0$ everywhere which means the bar reaches thermal equilibrium with the reservoir holding the ends at $T=0$

#### An Isolated Body

Consider a Rod that is fully insulated. At $t=0$, there is the same triangular distribution and we expecft that the distribution will flatten and the rod becomes uniformly hot.

The rate of heat flow is proportional to the temperature gradient, $\partial T/ \partial x$. BCs are that when $\partial T/ \partial x = 0$ at $x=0$ and $x=L$ for all $t$. Separation starts the same:

```math
X(x) = A~\text{cos}~kx + B~\text{sin}~kx
```

Apply the BCs where $dX/dx = 0$ at $x=0$ and $x=L$:

```math
\frac{dX}{dx} = -Ak~\text{sin}~kx + Bk~\text{cos}~kx
```

At $x=0$, $B=0$. At $x=L$, $~\text{sin}~kl=0$ so $k=n\pi / L$ for $n$ integer. $n=0$ is allowed because a constant, non-zero temperature along the bar ($dT/dx = 0$ everywhere) is a valid solution. Therefore, $X(x)=A_{n}~\text{cos}(n\pi x/L)$ for $n>0$ and $X(x)=A_{0}$ for $n=0$

For $\theta (t)$

```math
\frac{d\theta}{dt} = -h^{2}k^{2}\theta = -\frac{h^{2}n^{2}\pi^{2}}{L^{2}}\theta
```

For $n>0$ $\theta(t)=Ce^{-t/\tau_{n}}$ ($\tau_{n}=(L/n\pi h)^{2}$) For $n = 0$, $\theta_{t} = const.$, so the GS becomes

```math
T(x,t) = A_{0} + \sum_{n=1}^{\infty} A_{n} ~\text{cos}\left(\frac{n\pi x}{L}\right) e^{-t/\tau_{n}}
```

Final step is to determine $A_{n}$, so use a half-range cosine series for $f(x)$ to find the coefficients.

```math
T(x,0) = A_{0} + \sum_{n=1}^{\infty} A_{n} ~\text{cos}\left(\frac{n\pi x}{L}\right) = f(x) = \frac{1}{2}a_{0} + \sum_{n=1}^{\infty} a_{n} ~\text{cos}\left(\frac{n\pi x}{L}\right)
```

```math
a_{n} = \frac{2}{L} \int_{0}^{L} dx~f(x)~\text{cos}\left(\frac{n\pi x}{L}\right)
```

For $n>0$, $A_{n}=a_{n}$. For $n=0$, $A_{0} = a_{0}/2$

```math
A_{0} = \frac{T_{0}}{2} \qquad A_{n} = \frac{4T_{0}}{n^{2}\pi^{2}} \left(2\text{cos}\left(\frac{n\pi}{2}\right) - \text{cos}~(n\pi) -1\right)
```

## Inhomogeneous Boundary Conditions

If the function or its derivatives are equal to 0 at the boundary points, those BCs are said to homogeneous. This is necessary for the superposition principle to work.

### Thermal Relaxation in a Rod 2

#### Ends Held at Different Temperatures

We are interested with the behaviour for $t>0$. BCs are $T(0, t)=0$ and $T(L,t)=T_{0}$. IC is that $T(x,0)=0$ for all $x$. Separate the problem into a solution that satisfies the BCs and provides the final steady state form, the other which satisfies the ICs and provides the time dependence. Use CF and PI. The steady state is a solution with no time dependence, $T(x,t)=T_{\infty}(x)$:

```math
\frac{d^{2}T_{\infty}}{dx^{2}} = 0
```

GS is $T_{\infty}(x)=Ax+B$. Find the constants by fitting the inhomogeneous BCs: $T_{\infty}(0)=B=0$ and $T_{\infty}(L)=T_{0}=AL$. Hence $A=T_{0}/L$ and $B=0$

Use the superposition principle to write the full solution as

```math
T(x,t)=T_{\infty}(x)+ \tilde{T}(x,t) = T_{0}x/L + \tilde{T}(x,t)
```

Where $\tilde{T}(x,t)$ satisfies the PDE, including the time dependence. The BC at $x=L$ on $\tilde{T}$ is not the same as for $T$: $T(L,t)=T_{0}=T_{0}+\tilde{T}(L,t)$, so $\tilde{T}(L,t)=0$ and the homogeneous BCs are restored. The IC becomes: $T(x,0)=0=T_{0}x/L+\tilde{T}(x,0)$, so $\tilde{T}(x,0)=-T_{0}x/L$

Calculating $\tilde{T}(x,t)$ goes the same way except the initial $f(x)$ is now $-T_{0}x/L$. Fourier coefficiets are:

```math
B_{n} = \frac{2}{L}\int_{0}^{L}dx~f(x)\left(\frac{n\pi x}{L}\right) = -\frac{2}{L} \frac{T_{0}}{L} \int_{0}^{L} dx ~x~ \text{sin}\left(\frac{n \pi x}{L}\right)
```

```math
= \frac{2T_{0}}{n\pi}~\text{cos}~n\pi = \frac{2T_{0}}{n\pi}(-1)^{n}
```

Full Solution

```math
T(x,t) = T_{\infty}(x) + \tilde{T}(x,t) = T_{0}x/L + \sum_{n=1}^{\infty}B_{n}~\text{sin}\left(\frac{n\pi x}{L}\right)e^{-t/\tau_{n}}
```

```math
T_{0}x/L + \frac{2T_{0}}{\pi} \sum_{n=1}^{\infty} \frac{(-1)^{n}}{n}~\text{sin}~\left(\frac{n\pi x}{L}\right)e^{-n^{2}\pi^{2}h^{2}t/L^{2}}
```

### Waves on a String Driven by Oscillating one End

The BC is $u(0,t)=u_{0}~\text{cos}~\omega_{0}t$. Solve the wave equation with BC at $x=0$, $u(L,t)=0$

```math
\frac{\partial^{2}u}{\partial x^{2}}= \frac{1}{c^{2}}\frac{\partial^{2}u}{\partial t^{2}}
```

Express the solution as a sum of two terms

```math
u(x,t) = u_{\infty}(x,t) + \tilde(x,t)
```

> $u_{\infty}$ satisfies the inhomogeneous BC but not the initial conditions, while $\tilde{u}$ satisfies the initial conditions and homogeneous BC with $\tilde{u}=0$ at both ends of the string. If there were any damping of the string, this latter term would be transient, disappearing as $t\rightarrow \infty$, leaving the steady state solution $u_{\infty}(x,t)$

Replace the inhomogeneous driving term by a complex function $u_{0}e^{-i\omega t}$, true solution will be real. Driving term implies oscillations at the same frequency $\omega_{0}$, look for separable solutions of form:

```math
u_{\infty}(x,t) = X(x)e^{-i\omega_{0}t}
```
