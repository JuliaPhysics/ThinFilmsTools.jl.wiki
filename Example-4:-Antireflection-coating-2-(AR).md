Latest Update: Aug 13, 2019 <br>

Let's take another example defining two AR systems with two layers plus the incident and emergent media. The parameters for each layer are taken from Macleod, Thin Film Optical Filters (2018) Fig. 4.15.

### Load modules

```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
include("ThinFilmsTools.jl")
using Main.ThinFilmsTools
```

### Define beam

```julia
λi = 400 # intial wavelength [nm]
λf = 700 # final wavelength [nm]
λ = LinRange(λi, λf, λf-λi+1) # wavelength range [nm]
λ0 = 509.8
θ = [0.]
beam = PlaneWave(λ, λ0, θ)
```

### Build up the layers

We have two different systems of AR with active layers being tantalum oxide and  yttrium oxide , respectively.

```julia
layers1 = [ LayerTMMO1DIso(type=:GT, n=RIdb.air(beam.λ), d=0.),
            LayerTMMO1DIso(type=:OT, n=RIdb.dummy(beam.λ, 1.38, 0.), d=1/4.),
            LayerTMMO1DIso(type=:OT, n=RIdb.dummy(beam.λ, 2.15, 0.), d=1/2.),
            LayerTMMO1DIso(type=:GT, n=RIdb.bk7(beam.λ), d=0.) ]
layers2 = [ LayerTMMO1DIso(type=:GT, n=RIdb.air(beam.λ), d=0.),
            LayerTMMO1DIso(type=:OT, n=RIdb.dummy(beam.λ, 1.38, 0.), d=1/4.),
            LayerTMMO1DIso(type=:OT, n=RIdb.dummy(beam.λ, 1.9, 0.), d=1/2.),
            LayerTMMO1DIso(type=:GT, n=RIdb.bk7(beam.λ), d=0.) ]
```

### Call main script

We solve for the two systems:

```julia
sol1 = TMMO1DIsotropic(beam, layers1)
sol2 = TMMO1DIsotropic(beam, layers2)
```

### Optional examples to plot results

We plot the Reflectance spectra for the two systems as follow:

```julia
plot(TMMOplotSpectra1D(),
     sol1.Beam.λ, sol1.Spectra.Rs, label=L"Ta$_2$O$_5$", 
     line=(:solid),
     ylims=(0.0, 0.025), xlims=(sol1.Beam.λ[1], sol1.Beam.λ[end]))
plot!(TMMOplotSpectra1D(), sol2.Beam.λ, sol2.Spectra.Rs,
      label=L"Y$_2$O$_3$", line=(:dashdot))
gui()
```

![Example 4: AR Coating](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/arCoatingMacleod-jl/Spectra.png "Example 4: AR Coating, Spectra")

And the indices profiles as well, for tantala and yttria, respectively:

```julia
TMMOplotNprofile(sol1;)
TMMOplotNprofile(sol2;)
```

![Example 4: AR Coating](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/arCoatingMacleod-jl/Nprofile_1.png "Example 4: AR Coating, Nprofile 1")

![Example 4: AR Coating](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/arCoatingMacleod-jl/Nprofile_2.png "Example 4: AR Coating, Nprofile 2")