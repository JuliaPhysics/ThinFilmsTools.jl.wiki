Simulation of the propagation of plane waves through arbitrary layered system of thin film stacks using optical matrices. Performs the calculation of reflectance, transmittance, absorptance, electromagnetic field and photonic band gap (for photonic crystals only) using the transfer matrix formalism. This method supports the calculation of isotropic indices of refraction within one-dimensional (1D) media. For further details see [https://arxiv.org/abs/1809.07708](https://arxiv.org/abs/1809.07708).

## Usage and description

The typical calling structure is as follow (check out the examples as well):

```julia
solution = TMMO1DIsotropic(beam, layers; emfflag=false, h=1, pbgflag=false)
```

Where `TMMO1DIsotropic` is the main function to compute the optical quantities exported from the module `ThinFilmsTools.jl`.

## Input arguments

### LightSource type

`beam::PlaneWave` is a subtype that defines the type of light source used in the simulation. At the moment the only subtype accepted is `PlaneWave <: LightSource`, which is exported by `TMMO1DIsotropic.jl`. To call this subtype we can write `beam = PlaneWave(λ, λ0, θ)`, where the parameters required are described below.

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

`TMMO1DIsotropic.jl` performs the calculations by default for both types, p/TM and s/TE waves, at every run.

### Material type

To define each layer in the sequence, the `LayerTMMO1DIso` structure is a `Material` subtype exported to ensure the proper parameters are included. This subtype is thought for isotropic media (index of refraction). For this, we invoke it as follow: `LayerTMMO1DIso(type=, n=, d=, nλ0=)`.

#### First argument: type

The first argument is used to define how treat the input thickness parameter `d`. `type` takes one of the following values for each layer:

`type = :GT`, which indicates an input layer with its complex index of refraction `n` and geometrical thickness `d` in nanometers. Here, `d` has to be defined as the actual (physical) thickness of the layer.

`type = :OT`, which is used to construct a layer with refractive `n` and the fraction of optical thickness at `beam.λ0`. This is useful for multilayer stacks ([Distributed Bragg Reflector](https://en.wikipedia.org/wiki/Distributed_Bragg_reflector)) normally specified in terms of quarter/half-wave layers.

Both types can be mixed into a sequence of layers, for instance:

```julia
LayerTMMO1DIso(type=:GT, n=air(beam.λ), d=0.),
LayerTMMO1DIso(type=:GT, n=looyengaspheres(air(beam.λ),silicon(beam.λ),0.89), d=77.)
LayerTMMO1DIso(type=:OT, n=dummy(beam.λ, 1.45, 0.), d=1/4.)
LayerTMMO1DIso(type=:OT, n=dummy(beam.λ, 3.45, 0.), d=1/4.)
```

The parameter `nλ0` is optional and is to be used when the wavelength range, `λ`, defined in `beam` does not include the reference wavelength, `λ0`. In this case, you must define the index of refraction at this wavelength, for example:

```julia
LayerTMMO1DIso(type=:OT, n=dummy(beam.λ, 3.45, 0.), d=1/4., nλ0=dummy([beam.λ0], 3.45, 0.))
LayerTMMO1DIso(type=:GT, n=dummy(beam.λ, 3.45, 0.), d=200., nλ0=dummy([beam.λ0], 3.45, 0.))
```

Notice that if `λ0 ∈ λ` the parameter `nλ0` is ignored.

The structure of layers to simulate is set by letting the input `layers` to collect the information defined before. For instance, to define a thin film single layer with a incident (air) and substrate (silicon) media, we can write:

```julia
layers = [ LayerTMMO1DIso(type=:GT, n=air(beam.λ), d=0.),
           LayerTMMO1DIso(type=:GT, n=sno2f(beam.λ), d=250.),
           LayerTMMO1DIso(type=:GT, n=silicon(beam.λ), d=0.)
```

For all cases, the thicknesses of the first and last layers are not taken into account as the calculations are performed for semi-infinite incident/substrate media, so we just put a zero regardless of the subtype.

## Optional input arguments

### Electromagnetic field (EMF) flag

`emfflag::Bool` is a flag that indicates whether to compute the field distribution inside the multilayer or not. If `emfflag=true`, the EMF is computed, while if `emfflag=false` is not. This is useful especially when you just want the reflectance or transmission spectra information but not the field distribution. The default value is `false`.

### Number of layers division for EMF calculation

`h::Int64` set the number of sub-layers the script will use to divide each layer defined in `layers` to calculate the EMF. If you set `emfflag=true` then you might want to set this to, say `10`, to better visualise the field distribution. You can think as to have more resolution when increasing `h`. The default value is `1`. If `emfflag=false`, then `h` is neglected.

### Photonic band gap flag

`pbgflag::Bool` indicates whether to calculate or not the photonic dispersion. It is only useful when computing photonic crystals whithout defects, i.e., when computing binary periodic systems that alternate two different refractive indexes. By default `pbgflag=false`. Notice that when `λ0 ∉ λ` the `pbgflag` is set to `false`.

## Output arguments

`solution` contains all the information regarding the calculations of the desired parameters. The reflectance and transmittance spectra are calculated by default since is the base of what `TMMO1DIsotropic` does. The other parameters, except the photonic dispersion. Maybe in the future we can add this flag as well, to only compute the photonic dispersion instead of the whole spectra as well.

### `solution` in details

`solution::TMMO1DIsotropic <: Output` is a structure containing different subtypes of outputs depending on their relation (more or less). There are five subtypes included in the output:

### Spectra subtype of output

`solution.Spectra` contains information on the reflectance, transmittance and fresnell coefficients spectra. Inside this subtype there exist the following fields:

`Rp::Array{Float64}(length(beam.λ), length(beam.θ))`: p-TM wave reflectance.

`Rs::Array{Float64}(length(beam.λ), length(beam.θ))`: s-TE wave reflectance.

`Tp::Array{Float64}(length(beam.λ), length(beam.θ))`: p-TM wave transmittance.

`Ts::Array{Float64}(length(beam.λ), length(beam.θ))`: s-TE wave transmittance.

`ρp::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: p-TM wave complex reflection coefficient.

`ρs::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: s-TE wave complex reflection coefficient.

`τp::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: p-TM wave complex transmission coefficient.

`τs::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: s-TE wave complex transmission coefficient.

### Field subtype of output

`solution.Field` contains information on the electromagnetic field distribution calculated, with the following fields:

`emfp::Array{Float64}(length(beam.λ), length(beam.θ), length(results.Misc.ℓ))`: p-TM wave electric field distribution.

`emfs::Array{Float64}(length(beam.λ), length(beam.θ), length(results.Misc.ℓ))`: s-TE wave electric field distribution.

### Bloch subtype of output

`solution.Bloch` contains information on the Bloch wavevectors calculated for periodic structures, with the following fields:

`κp::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: p-TM wave Bloch dispersion wavevectors.

`κs::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: s-TE wave Bloch dispersion wavevectors.

`ω::Array{Float64}`(length(beam.λ): angular frequency obtained from the wavelength.

`Λ::Float64`: Period of a periodic structure. Adds two different thicknesses in a binary periodic multilayer, without considering the incident and emergent media.

### Misc subtype of output

`solution.Misc` gives information about the geometrical (physical) thicknesses in nanometers (even if you input the optical thickness information, the output returns the physical one), the geometrical thickness taking into account the `h` number defined above, and the index of refraction of each layer defined in `layers` at the wavelength of reference `λ0`. The fields are as follow:

`d::Array{Float64}(size(layers,2))`: geometrical (physical) thickness of each layer as ordered by `n` [nm].

`ℓ::Array{Float64}((size(layers,2)-2)*h)`: geometrical (physical) thickness of each layer, where each layer is divided into `h` sub-layers [nm].

`nλ0::Array{Float64}(size(layers,2))`: profile of index of refraction profile computed at the wavelength reference `λ0`.

`nseq::Array{ComplexF64}(length(beam.λ),(size(layers, 2))`: contains the indices of refraction for each wavelength and layer in the structure.

### AdmPhase subtype of output

`solution.AdmPhase`: wraps the admittance for both polarizations and the phase shift angle (for the thickness) of the whole structure. The fields are as follow:

`ηp::Array{ComplexF64}(length(beam.λ), length(beam.θ), length(size(nseq,2)))`: p-TM wave admittance of the structure.

`ηs::Array{ComplexF64}(length(beam.λ), length(beam.θ), length(size(nseq,2)))`: s-TE wave admittance of the structure.

`δ::Array{ComplexF64}(length(beam.λ), length(beam.θ), length(size(nseq,2)))`: phase shift (thickness) of the structure.

## Examples
Examples are posted in the following pages, and the full code for them can be obtained from [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/tree/master/examples).