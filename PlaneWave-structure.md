The `Planewave` is a `LightSource` subtype exported by `TMMO1DIsotropic.jl` in order to structure the input data of the beam or incident light in the simulation.

To call this subtype we can write

```julia
beam = PlaneWave(λ, λ0, θ)
```

where all the parameters required are described below.

#### Wavelength range

`λ` defines the wavelength range in nanometers, over which the calculations are performed. The recommended input are 1-d arrays, linear or step ranges (although not explicitly defined). For instance:
```julia
λ = LinRange(200, 1000, 801)
λ = 200:1000
λ = [245. 300. 450. 868.]
λ = [632.]
```

#### Reference wavelength

`λ0::Float64` sets the reference wavelength in nanometers, especially useful when computing mutlilayer stacks. It is used to compute the geometrical (physical) thickness of each layer and also to plot the profile of index of refraction allowing to visualise the optical structure processed. Accepts floating numbers. For instance:
```julia
λ0 = 632.8
```
The reference wavelength is also used to compute the index of refraction at this wavelength (`nλ0`) used to plot the profile of indices in `PlottingTools.jl`, provided `λ0` lies inside the wavelength range `λ`.
* [MixingRules.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/MixingRules.jl)
* [PlottingTools.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/PlottingTools.jl)
* [RefractiveIndicesDB.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesDB.jl)

#### Angle of incidence

`θ` defines the angle of incidence (in degrees) of the wave into the first (incident) medium. It takes the same type of input as `λ`. For instance:

```julia
θ = LinRange(0, 90, 901)
θ = [0.] # zero degress --> normal incidence
θ = [45.] # 45. degrees
θ = 0:1:60
```

By setting `θ` and `λ` as arrays with more than one element each, the quantities that depends on them will be output as 2d-array or 3d-array.

`TMMO1DIsotropic.jl` performs the calculations by default for both types of polarisation, p/TM and s/TE, at every run.
