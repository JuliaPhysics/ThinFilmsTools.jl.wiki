`MixingRules.jl` contains a bunch of way to combine indices of refraction functions of host materials with embedded materials. All functions exported by this module are for binary mixtures, i.e., you can combine two different indices of refraction, with different rules.

The exported module is under the name `DF`, including the following functions:

```julia
julia> using ThinFilmsTools
julia> DF.Info()
Available mixing rules functions:
   bruggemanspheres(n1, n2, p)
   looyengacylinders(n1, n2, p)
   looyengaspheres(n1, n2, p)
   lorentzlorenz(n1, n2, p)
   maxwellgarnettspheres(n1, n2, p)
   monecke(n1, n2, p)
   gedf(n1, n2, p, β)
   gedf(n1, n2, ϕ, ϕc, tp)
```

To see a particular function information, write for example:
```julia
help?> DF.gedf
  Calculates the complex refractive index of a porous material using a general dielectric model, for nonmagnetic and isotropic materials. It considers n1) hosted in another material (n2).
  
  Usage: neff = gedf(n1, n2, p, β)
  
  Input:
     n1:    refractive index of filling material
     n2:    refractive index of host material
     p:     porosity parameter (real number, 0<p<1), proportion of n1 over total
     β:     either 1 or 3
  
  Output:
     neff:  effective refractive index
  
  Source: Appl. Phys. Lett. 108, 102902 (2016); doi: 10.1063/1.4943639.
```
