The `LayerTMMO1DIso` structure is a `Material` subtype exported to ensure the proper parameters are included for the calculations. This means, the information of each layer of interest are set here. Then you can combine them to arrange the final structure. This subtype is thought for isotropic media (index of refraction).

The structure is used to construct information of the modelled system for simulations, with [TMMO1dIsotropic.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMO1dIsotropic.jl) and for fitting procedures, with [FitReflectance.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/FitReflectance.jl) and [FitTransmittance.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/FitTransmittance.jl).

For using this subtype, we invoke it as follow

```julia
LayerTMMO1DIso(n; type=:GT, d=0.0, nλ0=[-eps()])
```

## Index of refraction

The argument `n` is the complex index of refraction of the layer. Usually the index of refraction depends on the wavelength, for which it can be defined as 

```julia
n = RIdb.air(beam.λ)
n = RI.bruggemanspheresbin(0.89, RIdb.air(beam.λ), RIdb.silicon(beam.λ))
```

using the builtin database and models of indices of refraction and exported by `ThinFilmsTools.jl`, see [`RefractiveIndicesDB.jl`](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesDB.jl) and [`RefractiveIndicesModels.jl`](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesModels.jl). You can use your own index of refraction as long as it is constructed in the same way, a 1D complex floating array.

## Optional input arguments

### Argument `type`

It is used to define how to treat the input thickness parameter `d`. `type` takes one of the following values for each layer:

`type = :GT`, which indicates an input layer with its complex index of refraction `n` and geometrical thickness `d` in nanometers. Here, `d` has to be defined as the actual (physical) thickness of the layer. **This is the default value of the `type` parameter**.

`type = :OT`, which is used to construct a layer with refractive `n` and the fraction of optical thickness. This is useful for multilayer stacks ([Distributed Bragg Reflector](https://en.wikipedia.org/wiki/Distributed_Bragg_reflector)) normally specified in terms of quarter/half-wave layers.

Both types can be mixed into a sequence of layers, for instance:

```julia
layers = [ LayerTMMO1DIso(RIdb.air(beam.λ)),
           LayerTMMO1DIso(RI.looyengaspheresbin(0.89, RIdb.air(beam.λ), RIdb.silicon(beam.λ)); d=77.),
           LayerTMMO1DIso(RIdb.dummy(beam.λ, 1.45, 0.); type=:OT, d=1/4.),
           LayerTMMO1DIso(RIdb.dummy(beam.λ, 3.45, 0.); type=:OT, d=1/2.) ]
```

The structure of layers to simulate is set by letting the input `layers` to collect the information defined before. For instance, to define a thin film single layer with a incident (air) and substrate (silicon) media, we can write:

```julia
layers = [ LayerTMMO1DIso(RIdb.air(beam.λ)),
           LayerTMMO1DIso(RIdb.sno2f(beam.λ); d=250.),
           LayerTMMO1DIso(RIdb.silicon(beam.λ)) ]
```

### Argument `d`

The thickness of the layer is defined here. Depending on the `type` chosen, this value is taken as the fraction of optical thickness (`type=:OT`) or as the geometrical (physical) thickness in nanometers (`type=:GT`). For instance:

```julia
d = 250.0 # nm, type=:GT
d = 1/4. # type=:OT
```

For all cases, the thicknesses of the first and last layers are not taken into account as the calculations are performed for semi-infinite incident/substrate media, so we just put a zero regardless of the subtype.

**Be careful not to set `d = 1/4.` with `type=:GT` (default), because you will get undesired results.**

### Argument `nλ0`

The parameter `nλ0` is used to calculate the thickness of the layer when is set to `type=:OT`, and also to plot the profile of indices of refraction.

This parameter is a complex floating number, containing the index of refraction of the reference wavelength. For instance:

```julia
nλ0 = RIdb.dummy(beam.λ0, 3.45, 0.))
nλ0 = RIdb.air(beam.λ0)
```

By default, if you do not specify this number, it will be set to the index of refraction of the layer at `λ0`.
