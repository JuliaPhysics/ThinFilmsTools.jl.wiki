Let's take another example defining two AR systems with two layers plus the incident and emergent media. The parameters for each layer are taken from Macleod, Thin-Film Optical Filters (2018) Fig. 4.15.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/arCoatingMacleod2018Fig4_15.jl).

### Load modules

```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
using ThinFilmsTools
```

### Define beam

```julia
λi = 400 # intial wavelength [nm]
λf = 700 # final wavelength [nm]
λ = LinRange(λi, λf, λf-λi+1) # wavelength range [nm]
θ = [0.]
beam = PlaneWave(λ, θ)
```

### Build up the layers

We have two different systems of AR with active layers being tantalum oxide and yttrium oxide, respectively. Here we explicitly defined the thicknesses as quarter and half-wavelength.

```julia
layers1 = [ LayerTMMO1DIso(RIdb.air(beam.λ)),
            LayerTMMO1DIso(RIdb.dummy(beam.λ, 1.38, 0.); type=:OT, d=1/4.),
            LayerTMMO1DIso(RIdb.dummy(beam.λ, 2.15, 0.); type=:OT, d=1/2.),
            LayerTMMO1DIso(RIdb.bk7(beam.λ)) ]

layers2 = [ LayerTMMO1DIso(RIdb.air(beam.λ)),
            LayerTMMO1DIso(RIdb.dummy(beam.λ, 1.38, 0.); type=:OT, d=1/4.),
            LayerTMMO1DIso(RIdb.dummy(beam.λ, 1.9, 0.); type=:OT, d=1/2.),
            LayerTMMO1DIso(RIdb.bk7(beam.λ)) ]
```

### Reference wavelength

We set the reference wavelength to be 509.8 nm, so the thickness is calculated accordingly.

```julia
λ0 = 509.8
```

### Call the main script

We solve for the two systems:

```julia
sol1 = TMMO1DIsotropic(beam, layers1; λ0=λ0)
sol2 = TMMO1DIsotropic(beam, layers2; λ0=λ0)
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
plot(TMMOplotNprofile(), sol1)
gui()
```

![Example 4: AR Coating](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/arCoatingMacleod-jl/Nprofile_1.png "Example 4: AR Coating, Nprofile 1")

```julia
plot(TMMOplotNprofile(), sol2)
gui()
```

![Example 4: AR Coating](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/arCoatingMacleod-jl/Nprofile_2.png "Example 4: AR Coating, Nprofile 2")