The `Planewave` is a `LightSource` subtype exported by `TMMO1DIsotropic.jl` in order to structure the input data of the beam or incident light in the calculations.

To call this subtype we can write

```julia
beam = PlaneWave(λ, θ)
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
