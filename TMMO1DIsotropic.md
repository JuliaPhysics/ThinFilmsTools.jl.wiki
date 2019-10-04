Simulation of the propagation of plane waves through an arbitrary layered system of thin-film stacks using optical matrices. Performs the calculation of reflectance, transmittance, absorptance, electromagnetic field and photonic bandgap (for photonic crystals only) using the transfer matrix formalism. This method supports the calculation of isotropic indices of refraction within one-dimensional (1D) media with uniform thickness for each layer. For further details see [https://arxiv.org/abs/1809.07708](https://arxiv.org/abs/1809.07708).

## Main structures

Details about the main structures to construct the models can be found in [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-Structures).

## Examples

Examples are posted in the following pages, and the full code for them can be obtained from [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/tree/master/examples).

  * [Example 1: Thin film single layer](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-1:-Thin-film-single-layer)
  * [Example 2: Brewster's angle](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-2:-Brewster's-angle)
  * [Example 3: Antireflection coating (AR)](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-3:-Antireflection-coating-(AR))
  * [Example 4: Antireflection coating 2 (AR)](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-4:-Antireflection-coating-2-(AR))
  * [Example 5: Multilayer-stack (DBR)](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-5:-Multilayer-stack-(Distributed-Bragg-Reflector,-DBR))
  * [Example 6: Multilayer-stack 2 (DBR)](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-6:-Multilayer-stack-2-(DBR),-angle-and-wavelength)
  * [Example 7: Omnidirectional mirror](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-7:-Omnidirectional-mirror)
  * [Example 8: Fabry-Perot/Microcavity](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-8:-Fabry-Perot-type-multilayer-(Microcavity))

## Usage and description

The typical calling structure is as follow (check out the examples as well):

```julia
solution = TMMO1DIsotropic(beam, layers;
                           λ0=mean(beam.λ), emfflag=false, h=10, pbgflag=false)
```

Where `TMMO1DIsotropic` is the main function to compute the optical properties using `ThinFilmsTools.jl`.

## Input arguments

### LightSource type

`beam` can be constructed using the `PlaneWave` subtype of `LightSource`. It usually wraps the wavelength range and the angles of incidence. For example:

```julia
λ = 200:1000
θ = [0.] # normal incidence
beam = PlaneWave(λ, θ)
```

`TMMO1DIsotropic.jl` performs the calculations by default for both types of polarisation, p/TM and s/TE, at every run. For more details see [PlaneWave structure](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/PlaneWave-structure) inside [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-structures).

### Material type

To define each layer in the sequence, the `LayerTMMO1DIso` structure is a `Material` subtype exported to ensure the proper parameters are included. This subtype is thought for isotropic media (index of refraction). For instance, the structure of layers to simulate is set by letting the input `layers` to collect the information defined before. For instance, to define a thin film single layer with a incident (air) and substrate (silicon) media, we can write:

```julia
layers = [ LayerTMMO1DIso(RIdb.air(beam.λ)),
           LayerTMMO1DIso(RIdb.sno2f(beam.λ), d=250.),
           LayerTMMO1DIso(RIdb.aluminum(beam.λ); type=:OT, d=1/2.),
           LayerTMMO1DIso(RIdb.silicon(beam.λ)) ]
```

For more details, see [LayerTMMO1DIso structure](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/LayerTMMO1DIso-structure) inside [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-structures).

## Optional input arguments

### Reference wavelength

The reference wavelength is used when the input of the thickness is given in units of the reference wavelength. If you defined the `type=:OT` inside `LayerTMMO1DIso`, then the geometrical thickness is calculated based on the reference wavelength and the index of refraction at the given wavelength (see [LayerTMMO1DIso structure](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/LayerTMMO1DIso-structure)).

The reference wavelength is also used to compute the index of refraction at this wavelength (`nλ0`) used to plot the profile of indices in PlottingTools.jl.

By default, the code assigns to the reference wavelength the average of the wavelength range.

### Electromagnetic field (EMF) flag

`emfflag::Bool` is a flag that indicates whether to compute the field distribution inside the multilayer or not. If `emfflag=true`, the EMF is computed, while if `emfflag=false` is not. This is useful especially when you just want the reflectance or transmission spectra information but not the field distribution. The default value is `false`.

### Number of layers division for EMF calculation

`h::Int64` set the number of sub-layers the script will use to divide each layer defined in `layers` to calculate the EMF. If you set `emfflag=true`, then you might want to set this to, say `10`, to better visualize the field distribution. The default value is `10`. If `emfflag=false`, then `h` is neglected. Increasing the value of `h` comes with a higher computing cost.

### Photonic bandgap flag

`pbgflag::Bool` indicates whether to calculate or not the photonic dispersion. It is only useful when computing photonic crystals without defects, i.e., when computing binary periodic systems that alternate two different refractive indexes. By default `pbgflag=false`. Notice that when `λ0 ∉ λ` the `pbgflag` is set to `false`.

## Output arguments

`solution` contains all the information regarding the calculations of the desired parameters. The reflectance and transmittance spectra are calculated by default since is the base of what `TMMO1DIsotropic` does. The other parameters, except the photonic dispersion. Maybe in the future, we can add this flag as well, to only compute the photonic dispersion instead of the whole spectra as well.

### `solution` in details

`solution::TMMO1DIsotropic <: Output` is a structure containing different subtypes of outputs depending on their relation (more or less). There are five subtypes included in the output:

### Spectra subtype of output

`solution.Spectra` contains information on the reflectance, transmittance and Fresnel coefficients spectra. Inside this subtype there exist the following fields:

* `Rp::Array{Float64}(length(beam.λ), length(beam.θ))`: p-TM wave reflectance.

* `Rs::Array{Float64}(length(beam.λ), length(beam.θ))`: s-TE wave reflectance.

* `Tp::Array{Float64}(length(beam.λ), length(beam.θ))`: p-TM wave transmittance.

* `Ts::Array{Float64}(length(beam.λ), length(beam.θ))`: s-TE wave transmittance.

* `ρp::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: p-TM wave complex reflection coefficient.

* `ρs::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: s-TE wave complex reflection coefficient.

* `τp::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: p-TM wave complex transmission coefficient.

* `τs::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: s-TE wave complex transmission coefficient.

### Field subtype of output

`solution.Field` contains information on the electromagnetic field distribution calculated, with the following fields:

* `emfp::Array{Float64}(length(beam.λ), length(beam.θ), length(solution.Misc.ℓ))`: p-TM wave electric field distribution.

* `emfs::Array{Float64}(length(beam.λ), length(beam.θ), length(solution.Misc.ℓ))`: s-TE wave electric field distribution.

### Bloch subtype of output

`solution.Bloch` contains information on the Bloch wavevectors calculated for periodic structures, with the following fields:

* `κp::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: p-TM wave Bloch dispersion wavevectors.

* `κs::Array{ComplexF64}(length(beam.λ), length(beam.θ))`: s-TE wave Bloch dispersion wavevectors.

* `ω::Array{Float64}`(length(beam.λ): angular frequency obtained from the wavelength.

* `Λ::Float64`: Period of a periodic structure. Adds two different thicknesses in a binary periodic multilayer, without considering the incident and emergent media.

* `ωl::Float64` and `ωh::Float64`: Range to mid-range ratios as described [here]( https://science.sciencemag.org/content/282/5394/1679) for a binary periodic photonic crystal.

* `qz::Array{Float64}`: Parallel wavevector use to plot the photonic dispersion in 2D.

### Misc subtype of output

`solution.Misc` gives information about the geometrical (physical) thicknesses in nanometers (even if you input the optical thickness information, the output returns the physical one), the geometrical thickness taking into account the `h` number defined above, and the index of refraction of each layer defined in `layers` at the wavelength of reference `λ0`. The fields are as follow:

* `d::Array{Float64}(size(layers,2))`: geometrical (physical) thickness of each layer as ordered by `n` [nm].

* `ℓ::Array{Float64}((size(layers,2)-2)*h)`: geometrical (physical) thickness of each layer, where each layer is divided into `h` sub-layers [nm], disregarding the incident and emergent media.

* `nλ0::Array{Float64}(size(layers,2))`: profile of index of refraction profile computed at the wavelength reference `λ0`.

* `layers_n::Array{ComplexF64}(length(beam.λ),(size(layers, 2))`: contains the indices of refraction for each wavelength and layer in the structure.

### AdmPhase subtype of output

`solution.AdmPhase`: wraps the admittance for both polarizations and the phase shift angle (for the thickness) of the whole structure. The fields are as follow:

* `ηp::Array{ComplexF64}(length(beam.λ), length(beam.θ), length(size(layers,2)))`: p-TM wave admittance of the structure.

* `ηs::Array{ComplexF64}(length(beam.λ), length(beam.θ), length(size(layers,2)))`: s-TE wave admittance of the structure.

* `δ::Array{ComplexF64}(length(beam.λ), length(beam.θ), length(size(layers,2)))`: phase shift (thickness) of the structure.

### Beam

`solution.Beam`: wraps the information of the input beam with `PlaneWave` structure.

### Information about layers

`solution.Layers`: wraps the information of the input layers.

