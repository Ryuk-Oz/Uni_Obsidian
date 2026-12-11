During this basic overview of the topic we won't derive everything starting from a microscopic point of view, through the lenses of statistical mechanics, we will instead adopt coarse-graining approach to the topic.
What we will do is to consider identifiable fluid elements large enough to contain enough building blocks (i.e. molecules) for it's avarage quantities to be well defined. We will follow this element as it flows and deforms along the fluid. This approach is what it's commonly called the Lagrangian Approach to fluid dynamics.
Another thing to keep in mind is that fluid dynamics is an example of continuum mechanics and many of the reasoning and maths used in it can be reapplied elsewhere
## Index

1. [[Material or convective derivative]]
2. [[Components of a flow]]
3. [[Conservation laws for a fluid]]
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
So $\vec{\nabla}\cdot \vec{v}$ simply gives the relative volume change of the fluid element.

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

>[!abstract] Conservation of mass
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
>[!abstract] Conservation of momentum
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
>[!abstract] Conservation of energy
>
>$$
>	\frac{ \partial \rho\epsilon }{ \partial t } =-\vec{\nabla}\cdot(\rho\epsilon \vec{v}-\sigma\cdot \vec{v}+\vec{J}^q)+\rho \vec{v}\cdot \vec{g} 
>$$

The new term $\vec{J}^q$ is the energy or heat current.
Try deriving this as an exercise.
### Onsager reciprocity relations



