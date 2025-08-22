For the sake of brevity in the rest of this page, we denote by $\underline{\delta}$ the vector of nodal unknowns, mixing nodal displacements and temperature difference in a known order. The Finite Element matrices are also assumed to follow the same numbering.

We assume the transient study starts at time $t = 0$ and goes on with time step $\Delta t$ for $N$ time steps. Subscript $\underline{\delta}_n$ will denote the time step numbering, with $n \in {1, \ldots, N}$.

As, in this package, mechanical and thermal properties are assumed constant through time, only the vector of nodal unknowns $\underline{\delta}$ is indexed by time.

Also, the global force vector $\underline{F}$ is assumed to already incorporate Dirichlet boundary conditions with respect to displacement and temperature.

Finally, as this algorithm is sometimes called the *Newmark-beta method*, parametrized by $\gamma$ and $\beta$, we will use both these symbols in the equation, meaning that $\beta$ does not refer to the thermal modulus in this page. Common values for these parameters are $\gamma = \frac{1}{2}$ and $\beta = \frac{1}{4}$, which yields an implicit scheme called the average constant acceleration.

## Updating rules of the Newmark algorithm
Given acceleration $\underline{\delta}_{n+1}$ at time step $n+1$, we have the following updating rules for the velocity and 'displacement' (which is a mix of mechanical displacement and temperature differences):

```math
\underline{\delta}_{n+1} = \underline{\dot{\delta}}_n + (1-\gamma) \; \Delta t \; \underline{\ddot{\delta}}_n + \gamma \; \Delta t \; \underline{\ddot{u}}_{n+1}
```
```math
\underline{\delta}_{n+1} = \underline{\delta}_n + \Delta t \; \underline{\dot{u}}_n + \frac{\Delta t^2}{2} \; \left((1 - 2\beta) \; \underline{\ddot{u}}_n + 2\beta \; \underline{\ddot{u}}_{n+1}\right)
```

## Governing equation
As per [[this page|Finite Element discretization and Dirichlet boundary conditions]]
