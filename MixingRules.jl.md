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
help?> DF.looyengaspheres
  Calculates the complex refractive index of the porous material using
  Looyenga-Landau-Lifshitz model, for nonmagnetic and isotropic materials.
  It considers spheres (n1) hosted in another material (n2).
  
  Usage:
     neff = looyengaspheres(n1,n2,p)
  
  Input:
     n1:    refractive index of material 1
     n2:    refractive index of material 2
     p:     porosity parameter (real number, 0<p<1), proportion of n1 over total
  
  Output:
     neff:  effective refractive index
  
  Source: IEEE TRANSACTIONS ON GEOSCIENCE AND REMOTE SENSING, VOL. 38, NO. 3, MAY 2000.
```

### Usage

For using these functions combined with the indices of refraction from the [RefractiveIndicesDB.jl]() you can write for instance:

```julia
n = DF.looyengaspheres(RIdb.air(beam.λ),RIdb.silicon(beam.λ),0.86)
```
