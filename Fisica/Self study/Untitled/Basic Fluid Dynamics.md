During this basic overview of the topic we won't derive everything starting from a microscopic point of view, through the lenses of statistical mechanics, we will instead adopt coarse-graining approach to the topic.
What we will do is to consider identifiable fluid elements large enough to contain enough building blocks (i.e. molecules) for it's avarage quantities to be well defined. We will follow this element as it flows and deforms along the fluid. This approach is what it's commonly called the Lagrangian Approach to fluid dynamics.
Another thing to keep in mind is that fluid dynamics is an example of continuum mechanics and many of the reasoning and maths used in it can be reapplied elsewhere
## Index

1. [[Material or convective derivative]]
2. [[Components of a flow]]
3. [[Conservation laws for a fluid]]
4. [[Entropy production in a fluid]]
### Material or convective derivative

Although conceptually it is easier to work in the Lagrangian description, when doing calculations the Eulerian description is often more handy. In this description we specify the fluid fields relative to a fixed reference frame through a position vector $\vec{r}$.
Let's follow a physical quantity $a$ of a fluid element expressed in the fixed Eulerian frame, $a(\vec{r},t)$. How can I write the change of $a$ with respect to time $\frac{da}{dt}$?
If $a$'s velocity in the fixed frame is $\vec{v}$, we can rewrite it as:
$$
	\frac{da}{dt}=\frac{ \partial a }{ \partial t } +\sum_{i}v_{i}\frac{ \partial a }{ \partial x_{i} } = \frac{ \partial a }{ \partial t } +\vec{v}\cdot \vec{\nabla}a
$$
This is basically the same thing we do when fixing a reference frame in standard Lagrangian Mechanics (and is almost a direct application of the chain rule).
We call this tipe of derivative the material/convective derivative.
In terms of operator we can rewrite:
$$
	\underbrace{\frac{d}{dt}}_{Lagrangian} = \underbrace{\frac{ \partial  }{ \partial t } +\vec{v}\cdot \vec{\nabla}}_{Eulerian}
$$
This type of derivative offers us a way to translate changes in time from the Lagrangian to the Eulerian description.

### Components of a flow

When we have a general flow, nearby field elements will have different speeds and the difference between those is generally a combination of a local rotation combined with the shearing motion of nearby fluid layers, as illustrated in the figure below.
![[Pasted image 20261210233307.png]]
We can locally separate those two effects by defining the simmetric and asymmetric part of the velocity gradient as:
$$
	A_{ij}=A_{ji}=\frac{1}{2}\left( \frac{ \partial v_{i} }{ \partial x_{j} } +\frac{ \partial v_{j} }{ \partial x_{i} }  \right), \quad W_{ij}=-W_{ji}=\frac{1}{2}\left( \frac{ \partial v_{i} }{ \partial x_{j} } -\frac{ \partial v_{j} }{ \partial x_{i} }  \right)
$$
The tensor $W$ selects the components of the local rotation $\vec{\nabla}\times \vec{v}$ while the tensor $A$ describes the shear of layers of fluid over each other.
The diagonal components $A_{ii}$ give the local stretching or shrinking depending on their sign.
If we consider the trace of $A$:
$$
	\text{Tr}(A)=\sum_{i}A_{ii}=\vec{\nabla}\cdot \vec{v}
$$
we get the rate of change of the volume of the fluid element.
The easiest way to see this is to consider a volume element $V$ with a boundary $S$. If $d\hat{S}$ is the outward pointing normal, then the change in volume of the surface element in a time $dt$ equals $dV=d\vec{S}\cdot \vec{v} dt$. 

![[Pasted image 20261210234639.png]]

Now, using Gauss's divergence theorem we get:
$$
	\frac{dV}{dt}=\int_{S} d^2\vec{S}\cdot \vec{v}=\int_{V}d^3\vec{r}\, \vec{\nabla}\cdot \vec{v} = V \vec{\nabla}\cdot \vec{v}
$$
So $\vec{\nabla}\cdot \vec{v}$ simply gives the relative volume change of the fluid element, or the compression rate of volume elements

### Conservation of mass, momentum and energy for a fluid element

Let's start by analyzing the change in mass density $\rho$ of the fluid. For a small fluid element this is simply:
$$
	\rho = \frac{M}{V}
$$
In the Lagrangian frame, by the definition of fluid element, its mass $M$ does not change in time upon following it, what changes is the volume, as we have seen, and thus the density:
$$
	\frac{d\rho}{dt}=\frac{d}{dt} \frac{M}{V} =-\frac{M}{V^2} \frac{dV}{dt}=-\frac{M}{V} \left( \frac{1}{V} \frac{dV}{dt} \right)=-\rho\, \vec{\nabla}\cdot \vec{v}
$$
To translate this to the Eulerian frame we can use the material derivative:
$$
	\frac{d\rho}{dt}=\frac{ \partial \rho }{ \partial t } +\vec{v}\cdot \vec{\nabla}\rho\implies \frac{ \partial \rho }{ \partial t } =-\rho \,\vec{\nabla}\cdot \vec{v}-\vec{v}\cdot \vec{\nabla}\rho=-\vec{\nabla}\cdot \rho \vec{v}
$$
This is exaxtly the continuity equation we already encountered in Electro-Magnetic theory.
$\rho \vec{v}$ is the current mass density. The same result could be achieved by staying in the Eulerian frame without ever using the Lagrangian frame in the same way we did in the course of FISICA 2.

>[!abstract] Balance equation for mass
>
>$$
>	\frac{ \partial \rho }{ \partial t } =-\vec{\nabla}\cdot \rho \vec{v}
>$$

Let's now move to the conservation of momentum.
To derive the conservation of momentum we can proceed in a similar manner.
In the lagrangian description the mass of the fluid is constant, so the acceleration of a fluid element is simply:
$$
	M \frac{d\vec{v}}{dt}=V\rho  \frac{d\vec{v}}{dt}
$$
The total force on the fluid element is the sum of the forces exerted by the surrounding fluid on the element plus external forces like the gravitational force. Those forces are all vectors and act in any direction, because of this, they can be encoded in a stress tensor $\sigma$, with 2 components.
$\sigma_{ij}$ is the $i$-th componnt of the force per unit area on the surface of the fluid element whose normal is pointing outward in the $j$-th direction.
It is possible to show that $\sigma$ must be simmetric. The diagonal components of $\sigma$ are calle normal stresses. In an ideal frictionless fluid $\sigma$ has only normal components, in real viscous fluids there are also other non-diagonal dissipative contributions to $\sigma$.
Using this definition of the stress tensor, we can describe the force exerted by the outer fluid on the element as:
$$
	\int_{S}\sigma\cdot d^2\vec{S}=\int_{V}d^3 \vec{r}\, \vec{\nabla}\cdot \sigma^T=V \vec{\nabla}\cdot \sigma^T=V \vec{\nabla}\cdot \sigma
$$
$\sigma=\sigma^T$ because for a symmetric matrix, its the transpose is the same as the matrix itself.
Taking both this and the gravitational contribution and plugging everything in Newton's second law, we get:
$$
	\rho\frac{d\vec{v}}{dt}=\vec{\nabla}\cdot \sigma+\rho \vec{g}
$$
passing to the eulerian frame using the material derivative, we get:
>[!abstract] Balance equation for momentum
>
>$$
>		\frac{ \partial \rho \vec{v} }{ \partial t } =-\vec{\nabla}\cdot(\rho \vec{v}\vec{v}-\sigma)+\rho \vec{g}
>$$

Where $\vec{v}\vec{v}$ is to be intended as a tensor with components $v_{i}v_{j}$.
This equation expresses that the change in momentum density in a fixed volume element is caused by external forces (like $\vec{g}$) plus the net balance of in- and outflow of momentum density across the boundaries.
$\rho \vec{v}\vec{v}$ is what we called momentum density current in the course of Complements of Electromagnetism

Finally, let's tackle the conservation of energy.
The objective is now to write the balance equation for the energy density per unit mass:
$$
	\epsilon=\frac{v^2}{2}+u
$$
with $u$ internal energy per unit mass.
Proceding in a similar way as the two examples below we should get something along the lines of:
>[!abstract] Balance equation for energy
>
>$$
>	\frac{ \partial \rho\epsilon }{ \partial t } =-\vec{\nabla}\cdot(\rho\epsilon \vec{v}-\sigma\cdot \vec{v}+\vec{J}^q)+\rho \vec{v}\cdot \vec{g} 
>$$

The new term $\vec{J}^q$ is the energy or heat current.
What this is saying is that the change in energy depends from the enrgy that gets in and out of the element with the fluid flow ($\rho\epsilon \vec{v}$) plus the energy that gets exchanged with the other elements through the means of the stress Tensor ($\sigma\cdot \vec{v}$). The last term is the energy change due to heat exchange caused by dissipative processes ($\vec{J}^q$). To this we add the energy change caused by external sources ($\vec{g}$).

The general structure of those 5 balance equations is the latter:
$$
	\frac{ \partial (\text{density}) }{ \partial t }=-\text{div}\,(\text{flux})+\text{sources} 
$$
The density change inside an element is attributed to the net in or outflow at the boundaries (given by the divergence of the flux) to which we add external sources or sinks.
This is because all of those quantities are conserved at a molecular level and the only change can happen when changing the amount of molecules that get in and out form the boundaries of the fluid element.
Energy, momentum, and mass are the only three of such conserved quantities.
### Entropy production equation

From now on I will start to use index notation for tensors.

The balance equations are not closed sets of equations until we specify the form of the stress tensor $\sigma$ and the heat current $\vec{J}^q$.
To specify their meaning we need to pursue a phenomelogical study of the dissipative effects that come into play.
In case of complete absence of dissipative effect (ideal case) the flow is reversible, there are bi external sources and the stress tensor consists only of the pressure field that acts purely on the normal direction of the surface of the flow element. Because the pressure exerts an inward force, opposite to the normal vector, the reversible stress tensor is simply:
$$
	\sigma_{ij}^r=-p \delta_{ij}
$$
When we analyze dissipative effects we need to introduce the dissipative component of $\sigma$.
$$
	\sigma_{ij}^d=\sigma_{ij}-\sigma_{ij}^r
$$
Now, thermodynamics comes into play. The entropy of an isolated system can only increase due to dissipative processes.
We have previously stated that the fluid element is small enough compared to the whole picture to be locally in equilibrium (i.e. temperature and energy are constant along all of the fluid element). Because of this the usual thermodynamics relations apply well to the Lagrangian picture (and should to the Eulerian view as well if we separate clearly what gets in and out of our open system). Because of this we can introduce the entropy per unit mass, $s$, to try to definy $\sigma$ and $\vec{J}$.
We know the laws of thermodynamics for the internal energy so let's change to that.
$$
	u=\epsilon-\frac{v^2}{2}
$$
$$
	\implies \rho  \frac{du}{dt}=\rho  \frac{d\epsilon}{dt}-\rho \vec{v}\cdot \frac{d\vec{v}}{dt}
$$
We already previously derived:
$$
	\rho\frac{dv_{j}}{dt}=\sum_{i}\frac{ \partial  }{ \partial x_{i} } \sigma_{ij}+\rho g_{j}
$$
So:
$$
	\rho \vec{v}\cdot \frac{d\vec{v}}{dt}=\sum_{ij}v_{j}\left[ \frac{ \partial \sigma_{ij} }{ \partial x_{i} } +\rho g_{j} \right]
$$
Let's now move to $\frac{d\epsilon}{dt}$.
$$
	\frac{d\epsilon}{dt}=\frac{ \partial \epsilon }{ \partial t } +\vec{v}\cdot \vec{\nabla}\epsilon
$$
Plugging in the energy bance equation we get:
$$
	\varepsilon \frac{ \partial \rho }{ \partial t }+ \rho  \frac{d\epsilon}{dt} = -\sum_{i} \frac{ \partial  }{ \partial x_{i} } (\rho\varepsilon v_{i})+\sum_{ij} \frac{ \partial  }{ \partial x_{i} } (\sigma_{ij}v_{j})-\sum_{i} \frac{\partial J_{i}^{q}}{\partial x_{i}}+\rho \sum_{i}v_{i}g_{i}+\sum_{i} \rho v_{i} \partial_{i}\epsilon
$$
By expanding the first and second term on the right and using, 
$$\frac{ \partial \rho }{ \partial t } =-\rho \,\vec{\nabla}\cdot \vec{v}-\vec{v}\cdot \vec{\nabla}\rho=-\vec{\nabla}\cdot \rho \vec{v}$$
we get:
$$
	\begin{aligned}
	&-\sum_{i} \frac{ \partial  }{ \partial x_{i} } (\rho\epsilon v_{i})=-\sum_{i}[\epsilon \partial_{i}(\rho v_{i})+\rho v_{i}\partial_{i}\epsilon]
	=\sum_{i}\left[ {\epsilon\left( -\frac{ \partial \rho }{ \partial t }  \right)}+ \rho v_{i} \partial_{i}\varepsilon\right]
	\end{aligned}
$$
$$
	\sum_{ij} \frac{ \partial  }{ \partial x_{i} } (\sigma_{ij}v_{j})=\sum_{ij} v_{j} \frac{ \partial \sigma_{ij} }{ \partial x_{i} } + \sum_{ij} \sigma_{ij} \frac{ \partial v_{i} }{ \partial x_{j} } 
$$
Adding everything together and simplifying we finally arrive to:
$$
	\rho  \frac{du}{dt}=\sum_{ij}\sigma_{ij} \frac{ \partial v_{i} }{ \partial x_{j} } -\vec{\nabla}\cdot \vec{J^q}
$$
Under the hypothesis of local equilibrium (so that we can apply the usual Thermodynamics Relations) we can use the so-called Gibbs-Duhem relation:
$$
	Tds=du+p d\rho^{-1}
$$
with $p$ being the pressure and $\rho$ being the density.
Hence:
$$
	T \frac{ds}{dt}=\frac{du}{dt}-\frac{p}{\rho^2} \frac{d\rho}{dt}
$$
Let's work with this to get an equation for $s$. Let's start by expanding every material derivative.
$$
	\frac{ds}{st}=\frac{ \partial s }{ \partial t } +\vec{v}\cdot \vec{\nabla}s
$$
$$
	\frac{d\rho}{dt}=\frac{ \partial \rho }{ \partial t } +\vec{v}\cdot \vec{\nabla}\rho=-\vec{\nabla}\cdot(\rho \vec{v})+\vec{v}\cdot \vec{\nabla}\rho=-\rho  \vec{\nabla}\cdot \vec{v}
$$

Now we get thte equation:
$$
	\rho \frac{ \partial s }{ \partial t } + \rho \vec{v} \cdot \vec{\nabla s}= \frac{1}{T} \sum_{ij}\sigma_{ij}\left( \frac{ \partial v_{i} }{ \partial x_{j} }-p \frac{ \partial v_{i} }{ \partial x_{i} }  \right) -\frac{\vec{\nabla}\cdot \vec{J}^q}{T}
$$
Now:
$$
	\rho \frac{ \partial s }{ \partial t } + \rho \vec{v} \cdot \vec{\nabla s} = \frac{ \partial \rho s }{ \partial t } -s \frac{ \partial \rho }{ \partial t } +\vec{\nabla}\cdot(\rho \vec{v} s)-s \underbrace{\vec{\nabla}\cdot(\rho \vec{v})}_{ \partial \rho / \partial t}=\frac{ \partial \rho s }{ \partial t } +\vec{\nabla}\cdot(\rho \vec{v} s)
$$
$$
	\frac{\vec{\nabla}\cdot \vec{J}^q}{T}= \vec{\nabla}\cdot\left( \frac{\vec{J}^q}{T} \right)-\vec{J}^q\cdot \vec{\nabla}\left( \frac{1}{T} \right)
$$
Adding everything together we get:
$$
	\frac{ \partial \rho s }{ \partial t } +\vec{\nabla}\cdot\left( \rho \vec{v}s+\frac{\vec{J}^q}{T} \right)= \sum_{ij} \frac{\sigma_{ij}-p\delta_{ij}}{T} \frac{ \partial v_{i} }{ \partial x_{j} } +\vec{J}^q\cdot \vec{\nabla}\left( \frac{1}{T} \right)
$$
With $\sigma_{ij}-p \delta_{ij}=\sigma_{ij}-\sigma^r_{ij}=\sigma^d_{ij}$.
This can be seen as a balance equation for entropy but it's rather an entropy production equation.
We have two flux terms, one for the entropy carried by the fluid (convective term) and one for the entropy carried by the heat current (conductive entropy). On the right hand side we have two entropy sources, one source being the dissipative viscous term (i.e. the forces acting from the fluid on the fluid element) and the other being related to heat conduction and dissipation (this takes the name of thermodynamics force).

### Newtonian fluids

For a simple Newtonian fluid it is indeed possible to find $\sigma_{ij}^d$ and $\vec{J}^q$. In particular they take the following forms (although we won't derive them):
$$
	\sigma_{ij}^d=\eta\left( \frac{ \partial v_{j} }{ \partial x_{i} } +\frac{ \partial v_{i} }{ \partial x_{j} } -\frac{2}{3} \delta_{ij} \vec{\nabla}\cdot \vec{v} \right)+\zeta \delta_{ij} \vec{\nabla}\cdot \vec{v}
$$
and:
$$
	\vec{J}^q=-\kappa_{T}\vec{\nabla}T
$$
We know that the term $\vec{\nabla}\cdot \vec{v}$ measures the compression rate of volume elements, because of this, $\zeta$ takes the name of bulk/compression viscosity and explains the fluid's behaviour under compression.
The first part of $\sigma_{ij}^d$ is traceless an this removes the $A_{ij}$ term of the velocity gradient associated with total compression ($\vec{\nabla}\cdot \vec{v}$). Therefore, this measures only the true shear in the fluid and $\eta$ is called the dynamic viscosity.

The heat current, simply tells us that heat flow is proportional to the temperature gradient and temperature goes from hot to cold spots, as is well known. $\kappa_{T}$ is the thermal conductivity.

With those two well defined, we finally have a closed set of equations.
The mass conservation equation:
$$
	\frac{ \partial \rho }{ \partial t } -\vec{\nabla}\cdot \rho  \vec{v}
$$
The momentum balance equation:
$$
	\frac{ \partial \rho  \vec{v} }{ \partial t } =-\vec{\nabla}\cdot(\rho  \vec{v}\vec{v})-\vec{\nabla}p+\rho \vec{g}+\eta \nabla^2\vec{v}+\left( \frac{1}{3}\eta+\zeta \right)\vec{\nabla}(\vec{\nabla}\cdot \vec{v})
$$
And finally, we get the balance equation for internal energy:
$$
	\frac{ \partial \rho u }{ \partial t } =-\vec{\nabla}\cdot(\rho u \vec{v})-p \vec{\nabla}\cdot \vec{v}+\kappa_{T}\nabla^2T+\eta \sum_{ij}\left( \frac{ \partial v_{j} }{ \partial x_{i} } +\frac{ \partial v_{i} }{ \partial x_{j} } -\frac{2}{3} \delta_{ij} \vec{\nabla}\cdot \vec{v} \right) \frac{ \partial v_{i} }{ \partial x_{j} } + \zeta(\vec{\nabla}\cdot \vec{v})^2
$$
In this equation we can highlight the term $p \vec{\nabla}\cdot \vec{v}$ which is the work done by the pressure in compressing a volume element.
### Incompressible flows

In most cases relevant to soft and active matter, we can treat the fluid as incompressible and reduce the equations for a Newtonian fluid to the Navier-Stokes equations.
There are more rigorous ways to show this, by using the equations governing sound and wave propagation in a fluid, but for the moment being we will only use an intuitive reasoning by saying that an incompressible fluid is one such that it's volume cannot change. This translates to having a compression rate of $0$, which means:
$$
	\vec{\nabla}\cdot \vec{v}=0
$$
### Navier-Stokes equations

Let's consider an incompressible newtonian fluid which is not subject to gravity.
In this scenario the momentum balance equation becomes:
$$
	\rho_{0} \frac{ \partial \vec{v} }{ \partial t } =-\rho \vec{v}\cdot \vec{\nabla}\vec{v}-\vec{\nabla }p +\eta \nabla^2\vec{v}
$$
$$
	\implies \frac{ \partial \vec{v} }{ \partial t } +\vec{v}\cdot \vec{\nabla}\vec{v}=-\frac{\vec{\nabla}p}{\rho_{0}}+\nu \nabla^2\vec{v}
$$
with $\nu= \frac{\eta}{\rho_{0}}$ and takes the name of cinematic viscosity.
This together with the condition of incompressibility takes the name of Navier-Stokes Equations.
It is interesting to see how it would be totally possible to determine the pressure without ever needing additional thermodynamics information, we would instead only need the velocity field. We can thus conclude that for an incompressible fluid thermodynamics does not play an explicit role anymore.
Although simpler than the set of equations from before, those equations are still remarkably difficult to solve and often require clever boundary conditions to simplify the problem.

Additional observation: the Navier-Stokes equations are invariant under galileina transformations!
### The Reynolds number



