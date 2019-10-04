Brewster's angle is the angle of incidence at which light, with a particular polarization, is perfectly transmitted through a transparent dielectric surface, with no reflection. When unpolarized light is incident at this angle, the light that is reflected from the surface is therefore perfectly polarized. 

Here we calculate the reflectance spectra for both polarizations and compare how they behave for the different angles of incidence. Example took from [here](https://www.rp-photonics.com/brewsters_angle.html).

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/brewsterAngleAirSiO2.jl).

### Load modules

We will use the `Plots` and main modules for calculation and plotting:

```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
using ThinFilmsTools
```

### Define the parameters of the beam

```julia
λ = [1064.]
θi = 0.01
θf = 90
θ = LinRange(θi, θf, 901)
beam = PlaneWave(λ, θ)
```

### Define layers for the structure

Here, we notice that `λ` is outside the range, but instead of specifying the `nλ0` parameter in the second layer, we use the one by default, since there is only one wavelength. Also, we simulate the systems with three layers although we are actually interested in the interface of the first two, for which put different thicknesses in the last two.

```julia
layers = [ LayerTMMO1DIso(RIdb.dummy(beam.λ, 1., 0.)),
           LayerTMMO1DIso(RIdb.dummy(beam.λ, 1.5, 0.); d=10.),
           LayerTMMOor1DIso(RIdb.dummy(beam.λ, 1.5, 0.)) ]
```

### Reference wavelength

```julia
λ0 = 510.0
```

### Call the main script

After defining the parameters we call the main function for it `TMMO1DIsotropic` and store the results in sol:

```julia
sol = TMMO1DIsotropic(beam, layers; λ0=λ0)the
```

### Optional examples to plot results

We plot the reflectance for both polarizations and the ratio:

```julia
plot(TMMOplotSpectraAngle1D(), 
     sol.Beam.θ, [sol.Spectra.Rp[1,:], sol.Spectra.Rs[1,:],
     sol.Spectra.Rs[1,:]./sol.Spectra.Rp[1,:]./1000.],
     label=["p-wave" "s-wave" "(Rs/Rp)/1000"],
     line=([:solid :dash :dashdot]),
     xlims=(sol.Beam.θ[1], sol.Beam.θ[end]), yaxis=("Reflectance", (0.,0.2)))
gui()
```

![Example 2: Brewster](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/brewsterAngle-jl/Spectra.png "Example 2: Brewster's angle, Spectra")


And we plot the refractive index profile

```julia
plot(TMMOplotNprofile(), sol)
gui()
```

![Example 2: Brewster](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/brewsterAngle-jl/Nprofile.png "Example 2: Brewster's angle, Nprofile")

Where we can see the last two layers having the same index of refraction, but different thicknesses, since the last one is the substrate, treated as a semi-infinite medium.
