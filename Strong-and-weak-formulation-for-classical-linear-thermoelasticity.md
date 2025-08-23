We refer the reader to [this page](https://github.com/rcapillon/thermoelasticity_fem/wiki/Notation-system-and-list-of-symbols) of the wiki to understand the signification of the various symbols.

## Hypotheses
We assume the material is linear isotropic with respect to mechanical as well as thermal properties. That is to say that:
```math
\underline{\underline{\sigma}} = \lambda \; \textrm{tr}(\underline{\underline{\varepsilon}}) \; \underline{\underline{I}} + 2\mu \; \underline{\underline{\varepsilon}}
```
```math
\underline{\underline{k}} = k \; \underline{\underline{I}}
```
and
```math
\underline{\underline{\beta}} = \beta \; \underline{\underline{I}}
```

The first of these equations stipulates that only 2 parameters are required to describe the materials' elasticity, but also serves as the constitutive equation for the mechanical part.

The coupled equations in classical thermoelasticity consist in the equation of motion and the energy balance equation, but before obtaining the strong (local) form of the equations, we have to introduce a few equations:
- the kinematic relation relating the linearized strain tensor to the displacement field:
```math
\underline{\underline{\varepsilon}} = \frac{1}{2} \; \left( \underline{\underline{\nabla}} \underline{u} + \underline{\underline{\nabla}} \underline{u}^T \right)
```
- the Cauchy stress tensor is symmetric (balance of momentum equation)
```math
\underline{\underline{\sigma}} = \underline{\underline{\sigma}}^T
```
- the thermal constitutive equation which here is Fourier's law
```math
\underline{q} = -k \; \underline{\nabla} \theta
```
- the entropy relation
```math
\rho \; s = \frac{\rho \; c}{T_0} \; \theta + \beta \; \textrm{tr}(\underline{\underline{\varepsilon}})
```