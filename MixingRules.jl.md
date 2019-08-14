`MixingRules.jl` contains a bunch of way to combine indices of refraction functions of host materials with embedded materials. All functions exported by this module are for binary mixtures, i.e., you can combine two different indices of refraction, with different rules.

In order to view the available functions type:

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

The exported module is under the name `DF`, including the following functions:

