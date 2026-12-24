# Thermal

## Basic Concepts

Some properties, such as mass and volume, scale with the amount of material: these are called extensive varaiables

Others, such as temperature and pressure are independent of the amount of material: these are intensive variables

In a containter filled with gas, pressure, temperature, volume, mass, and density are well defined. These values that we do not need to know the history of how they were achieved in their present state are called functions of state

Not all variables are functions of state, some quantities like the amount of heat supplied to a gas or the amount of work done on the gas, depend on knowing the history of how the gas reached its present state

The pressure, temperature, and volume of a state are not independent variables, their relationship is known as an equation of state.

```math
pV = nRT = Nk_{B}T
```

Heat is thermal energy in transit - heat will flow from the hot body to the cool body until both are in equilibrium

Temperature is a measure of the internal energy of the body

> Temperature is a function of state but Heat is not

## Laws of Thermodynamics

### Zeroth Law

If two bodies $A$ and $B$ are in thermal equilibrium with each other, and a third body $C$ is in equilibrium with $A$, then $C$ is also in equilibrium with $B$

### First Law

```math
dU = \bar dQ + \bar dW
```

Where $U$ is the internal energy, $Q$ is heat supplied to the systema and $W$ is the work done on the system

Work done on an expanding gas:

```math
\bar dW = -pdV
```

$dU$ is an exact differential meaning that it is path independent, whereas, $\bar dQ$ and $\bar dW$ are inexact differentials where the definite integrals depend on the paths taken between the limits.

> Functions of state have exact integrals

### Heat Capacity

The heat capacity of a system is defined as the amount of heat that must be supplied to raise its temperature by 1K

```math
C_{V} = \left(\frac{\bar dQ}{dT}\right)_{V} \quad \text{and} \quad C_{P} = \left(\frac{\bar dQ}{dT}\right)_{p}
```

For an ideal gas we deduced that

```math
C_{p} - C_{V} = nR
```

If $F(x,y)$ is a state function, so that any changes, $dF$, depend only on changes in $dx$, $dy$ but not the path taken in changing the values of $x$ and $y$ then:

```math
dF = \left(\frac{\partial F}{dx}\right)_{y} dx + \left(\frac{\partial F}{dy}\right)_{x} dy
```

Then $p(V,T)$ gives:

```math
dp = \left(\frac{\partial p}{dV}\right)_{T} dV + \left(\frac{\partial p}{dT}\right)_{V} dT
```

#### Proof 1

Starting from First law and work done

```math
dU = \bar dQ - pdV \qquad \rightarrow \qquad \bar dQ = dU + pdV
```

Divide through by $dT$

```math
\frac{\bar dQ}{dT} = \frac{dU}{dT} + p\frac{dV}{dT}
```

$U$ is a state function so:

```math
dU = \left(\frac{\partial U}{\partial T}\right)_{V}dT + \left(\frac{\partial U}{\partial V}\right)_{T}dV
```

Divide again:

```math
\frac{dU}{dT} = \left(\frac{\partial U}{\partial T}\right)_{V} + \left(\frac{\partial U}{\partial V}\right)_{T} \frac{dV}{dT}
```

Sub in:

```math
\frac{\bar dQ}{dT} = \left(\frac{\partial U}{\partial T}\right)_{V} + \left(\frac{\partial U}{\partial V}\right)_{T} \frac{dV}{dT} + p\frac{dV}{dT}
```

```math
\frac{\bar dQ}{dT} = \left(\frac{\partial U}{\partial T}\right)_{V} + \left[ \left(\frac{\partial U}{\partial V}\right)_{T} + p \right] \frac{dV}{dT}
```

When $dV=0$:

```math
\frac{\bar dQ}{dT} \equiv C_{V} = \left(\frac{\partial U}{\partial T}\right)_{V}
```

Equality from the definition of the specific heat, corresponds to the rate of change of heat with temperature

Consider a constant pressure process with $V(p,T)$:

```math
dV = \left(\frac{dV}{dT}\right)_{p} dT + \left(\frac{dV}{dp}\right)_{T} dp
```

When $dp = 0$:

```math
dV = \left(\frac{dV}{dT}\right)_{p} dT
```

```math
\frac{dV}{dT} = \left(\frac{dV}{dT}\right)_{p}
```

Hence

```math
\frac{\bar dQ}{dT} \equiv C_{p} = \left(\frac{\partial U}{\partial T}\right)_{V}+ \left[ \left(\frac{\partial U}{\partial V}\right)_{T} + p \right] \left(\frac{dV}{dT}\right)_{p}
```

Comparing $C_{p}$ and $C_{V}$:

```math
C_{p} = C_{V} + \left[ \left(\frac{\partial U}{\partial V}\right)_{T} + p \right] \left(\frac{dV}{dT}\right)_{p}
```

If $pV = nRT$:

```math
\left(\frac{\partial V}{\partial T}\right)_{p} = \frac{nR}{p}
```

```math
p \left(\frac{\partial V}{\partial T}\right)_{p} = nR
```

Since the internal energy of an ideal gas only depends on $T$ and not $V$:

```math
\left(\frac{\partial U}{\partial V}\right)_{T} = 0
```

Therefore

```math
C_{P} = C_{V} + nR
```

> Let $\gamma = \frac{C_{p}}{C_{V}}$

### Principle of Equipartition of Energy

Each independent quadratic energy term contributes an amount $\frac{1}{2} k_{B}T$ to the total thermal energy

For each atom of a monotomic ideal gas:

```math
U_{atom} = \frac{1}{2}m \langle v_{x}^{2} \rangle + \frac{1}{2}m \langle v_{y}^{2} \rangle + \frac{1}{2}m \langle v_{z}^{2} \rangle = \frac{3}{2} k_{B}T
```

Hence for $N$ monatomic atoms

```math
C_{V} = \frac{3}{2}Nk_{B} \qquad \text{and} \qquad C_{p} = \frac{5}{2}Nk_{B}
```

#### Translational Kinetic Energies

```math
U_{atom} = \frac{1}{2}m \langle v_{x}^{2} \rangle + \frac{1}{2}m \langle v_{y}^{2} \rangle + \frac{1}{2}m \langle v_{z}^{2} \rangle = \frac{3}{2} k_{B}T
```

#### Rotational Kinetic Energies for Diatomic

```math
\text{Rotational Kinetic Energy} = \frac{1}{2}I\omega_{y}^{2} + \frac{1}{2}I\omega_{z}^{2}
```

#### Vibrational Kinetic Energies for Diatomic

```math
\text{Vibrational Kinetic Energy} = \frac{1}{2}k_{x}^{2} + \frac{1}{2}\mu u_{x}^{2}
```

Here $u_{x}$ is the vibrational speed of one atom relative to the other, $k$ is the spring constant of the bond and $\mu$ is the reduced mass:

```math
\frac{1}{\mu} = \frac{1}{m_{1}} + \frac{1}{m_{2}}
```

### Diatomic Ideal Gases

Total number of degrees of freedom $=7$, so you would expect molar heat capacity to be:

```math
C_{p} = \frac{7}{2}R
```

But this is only true for high temperatures at $T=2000+$ K, which is because of the spacing of quantum energy levels

### Heat Engines - Carnot Cycle

The Carnot cycle is a theoretical demonstration of maximum efficiency:

![carnot](./pic/carnot.png)

- 1-2 isothermal expansion
- 2-3 adiabatic expansion
- 3-4 isothermal compression
- 4-1 adiabatic compression

> Changes of state include
>
> - adiabatic - no heat in or out
> - isobaric - constant pressure
> - isochoric - constant volume
> - isothermal - constant temperature

#### Adiabatic Expansion

By definition, for an adiabatic expansion of gas, $Q = 0$

```math
dU = \bar dW = -pdV
```

```math
dU = \left(\frac{\partial U}{\partial T}\right)_{V}dT + \left(\frac{\partial U}{\partial V}\right)_{T}dV = -pdV
```

For an ideal gas, $U$ is a function of $T$ only

```math
\left(\frac{\partial U}{\partial V}\right)_{T} = 0
```

```math
C_{v}dT = -pdV = -\frac{nRT}{V}dV
```

Integrate

```math
C_{v}\int \frac{dT}{T} = -nR\int \frac{1}{V}dV
```

```math
C_{V}\text{ln}T = -nR \text{ln}V + \text{const.}
```

Using $nR = C_{p} - C_{V}$

```math
C_{V}\text{ln}T = -(C_{p} - C_{V}) \text{ln}V + \text{const.}
```

```math
\text{ln}T = \left(1 - \frac{C_{p}}{C_{V}}\right) \text{ln}V + \text{const.} \qquad \rightarrow \qquad \text{ln}T = (1 - \gamma) \text{ln}V + \text{const.}
```

Take the exponential from both sides and these relationships will appear:

```math
T \propto V^{1-\gamma}
```

So,

```math
TV^{\gamma-1} \propto \text{const.} \qquad \rightarrow \qquad PV^{\gamma} \propto \text{const.}
```

### Work

Work done in isothermal stage $1 \rightarrow 2$

```math
W_{12} = -nRT_{h} \int_{V_{1}}^{V_{2}} = -nRT_{h} \text{ln} \frac{V_{2}}{V_{1}} < 0
```

Work done in isothermal stage $3 \rightarrow 4$

```math
W_{34} = -nRT_{c} \int_{V_{3}}^{V_{4}} = -nRT_{c} \text{ln} \frac{V_{4}}{V_{3}} > 0
```

Work done in adiabatic stage $2 \rightarrow 3$

```math
W_{23} = \frac{p_{3}V_{3} - p_{2}V_{2}}{\gamma - 1}
```

Work done in adiabatic stage $4 \rightarrow 1$

```math
W_{23} = \frac{p_{1}V_{1} - p_{4}V_{4}}{\gamma - 1} = -W_{23}
```

In general for isothermal compression or expansion:

```math
W = -nRT \text{ln} \frac{V_{f}}{V_{i}} > 0
```

And for adiabatic compression or expansion:

```math
W_{23} = \frac{p_{f}V_{f} - p_{i}V_{i}}{\gamma - 1}
```

### Real Gases

#### Van der Waals Equation of State

```math
\left(p + \frac{an^{2}}{V^{2}}\right)(V-nb) = nRT
```

Reduces to ideal gas limit when $V >> nb, n\sqrt{a}$. Terms $a$ and $b$ are characteristics of the particular gas that is determined by the experiment

Rewrite as:

```math
p = \frac{nRT}{V - nb} - \frac{an^{2}}{V^{2}} \equiv \frac{Nk_{B}T}{V-Nb'} - \frac{a'N^{2}}{V^{2}}
```

Where $n$ is the number of moles of atoms/ molecules and $N$ is the number of atoms/ molecules. If $n/N = N_{A}$ then:

```math
a' = \frac{a}{N_{A}^{2}} \qquad \text{and} \qquad b' = \frac{b}{N_{A}}
```

Hence

```math
p = \frac{Nk_{B}T}{V-Nb'} - a' \left(\frac{N}{V}\right)^{2}
```

The first term tells us that the pressure becomes infinite as $V \rightarrow Nb'$, when it reaches that, we cannot compress the gas any further.

Consider a lattice gas, where each lattice site can be occupied by at most one gas molecule. Each lattice site, assuming a cubic lattice, has 6 nearest neighbours

```math
P(\text{neighbour occupied}) = \frac{\text{no. of lattice sites occupied}}{\text{total number of lattice sites}}
```

```math
P(\text{neighbour occupied}) = \frac{Nb'}{V}
```

Therefore the average number of nearest neighbours is:

```math
\frac{6Nb'}{V}
```

The energy of interaction for a molecule at the central lattice site is the energy per pair mulitplied by the number of pairs

```math
= -\frac{6\beta Nb'}{V}
```

Minus sign for an attractive interaction, divide by two to avoid double counting interactions

```math
\text{total interaction energy} = \frac{6 \beta b'}{2} \frac{N^{2}}{V} = -\frac{a'N^{2}}{V}
```

```math
a' \equiv 3 \beta b'
```

Interactions between molecules like the total nearest neighbour interaction energy in a lattice gas is:

```math
E = -\frac{a'N^{2}}{V}
```

Recall that force and energy are related through

```math
F = -\frac{dE}{dx}
```

If we change the volume by moving one side of the container by $dx$ whilst keeping the arrea constant, the volume change is $dV = Adx$

```math
F = -A\frac{dE}{dV}
```

This means that the prerssure due to the interactions is

```math
p = \frac{F}{A} = -\frac{dE}{dV} = -\frac{a'N^{2}}{V^{2}}
```

#### VdW Isotherms

```math
p = \frac{Nk_{b}T}{V-Nb'} - a'\left(\frac{N}{V}\right)^{2}
```

- Above a critical temperature, isotherms are similar to ideal gas
- Below a critical temperature, isotherms are distorted

![vdwiso](./pic/vdwiso.png)

Critical point corresponds to when

```math
\left(\frac{\partial p}{\partial V}\right)_{T} = 0 \qquad \left(\frac{\partial^{2} p}{\partial V^{2}}\right)_{T} = 0
```

Hence:

```math
T_{c} = \frac{8a'}{27k_{B}b'} \qquad V_{c} = 3Nb' \qquad p_{c} = \frac{a'}{27b'^{2}}
```

Below critical temperature there are 3 different volumes for a given pressure which is unphysical, these regions represent the formation of a condensed phase (liquid or solid)

#### Maxwell Proposal

VdW isotherm below $T_{c}$ could be interpreted as a coexistence between a low density gas and a high density liquid

Assume the points where this happens have equal areas above and below

![liquidgas2point](./pic/liquidgas.png)

#### Scaled VdW

To write in dimensionless form, use critical points such that:

```math
\tilde{p} = \frac{p}{p_{c}} \qquad \tilde{V} = \frac{V}{V_{c}} \qquad \tilde{T} = \frac{T}{T_{c}}
```

```math
\tilde{p}p_{c} = p \qquad \tilde{V}V_{c} = V \qquad \tilde{T}T_{c} = T
```

Substitute into VdW equation of state

```math
\left(p + \frac{a'N^{2}}{V^{2}}\right)(V-Nb') = Nk_{B}T
```

We find:

```math
\left(\frac{a'}{27b'^{2}}\tilde{p} + \frac{a'N^{2}}{9N^{2}b'^{2}\tilde{V}^{2}}\right)(3Nb'\tilde{V}-Nb') = \frac{Nk_{B}\cdot 8a' \tilde{T}}{27k_{B}b'}
```

This gives:

```math
\frac{a'}{9b'^{2}}\left(\frac{\tilde{p}}{3}+\frac{1}{\tilde{V}^{2}}\right)Nb'(3\tilde{V}-1) = \frac{8a'}{27b'}\tilde{T}
```

```math
\left(\frac{\tilde{p}}{3}+\frac{1}{\tilde{V}^{2}}\right)(3\tilde{V}-1) = \frac{8}{3}\tilde{T}
```

```math
\left(\tilde{p}+\frac{3}{\tilde{V}^{2}}\right)(3\tilde{V}-1) = 8\tilde{T}
```

Critical temperature, pressure and volume depend on the molecular characteristics, by definition the critical point corresponds to when the scaled variables are equal to 1

Through scaling, we can see universal behaviour, so once specific molecular effects are accounted for all gases behave the same

### Second Law

Three equivalent statements:

- No process is possible whose sole result is the transfer of heat from a colder to a hotter body
- No process is possible whose sole reult is the complete conversion of heat into work
- No heat engine operating between two temperatures $T_{h}$ and $T_{c}$ can be more efficient than a Carnot engine

Clausius' Theorem, for a reversible closed cycle:

```math
\oint \frac{dQ}{T} = 0
```

Clausius' inequality, for any cycle:

```math
\oint \frac{dQ}{T} \leq 0
```

#### Proof 2

For an adiabatic path like on the Carnot cycle, $dQ = 0$ so:

```math
\int_{2}^{3} \frac{dQ}{T} = \int_{4}^{1} \frac{dQ}{T} = 0
```

Along the isotherms, $dU=0$ and $dW = -pdV$

```math
\frac{dQ}{T} = \frac{nR}{V}dV
```

So that

```math
\int_{1}^{2} \frac{dQ}{T} = nR \int_{V_{1}}^{V_{2}} \frac{1}{V} dV = nR \text{ln}\frac{V_{2}}{V_{1}}
```

```math
\int_{3}^{4} \frac{dQ}{T} = nR \int_{V_{3}}^{V_{4}} \frac{1}{V} dV = nR \text{ln}\frac{V_{4}}{V_{3}}
```

We see that:

```math
4 \rightarrow 1: T_{1}V_{1}^{\gamma -1} = T_{4}V_{4}^{\gamma -1}\implies \frac{V_{4}}{V_{1}} = \left(\frac{T_{1}}{T_{4}}\right)^{\frac{1}{\gamma-1}}
```

```math
2 \rightarrow 3: T_{2}V_{2}^{\gamma -1} = T_{3}V_{3}^{\gamma -1}\implies \frac{V_{3}}{V_{2}} = \left(\frac{T_{2}}{T_{3}}\right)^{\frac{1}{\gamma-1}}
```

We know that $T_{1} = T_{2}$ and $T_{3} = T_{4}$

```math
\frac{T_{2}}{T_{3}} = \frac{T_{1}}{T_{4}}
```

```math
\frac{V_{4}}{V_{1}} = \frac{V_{3}}{V_{2}} \implies \frac{V_{2}}{V_{1}} = \frac{V_{3}}{V_{4}}
```

```math
nR \text{ln} \left(\frac{V_{2}}{V_{1}}\right) = nR \text{ln} \left(\frac{V_{3}}{V_{4}}\right) = -nR \text{ln} \left(\frac{V_{4}}{V_{3}}\right)
```

So

```math
\int_{1}^{2} \frac{dQ}{T} + \int_{3}^{2} \frac{dQ}{T} + \int_{4}^{3} \frac{dQ}{T} + \int_{1}^{4} \frac{dQ}{T} = 0
```

### Entropy

Entropy is defined as:

```math
dS = \frac{\bar dQ_{rev}}{T}
```

Entropy is a function of state, it is an intrinsic property of a system, Entropy changes around a closed reversible cycle $=0$

#### Proof 3

Going from point $A$ to $B$ via two different paths representing reversible processes:

```math
\left(\int_{A}^{B} \frac{dQ_{rev}}{T}\right)_{path 1} + \left(\int_{B}^{A} \frac{dQ_{rev}}{T}\right)_{path 2} = 0
```

From Clausius' theorem, rewrite the sign

```math
\left(\int_{A}^{B} \frac{dQ_{rev}}{T}\right)_{path 1} - \left(\int_{B}^{A} \frac{dQ_{rev}}{T}\right)_{path 2} = 0
```

```math
\left(\int_{A}^{B} \frac{dQ_{rev}}{T}\right)_{path 1} = \left(\int_{B}^{A} \frac{dQ_{rev}}{T}\right)_{path 2} = 0
```

Therefore:

```math
\Delta S = \int \frac{dQ_{rev}}{T}
```

### Changes Along Adiabatic and Isothermal Paths

For an isothermal change of state, Q is the heat transferred into the system along the path:

```math
\Delta S = \int \frac{Q}{T}
```

If the system discards heat, $Q<0$

During the freezing of a solid, at constant temperature, the entropy of the solid decreases. Heat is taken from the system and $dQ<0$. Since $T$ is constant, $dS<0$

### Irreversible processes

By Clausius' equality

```math
\oint_{cycle} \frac{dQ}{T} \leq 0
```

```math
\left(\int_{A}^{B} \frac{dQ}{T}\right)_{irreversible} + \int_{B}^{A} \frac{dQ_{rev}}{T} \leq 0
```

Exhange limits (change sign):

```math
\left(\int_{A}^{B} \frac{dQ}{T}\right)_{irreversible} - \int_{A}^{B} \frac{dQ_{rev}}{T} \leq 0
```

```math
\left(\int_{A}^{B} \frac{dQ}{T}\right)_{irreversible} \leq \int_{A}^{B} \frac{dQ_{rev}}{T}
```

We can make $A$ as close to $B$ as we like, so in general

```math
dS = \frac{\bar dQ_{rev}}{T} \geq \frac{\bar dQ}{T}
```

If this is true for a thermally isolated system, $dS\geq 0$. The Universe is the ultimate thermally isolated system, and we derived $dS\geq 0$ from the second law.

> Second Law: A process cannot occur if it would result in a decrease in the total entropy of the Universe

### Local and Global Changes in Entropy

The second law does not forbid local decreases in entropy of a system that is not isolated. Only the entropy of the Universe must not decrease

```math
\Delta S (\text{Universe}) = \Delta S (\text{System}) + \Delta S (\text{Surroundings}) \geq 0
```

### Calculating Entropy in Irreversible Processes

For an irreversible process, all we know is that over the irreversible path $dS \geq \bar dQ/ T$. Because Entropy is a function of statef, if we can find a reversible path between initial and final states, we can calculate the change in entropy of the system using the path

> Does not include calculating the entropy of the Universe

### Entropy and the First Law

From the first law:

```math
dU = dQ + dW
```

For reversible processes:

```math
dW = -pdV \qquad dQ = TdS
```

```math
dU = TdS - pdV
```

Since $U$ is a function of state:

```math
dU = \left(\frac{\partial U}{\partial S}\right)_{V} dS + \left(\frac{\partial U}{\partial V}\right)_{T} dV
```

Hence

```math
T = \left(\frac{\partial U}{\partial S}\right)_{V} \qquad p = \left(\frac{\partial U}{\partial V}\right)_{T}
```

This is called the central equation of thermodynamics or the thermodynamic identity.

This leads to two important relations

```math
T = \left(\frac{\partial U}{\partial S}\right)_{V} \qquad p = -\left(\frac{\partial U}{\partial V}\right)_{S}
```

### Joule expansion of an ideal gas

Consider a sealed, thermally isolated container, one part contains an ideal gas at pressure $p_{i}$ and volume V\_{i}, the other part is evacuated. Remove the partition so that the gas flows into the evacuated region. This is an irreversible adiabatic change of state.

![jouleexpansion](./pic/Joule.png)

Entropy is a state function we just need to find a reversible path between the initial and final state

![path](./pic/path.png)

Since the gas is ideal the initial and final temperatures are the same, we can calculate the entropy change using a reversible isothermal path

For both cases the change in entropy, $dS$ is the same, since $S$ is a state function, for an isothermal expansion

```math
\Delta S_{sys} = \frac{Q}{T}
```

Since $T$ is constant we need to determine the heat supplied along an isothermal path. Expansion is adiabatic and no work is done. From the fist law, $dU = 0$. This makes the heat supplied equal to the negative work done on the gas during the reversible expansion.

```math
Q = \int_{V_{i}}^{V_{f}}pdV
```

```math
Q = nRT\int_{V_{i}}^{V^{f}} \frac{1}{V}dV = nRT ~\text{ln}\left(\frac{V_{f}}{V_{i}}\right) > 0
```

Hence,

```math
\Delta S_{sys} = nR~\text{ln}\left(\frac{V_{f}}{V_{i}}\right)>0
```

$\Delta S$ is independent of $T$ for the expansion of an ideal gas

![comparison](./pic/comp.png)

#### Irreversible Mixing

Suppose instead of a vacuum, the other side is filled with a different ideal gas at the same temperature and pressure. Whent he the partition is removed, the gases mix. It is also an irreversible adiabatic change of state.

Because the molecules do not interact we can think of this as two combined Joule expansions.

Define the volume fraction of gas 1 by

```math
x = \frac{V_{1}}{V_{1}+V_{2}}
```

And for gas 2:

```math
\frac{V_{2}}{V_{1}+V_{2}} = 1-x
```

They are at the same $T$ and $p$, using ideal gas law:

```math
V_{1} = \frac{RT}{p}n_{1} \qquad V_{2} = \frac{RT}{p}n_{2}
```

Hence:

```math
x = \frac{n_{1}}{n_{1}+n_{2}} \qquad 1-x = \frac{n_{2}}{n_{1}+n_{2}}
```

If $n$ is the total number of moles $n_{1}+n_{2}$ then:

```math
n_{1} = xn \qquad n_{2}=(1-x)n
```

From the JE calculations:

```math
\Delta S_{1} = n_{1}R ~\text{ln} \left(\frac{V_i{f}}{V_{}}\right)
```

Since $V_{f} = V_{1} + V_{2}$ and $V_{i} = V_{i}$ then

```math
\frac{V_{f}}{V_{i}}=\frac{V_{1}+V_{2}}{V_{1}}=\frac{1}{x}
```

```math
\Delta S_{1} = xnR ~\text{ln} \left(\frac{1}{x}\right) = -xnR ~\text{ln} x
```

Similarly,

```math
\Delta S_{2} = n_{2}R ~ \text{ln} \left(\frac{V_{f}}{V_{i}}\right)
```

```math
(1-x)nR~\text{ln}\left(\frac{1}{1-x}\right) = -(1-x)nR~\text{ln}(1-x)
```

Hence,

```math
\Delta S = \Delta S_{1} + \Delta S_{2} = -nR [x ~\text{ln}x + (1-x)~\text{ln}(1-x)]
```

Since $x<1$ and $1-x<1$ then $\Delta S>0$ as required by the 2nd law

#### Gibb's Paradox

If:

```math
\Delta S = \Delta S_{1} + \Delta S_{2} = -nR [x ~\text{ln}x + (1-x)~\text{ln}(1-x)]
```

Then what would the change in entropy be if gas 2 were the same as gas 1

#### Entropy Changes

![entropysummary](./pic/sum.png)

## Macroscopic View of Thermodynamics

Shake a box of 20 coins, look inside and see either H or T. Label them H or T, there are $2^{20}$ different possible states, Each is a microstate of the system of 20 coins. All microstates are equally likely.

If not labeled then the state that the coins are is all we know. Say for example, '8 Heads and 12 Tails' is a macrostate of the system, these macrostates are not equally likely. There are 125970 microstates with 8H and 12T and 1 microstate with 20H.

To count the number of microstates with 8H 12T, we can ask how many wats can we pick 8 coins out of 20, 20 choices for first, 19 for second...

Total of:

```math
20\times 19\times 18\times ... \times 13 = \frac{20!}{12!} = 5.08 \times 10^{9}
```

> This assumes that is is important in which order we pick the 8 coins

The number of ways we could have picked the same 8 coins is

```math
8\times 7\times ... \times 2\times 1 = 8!
```

So, the true number of ways to obtain 8H and 12 T is

```math
\frac{20!}{12!8!}
```

In general, the number of ways of selecting $k$ unlabelled objects from a set of $N$ is the binomial distribution

```math
W = \frac{N!}{(N-k)!k!}
```

### Stirling's approximation

```math
\text{ln}~ k! \approx k ~ \text{ln} ~k - k + \frac{1}{2} ~\text{ln}~(2\pi k)
```

Last term is usually small and neglected

```math
\text{ln}~ k! \approx k ~ \text{ln} ~k - k
```

### Entropy and No. of Microstates

The entropy of an isolated system tends to a maximum at the equilibrium vs the most probable microstate has the greatest number of microstates. At very large $N$, the most probable macrostate is the observed/ equilibrium state.

### Boltzmann Relation

Consider 2 systems having entropies of $S_{1}$ and $S_{2}$ and the number of microstates of $W_{1}$ and $W_{2}$. What is the total entropy $S_{T}$ and the total number of microstates $W_{T}$

Since entropy is:

```math
dS = \frac{dQ_{rev}}{T}
```

and the heat supplied is proportional to mass, then entropy must be extensive, so:

```math
S_{T} = S_{1} + S_{2}
```

For everyway of arranging system 1, there are $W_{2}$ ways of arranging system 2

```math
W_{T} = W_{1} \times W_{2}
```

Require that the state of maximum entropy corresponds to the most probable state. Hence the relation between $S$ and $W$ must satisfy

1. $S_{T} = S_{1} + S_{2}$ and $W_{T} = W_{1}W_{2}$
2. The maximum in $S_{T}$ corresponds to a maximum in $W_{T}$

These 2 requirements are only satisfied if $S\propto \text{ln}~W$ which leads to Boltzmann relation

```math
S = k_{B}~\text{ln}~W
```

This is the foundation for predicting macroscopic behaviour based on microscopic principles

### Joule Expansion in Microscopic View

Need a microscopic model that allows us to count the no. of microstates

Consider a lattice model for the gas with $M$ cubic lattice sites and $N$ atoms, Each site can only be occupied by at most one atom

![microjoule](./pic/mjoule.png)

Ask how many ways to distribute $N$ atoms amongst $M$ cubic lattice sites

```math
W = \frac{M!}{(M-N)!N!}
```

Entropy change from $x_{i}$ to $x_{f}$:

```math
\Delta S = S_{f} - S_{i} \approx Nk_{B}\left[\frac{x_{i}-x_{f}}{2}-\text{ln}~\frac{x_{f}}{x_{i}}\right]
```

#### Proof 4

For a Lattice gas:

Start with ways to place atoms in lattice sites, use Boltzmann relation.

```math
S = k_{B} \text{ln}~ \left[\frac{M!}{(M-N)!N!}\right]
```

Expand and use stirling approx

```math
S = k_{B}\left[M ~\text{ln}~\left(\frac{1}{1-N/m}\right) - N ~\text{ln}~\left(\frac{N}{M}\cdot\frac{1}{1-N/m}\right)\right]
```

Introduce $x=N/M$, frraction of lattice sites occupied by atoms/ molecules

```math
S = Nk_{B} \left[\left(1-\frac{1}{x}\right)~\text{ln}~(1-x)- \text{ln}~x\right]
```

Since we are building a model for a gas, then consider what happens for small $x$

```math
\text{ln}(1-x) = -x-\frac{x^{2}}{2}-...
```

Hence:

```math
S \approx Nk_{B}\left[\left(1-\frac{1}{x}\right)\left(-x - \frac{x^{2}}{2}\right) - \text{ln} ~x\right]
```

```math
S \approx Nk_{B}\left[1 -\frac{x}{2}-\text{ln}~x\right]
```

Finally, the entropy change from the initial to the final state is $\Delta S = S_{f}-S_{i}$

```math
\Delta S = Nk_{B}\left[1 -\frac{x_{f}}{2}-\text{ln}~x_{f}\right] - Nk_{B}\left[1 -\frac{x_{i}}{2}-\text{ln}~x_{i}\right]
```

```math
\Delta S = S_{f} - S_{i} \approx Nk_{B}\left[\frac{x_{i}-x_{f}}{2}-\text{ln}~\frac{x_{f}}{x_{i}}\right]
```

### Comparison to Micro

If the volume of each lattice site is $v_{0}$ then

```math
x = \frac{Nv_{0}}{V}
```

Hence,

```math
\Delta S \approx Nk_{B} \left[\text{ln}~\frac{V_{f}}{V_{i}} - \frac{Nv_{0}}{2} \left(\frac{1}{V_{f}}-\frac{1}{V_{i}}\right)\right]
```

![mm](./pic/macromicro.png)

#### Entropy Changes for JE of VdW gas

For an ideal gas we were able to use the fact that $dU = 0$ But for a VdW gas this is not true as:

### Free Energy

The Free energy $F$ enables us to calculate the entropy with knowledge of the pressure

```math
F = U - TS
```

```math
dF = dU - TdS - SdT
```

Using first law $dU = TdS - pdV$ then,

```math
dF =-pdV - SdT
```

if $dV = 0$ then

```math
S = - \left. \frac{\partial F}{\partial T} \right|_{V}
```

If $dT=0$ then

```math
p = - \left. \frac{\partial F}{\partial V} \right|_{T}
```

Therefore integrate $p$ with respect to $V$ at constant T

```math
F = -\int pdV
```

Find $S$ using:

```math
S = - \left. \frac{\partial F}{\partial T} \right|_{V}
```

Will have a constant of integration dependent on $T$, but the change in entropy along an isothermal path will not include this.

For a lattice gas:

```math
\Delta S \approx Nk_{B} \left[ \text{ln}~\frac{V_{f}}{V_{i}} - \frac{Nv_{0}}{2} \left(\frac{1}{V_{f}}-\frac{1}{V_{i}}\right) \right]
```

For a VdW gas:

```math
\Delta S \approx Nk_{B} \left[ \text{ln}~\frac{V_{f}}{V_{i}} - NB' \left(\frac{1}{V_{f}}-\frac{1}{V_{i}}\right) \right]
```

## The Microcanonical Ensemble

Energy is fixed, work is distributed but depends on the model for our system.

The first law provides a link between an experimental observable $T$, the entropy, $S$, and the internal energy, $U$. If we construct a model to predict $S$ and $U$ in terms of some microscopic property and $T$.

### The Temperature Dependence of the Density of Crystal Defects

A defect requires an increase in energy, that energy penalty is the same for any atom that is displaced: $\epsilon$. Total internal energy is the energy per defect times the number of defects:

```math
U = N \epsilon
```

If the MCE has fixed energy, we already know $N$

![latticedefect](./pic/lattice.png)

That means that there is only one macrostate, the number of microstates corresponds to the number of different ways of having $N$ defects in $M$ total atoms:

```math
W = \frac{M!}{(M-N)!N!}
```

Using the internal energy and Boltzmann relation for entropy, we can find the number of defects as a function of temperature using:

```math
T = \left(\frac{\partial U}{\partial S}\right)_{V}
```

If there are $M$ possible sites and $N$ defects then we can calculate the entropy starting from:

```math
S = k_{B} \text{ln}~\frac{M!}{(M-N)!N!}
```

```math
= k_{B}[\text{ln}~M! - \text{ln}~(M-N)! - \text{ln}~N!]
```

Use Stirling's approx:

```math
S \approx k_{B}[M~\text{ln}~M - M - (M-N)\text{ln}~(M-N) + (M-N) - \text{ln}~N + N]
```

```math
= k_{B}[M~\text{ln}~M - (M-N)\text{ln}~(M-N)-N~\text{ln}~N]
```

Entropy is now a funciton of $N$, use chain rule

```math
T = \left(\frac{\partial U}{\partial S}\right)_{V} = \left(\frac{\partial U}{\partial N}\right)_{V} \left(\frac{\partial N}{\partial S}\right)_{V} = \frac{(\partial U / \partial N)_{V}}{(\partial S / \partial N)_{V}}
```

For the lattice, constant $V$ means constant $M$ lattice sites

```math
T = \frac{(\partial U / \partial N)_{M}}{(\partial S / \partial N)_{M}}
```

Using the expression for the internal energy,

```math
\left(\frac{\partial U}{\partial N}\right)_{M} = \frac{\partial (N \epsilon)}{\partial N} = \epsilon
```

Finding the derivative of the entropy yields

```math
\left(\frac{\partial S}{\partial N}\right)_{M} = k_{B} [1 + \text{ln}~(M-N) - 1 - \text{ln}~N]
```

```math
k_{B} ~\text{ln}~\left(\frac{M-N}{N}\right)
```

Combine to find $T$:

```math
T = \frac{\epsilon}{k_{B} ~\text{ln}~\left(\frac{M-N}{N}\right)}
```

Rewriting to make $N/M$, the fraction of defective sites, the subject

```math
\frac{N}{M} = \frac{1}{1 + ~\text{exp}~(\epsilon/k_{B}T)}
```

The energy at which changes in a system occur most rapidly corresponds to:

```math
\frac{\epsilon}{k_{B}T} \approx 1
```

#### High and Low Temperatures

As $T\rightarrow 0$, or when $k_{B}T \ll \epsilon$:

```math
\text{exp} ~\left(\frac{\epsilon}{k_{B}T}\right) \rightarrow \infty
```

```math
\frac{N}{M} \rightarrow 0
```

So at low temperatures there are very few defects, highly ordered. Entropy has minimal effect as the energy cost of having a defect outweighs the entropy gain.

As $T \rightarrow \infty$, or $\epsilon \ll k_{B}T$:

```math
\text{exp} ~\left(\frac{\epsilon}{k_{B}T}\right) \rightarrow 1
```

```math
\frac{N}{M} \rightarrow \frac{1}{2}
```

At high temperatures, a site is equally likely to be occupied by an atom or a defect, highly disordered, energy penalty has minimal effect. Entropy dominates behaviour has the entropy gain outweighs increased energy.

> Statistical physics is about working out the balance between these factors to determine equilibrium for given conditions

#### Assumptions of the Model

- Only counted number of ways choosing which $N$ atoms are defect atoms, each atom could have the choice of $M$ interstitial sitets
- 2 contributions to entropy, No. of ways of choosing atoms to be defects, No. of ways that the defecft atoms can be placed i interstitial sites.

It may not be reasonable to assume that two adjacent defects have the same energy penalty to two separated defects

### Summary

1. Define the parameter which characterizes the system
2. Calculate the energy as a function of the parameter
3. Calculate the entropy as a function of the parameter
4. Relate temperature and the parameter

## The Canonical Ensemble

A system connected to a heat reservoir at constant temperature, volume, and number of particles. Total energy of microsystem + energy of reservoir is fixed:

```math
E_{0} = E_{R} + \epsilon_{i}
```

The energy of a given microstate, $i$, of the microsystem is:

```math
\epsilon_{i} \ll E_{R}
```

### The Boltzmann Factor

The Boltzmann factor is the probability, $p_{i}$ of the microsystem being in microstate $i$ with energy $\epsilon_{i}$. Assume that this probability is proportional to the number of microstates of the reservoir $\Omega(E_{R})$ when it gives up an energy $\epsilon_{i}$ to the microsystem:

```math
p_{i} \propto \Omega(E_{R})
```

Assuming that the probability of a state $i$ is proportional to the number of ways associated with borrowing an energy $\epsilon_{i}$ from the reservoir

```math
p_{i} \propto \Omega(E_{0}- \epsilon_{i})
```

If all microstates of the resrvoir are equally likely. Since the energy of the reservoir is much greater than that of the system $\epsilon_{i} \ll E_{0}$, $E_{R}$, so we can expand the number of ways of distributing the energyin the reservoir about $\epsilon_{i}=0$

```math
\Omega(E_{0}- \epsilon_{i}) = \Omega_{R}(E_{0}) - \left. \epsilon_{i} \frac{\partial \Omega_{R}}{\partial E_{R}} \right|_{E_{0}} + \left. \frac{\epsilon_{i}^{2}}{2} \frac{\partial^{2} \Omega_{R}}{\partial E_{R}^{2}} \right|_{E_{0}} - \left. \frac{\epsilon_{i}^{3}}{3!} \frac{\partial^{3} \Omega_{R}}{\partial E_{R}^{3}} \right|_{E_{0}} + ...
```

Since the entropy is given by Boltzmann's relation, $S_{R} = k_{B}~\text{ln}~\Omega_{R}$, then $\Omega_{R} = ~\text{exp}(S_{R}/k_{B})$, so that:

```math
\frac{\partial \Omega_{R}}{\partial E_{R}} = \frac{\partial \Omega_{R}}{\partial S_{R}} \cdot \frac{\partial S_{R}}{\partial E_{R}}
```

```math
= \frac{1}{k_{B}}~\text{exp}~\left(\frac{S_{R}}{k_{B}}\right)\frac{\partial S_{R}}{\partial E_{R}}
```

The thermodynamic relation from the first law that

```math
\frac{\partial S_{R}}{\partial E_{R}} = \frac{1}{T}
```

```math
\frac{\partial \Omega_{R}}{\partial E_{R}} = \frac{1}{k_{B}}\Omega_{R} \frac{1}{T} = \frac{\Omega_{R}}{T}
```

Quadratic term can also be written as:

```math
\frac{\partial^{2} \Omega_{R}}{\partial E_{R}^{2}} = \frac{\partial}{\partial S_{R}} \cdot \frac{\partial \Omega_{R}}{\partial E_{R}} \cdot \frac{\partial S_{R}}{\partial E_{R}}
```

```math
= \frac{\partial}{\partial S_{R}} \cdot \frac{\Omega_{R}}{k_{B}T} \cdot \frac{1}{T}
```

```math
= \frac{\partial}{\partial S_{R}} \left(\frac{\text{exp}(S_{R}/k_{B})}{T^{2}}\right)
```

```math
\frac{1}{k_{B}T^{2}} \cdot \frac{1}{k_{B}} ~\text{exp}(S_{R}/k_{B})
```

```math
= \frac{1}{(k_{B}T)^{2}} \Omega_{R} \qquad \frac{\partial^{n} \Omega_{R}}{\partial E_{R}^{n}} = \frac{1}{(k_{B}T)^{n}} \Omega_{R}
```

Hence,

```math
\Omega_{n}(E_{0}-\epsilon_{i}) = \Omega_{R}(E_{0}) - \frac{\epsilon_{i}\Omega_{R}(E_{0})}{k_{b}T} + \frac{\epsilon^{2}\Omega_{R}(E_{0})}{2(k_{B}T)^{2}} - \frac{\epsilon^{3}\Omega_{R}(E_{0})}{3!(k_{B}T)^{3}}+...
```

```math
= \Omega_{R}(E_{0}) \left(1 - \frac{\epsilon_{i}}{k_{B}T} + \frac{\epsilon_{i}^{2}}{2(k_{B}T)^{2}} - \frac{1}{3!}\left(\frac{\epsilon_{i}}{k_{B}T}\right)^{3}+...\right)
```

So,

```math
\Omega_{R}(E_{0}-\epsilon_{i}) = \Omega_{R}(E_{0})~\text{exp}~(-\epsilon_{i}/ k_{B}T) \equiv \Omega_{0}~\text{exp}(-\epsilon_{i}/ k_{B}T)
```

Finally,

```math
p_{i} \propto ~\text{exp}(-\epsilon_{i}/ k_{B}T)~
```

Normalise the probabilities

```math
p_{i} \propto ~\text{exp}\left(-\frac{\epsilon_{i}}{k_{B}T}\right) = \frac{1}{Z} ~\text{exp}\left(-\frac{\epsilon_{i}}{k_{B}T}\right)
```

### The Partition Function

Normalisation of for the probility is given by the condition that:

```math
\sum_{\text{all possible microstates, }i} p_{i} = 1
```

Hence,

```math
Z = \sum_{i} \text{exp}\left(-\frac{\epsilon_{i}}{k_{B}T}\right)
```

Introduce $\beta$:

```math
\beta = \frac{1}{k_{B}T} \qquad Z = \sum_{i} \text{exp}\left(-\beta \epsilon_{i}\right)
```

#### Internal Energy

In the canonical enemble, the energy can change. The average energy of the microsystem, $U$, would measure as:

```math
U = \sum_{i}~ \epsilon_{i} p_{i} = \sum_{i} \epsilon_{i} \frac{\text{exp}~(-\epsilon_{i}/k_{B}T)}{Z}
```

```math
= \frac{1}{Z} \sum_{i} \epsilon_{i}~\text{exp}~(-\epsilon_{i}/k_{B}T) = \frac{1}{Z} \sum_{i} \epsilon_{i}~\text{exp}~(-\beta \epsilon_{i})
```

With $Z = \sum_{i} \text{exp}~(-\beta \epsilon_{i})$ then

```math
\frac{\partial Z}{\partial \beta} = \sum_{i}(\epsilon_{i}) ~\text{exp}~(-\beta \epsilon_{i}) = -ZU
```

```math
U = -\frac{1}{Z}\frac{\partial Z}{\partial \beta} = -\frac{\partial ~\text{ln}~Z}{\partial \beta}
```

#### Specific Heat of a Microsystem

```math
C_{V} = \frac{\partial U}{\partial T} = \frac{\partial U}{\partial \beta} \cdot \frac{\partial \beta}{\partial T}
```

```math
=-\frac{\partial^{2}~\text{ln}~Z}{\partial \beta^{2}} \cdot \left(- \frac{1}{k_{B}T^{2}}\right)
```

```math
= \frac{1}{k_{B}T^{2}}\frac{\partial^{2} ~\text{ln}~Z}{\partial \beta^{2}}
```

#### Helmholtz Free Energy

```math
F = U - TS = -k_{B}T~\text{ln}~Z
```

#### Entropy with Partial Function

```math
S = -k_{B}\sum_{i}p_{i}~\text{ln}~p_{i}
```

### The Single Particle Partiton Function

If the particles are independent of each other then we can just consider the single particle partition function. Independent meaning the energy of a given particle is not affected by the energy of any other particle. The SPPF is the summation in the partition function over all possible states that one particle can have, like an electron in a magnetic field.

For both independent distinguishable and indistinguishable particles, we can write the partition in terms of the SPPF, $Z_{s}$

For $M$ independent distinguishable particles, we use the exact result:

```math
Z_{M} = (Z_{S})^{M}
```

For $M$ independent indistinguishable particles, we can use the approximate result:

```math
Z_{M} = \frac{(Z_{S})^{M}}{M!}
```

For particles that exist in one of two states with eneries:

```math
\epsilon = \epsilon_{1} ~\text{or}~ \epsilon = \epsilon_{2}
```

The single particle partition function is

```math
Z_{S} = e^{-\beta \epsilon_{1}} + e^{-\beta \epsilon_{2}}
```

## The Einstein Solid

### Dulong-Petit Law

Consider $N$ atoms in a solid arranged on a cubic lattice, Each atom is connected to 6 others by a spring representing the interatomic potential, $3N$ springs in total

Each spring has two degrees of freedom, vibrational speed and atomic separation. The kinetic energy and the potential energy are both quadratic in speed and separation. This gives $6N$ degrees of freedom, so expect $C_{V}=3Nk_{B}$, or $C_{V}=3NR$

> Good approximation for many solids up to ~10% at high temperatures

Equipartition predicts $C_{V}=3NR$ for a solid independent of temperature. Measured heat capacities of solids depend on temperature, at low temps the quantum effects become important

The temperature dependence is common for many metals, data falls onto a universal curve when plotted against the Einstein temperature

```math
T_{E} = \frac{k_{B}T}{\hbar \omega}
```

Where $\omega$ is dependent on the type of atom

### Einstein Solid - Atoms as Harmonic Oscillators

Take a description of the energy between adjoining atoms like the Lennard-Jones potential, the vibrations about the equilibrium separation tends to be small. Approximate the potential as quadratic:

```math
V_{LJ} \approx ~\text{const.}~ + K(r-r_{0})^{2}
```

which is a harmonic potential with a spring constant

```math
K = \frac{36\epsilon}{r_{0}^{2}}
```

Assume each spring joining an atom to its neighbour is independent, a solid consisting of $N$ atoms is represented as $M=3N$ SHOs.

Schrodinger's equation with a harmonic potential leads to:

```math
E_{n} = \hbar \omega \left(n+\frac{1}{2}\right) \qquad n = 0,1,2,...
```

$\omega = \sqrt{K/m}$ is the classical frequency for a HO of two masses $m$ joined by a spring with spring constant $K$

### In the MCE

> One quanta $= \hbar\omega$

Our solid has a total of $q$ quanta of energy shared between $M=3N$ oscillators. At a fixed energy, $q$ is also fixed: how does $T$ vary with $q$?

Internal energy: the $q$ quanta are in addition to the ground state energy, $\hbar \omega/ 2$, of each oscillator. Hence the total internal energy is:

```math
U = q\hbar \omega + < \hbar \omega / 2
```

Entropy: need to determine the number of ways of sharing the $q$ quanta amongst the $3N$ oscillators.

Our quanta of energy are shared amongst $M =3N$ boxes each representing a HO:

![box](./pic/box.png)

#### Internal Energy of ES

```math
U = q\hbar \omega + \frac{M\hbar \omega}{2}
```

#### Entropy of ES

$W$ = No. of ways of placing $M-1$ partitions in $M-1+q$ boxes

```math
W = \frac{(M-1+q)!}{(M-1)!q!}
```

```math
S = k_{B}~\text{ln}~\left(\frac{(M-1+q)!}{(M-1)!q!}\right)
```

```math
= k_{B}[\text{ln}~(M+q-1)! - ~\text{ln}~(M-1)! - ~\text{ln}~q!]
```

Use Stirling's approximation

```math
S = k_{B} [(M+q-1)~\text{ln}~(M+q-1) - (M-1)~\text{ln}~(M-1)-q~\text{ln}~q]
```

#### Predictions of the MCE for the ES

Recall

```math
T = \left. \frac{\partial U}{\partial S}\right|_{V} = \left. \frac{\partial U}{\partial S}\right|_{M} = \left. \frac{\partial U}{\partial q}\right|_{M} / \left. \frac{\partial S}{\partial q}\right|_{M}
```

The internal energy is $U = q\hbar \omega + \frac{M\hbar \omega}{2}$. Hence,

```math
\left. \frac{\partial U}{\partial q}\right|_{M} = \hbar \omega
```

And

```math
\left. \frac{\partial S}{\partial q}\right|_{M} = k_{B}\left[~\text{ln}(M+q-1) + \frac{M+q-1}{M+q-1} - ~\text{ln}~q - \frac{q}{q}\right]
```

```math
k_{B}[\text{ln}(M+q-1) - ~\text{ln}q]
```

```math
k_{B} ~\text{ln}~\left(\frac{M+q-1}{q}\right)
```

If $M \gg 1$, then

```math
\left. \frac{\partial S}{\partial q}\right|_{M} = k_{B} ~\text{ln}\left(\frac{M+q}{q}\right)
```

```math
T = \frac{\hbar \omega}{k_{B} ~\text{ln}\left(\frac{M+q}{q}\right)}
```

```math
\text{ln}\left(\frac{M+q}{q}\right) = \frac{\hbar \omega}{k_{B}T}
```

```math
\frac{M+q}{q} \implies \frac{M}{q} = e^{\hbar \omega/ k_{B}T}-1
```

```math
\implies q = \frac{M}{e^{\hbar \omega/ k_{B}T}-1}
```

This is the number of quanta as a function of temperature.

Since the internal energy is:

```math
U = \left(q+\frac{M}{2}\right)\hbar \omega
```

The internal energy is

```math
U = \left(\frac{1}{e^{\hbar \omega/ k_{B}T}-1} + \frac{1}{2}\right)M\hbar \omega
```

#### Heat Capacity for ES

The Einstein model for a solid was very influencial in establishing quantum theory, it does deviate from data at low temperatures.

### In the CE

We model our solid as $3N$ harmonic oscillators, which we assume are independent of each other

```math
Z = (Z_{S})^{3N}
```

$Z_{S}$ is the partition function of a single oscillator

#### For a Quantum HO

There are an infinite number of single particle states since each oscillator has an energy:

```math
E_{n} = \left(n + \frac{1}{2}\right)\hbar \omega \qquad n=0,1,2,...
```

The partition is an infinite sum

```math
Z = \sum_{n=0}^{\infty} \text{exp}(-\beta E_{n})
```

#### Einstein Solid Partition Function

The single particle partition function is

```math
Z_{S} = \frac{e^{-\frac{1}{2}\beta \hbar \omega}}{1- e^{-\beta \hbar \omega}}
```
