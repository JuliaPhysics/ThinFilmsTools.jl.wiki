Simulation of the propagation of plane waves through arbitrary layered system of thin film stacks using optical matrices. Performs the calculation of reflectance, transmittance, absorptance, electromagnetic field and photonic band gap (for photonic crystals only) using the transfer matrix formalism. For further details see [https://arxiv.org/abs/1809.07708](https://arxiv.org/abs/1809.07708).

## Usage

The typical calling structure is as follow:

```julia
solution = TMMOptics(beam, layers; emfflag=false, h=1, pbgflag=false)
```

Where `TMMOptics` is the main function to compute the optical quantities exported from the module `ThinFilmsTools.jl`.

## Input arguments

### LightSource type

`beam::PlaneWave` is a subtype that defines the type of light source used in the simulation. At the moment the only subtype accepted is `PlaneWave <: LightSource`, which is exported by `TMMOptics.jl`. To call this subtype we can write `beam = PlaneWave(λ, λ0, θ)`, where the parameters required are described below.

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

#### Angle of incidence

`θ` defines the angle of incidence (in degrees) of the wave into the first (incident) medium. It takes the same type of input as `λ`. For instance:
```julia
θ = LinRange(0, 90, 901)
θ = [0.] # zero degress --> normal incidence
θ = [45.] # 45. degrees
θ = 0:1:60
```

By setting `θ` and `λ` as arrays with more than one element each, the quantities that depends on them will be output as 2d-array or 3d-array.