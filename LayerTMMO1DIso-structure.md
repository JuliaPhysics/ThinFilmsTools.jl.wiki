The `LayerTMMO1DIso` structure is a `Material` subtype exported to ensure the proper parameters are included for the simulation. This means, the information of each layer of interest are set here. Then you can combine them to arrange the final structure. This subtype is thought for isotropic media (index of refraction).

For using this subtype, we invoke it as follow

```julia
LayerTMMO1DIso(type=, n=, d=, nλ0=[0.])
```

#### Argument `type`

The first argument is used to define how to treat the input thickness parameter `d`. `type` takes one of the following values for each layer:

`type = :GT`, which indicates an input layer with its complex index of refraction `n` and geometrical thickness `d` in nanometers. Here, `d` has to be defined as the actual (physical) thickness of the layer.

`type = :OT`, which is used to construct a layer with refractive `n` and the fraction of optical thickness at `beam.λ0`. This is useful for multilayer stacks ([Distributed Bragg Reflector](https://en.wikipedia.org/wiki/Distributed_Bragg_reflector)) normally specified in terms of quarter/half-wave layers.

Both types can be mixed into a sequence of layers, for instance:

```julia
layers = [ LayerTMMO1DIso(type=:GT, n=RIdb.air(beam.λ), d=0.),
           LayerTMMO1DIso(type=:GT, n=DF.looyengaspheres(RIdb.air(beam.λ),RIdb.silicon(beam.λ),0.89), d=77.),
           LayerTMMO1DIso(type=:OT, n=RIdb.dummy(beam.λ, 1.45, 0.), d=1/4.),
           LayerTMMO1DIso(type=:OT, n=RIdb.dummy(beam.λ, 3.45, 0.), d=1/4.) ]
```

The structure of layers to simulate is set by letting the input `layers` to collect the information defined before. For instance, to define a thin film single layer with a incident (air) and substrate (silicon) media, we can write:

```julia
layers = [ LayerTMMO1DIso(type=:GT, n=RIdb.air(beam.λ), d=0.),
           LayerTMMO1DIso(type=:GT, n=RIdb.sno2f(beam.λ), d=250.),
           LayerTMMO1DIso(type=:GT, n=RIdb.silicon(beam.λ), d=0.)
```

#### Argument `n`

The argument `n` takes the complex index of refraction of the layer. Usually the index of refraction depends on the wavelength, for which it is defined as 

```julia
n = RIdb.air(beam.λ)
n = DF.looyengaspheres(RIdb.air(beam.λ),RIdb.silicon(beam.λ),0.89)
```

using the builtin database of indices of refraction exported by `ThinFilmsTools.jl`, see [`RefractiveIndicesDB.jl`](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesDB.jl). You can use your own index of refraction as long as it is constructed in the same way, a 1D complex floating array.

#### Argument `d`

The thickness of the layer is defined here. Depending on the `type` chosen, this value is taken as the fraction of optical thickness (`type=:OT`) or as the geometrical (physical) thickness in nanometers (`type=:GT`). For instance:

```julia
d = 250.0 # nm, type=:GT
d = 1/4. # type=:OT
```

For all cases, the thicknesses of the first and last layers are not taken into account as the calculations are performed for semi-infinite incident/substrate media, so we just put a zero regardless of the subtype.

#### Argument `nλ0`

The parameter `nλ0` is optional and is used when the wavelength range, `λ`, defined in `beam` does not include the reference wavelength, `λ0`. In this case, you must define the index of refraction at this wavelength, otherwise, the program will calculate it using the average of the index of refraction of that layer, i.e., `nλ0 = mean(n)`. The default value is `[0.]`.

This parameter is a complex floating number, containing the index of refraction of the reference wavelength. For instance:

```julia
nλ0 = RIdb.dummy(beam.λ0, 3.45, 0.))
nλ0 = RIdb.air(beam.λ0)
```

Notice that if `λ0 ∈ λ` the parameter `nλ0` is ignored.
