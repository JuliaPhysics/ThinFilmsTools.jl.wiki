Now we can draw an example of another type of thin-film multilayer stack (AR are also multilayer, but they are referred to as AR within the literature). Here, we will alternate two different layers periodically, plus the two incident and emergent media, giving one type of the so-called [DBR](https://en.wikipedia.org/wiki/Distributed_Bragg_reflector).

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/braggStack_1D.jl).

### Load modules

```julia
using Plots, LaTeXStrings
pyplot()
using ThinFilmsTools
```

### Define beam
```julia
λi = 200 # intial wavelength [nm]
λf = 1000 # final wavelength [nm]
λ = LinRange(λi, λf, λf-λi) # wavelength range [nm]
θ = [0.] # angle of incidence [degrees]
beam = PlaneWave(λ, θ)
```

### Build up the layers

```julia
l0 = LayerTMMO(RIdb.air(beam.λ))
l1 = LayerTMMO(RIdb.dummy(beam.λ, 1.45, 0.0); type=:OT, d=1.0/4.0)
l2 = LayerTMMO(RIdb.dummy(beam.λ, 3.45, 0.0); type=:OT, d=1.0/4.0)
layers = [l0, l1, l2, l1, l2, l1, l2, l1, l2, l0]
```

### Reference wavelength

```julia
λ0 = 700.0
```

### Solve

```julia
sol = tmm_optics(beam, layers; λ0=λ0, emfflag=true, h=10, pbgflag=true)
```

### Optional examples to plot results

We plot the spectra, the distribution of electric field inside the stack in `log` for better visualisation, the indices profile and the dispersion.

```julia
# Plot spectra
plot(Spectrum1D(),
    sol.beam.λ, [sol.Spectra.Rp, sol.Spectra.Tp, 1.0.-(sol.Spectra.Rp.+sol.Spectra.Tp)], 
    label=["Reflectance" "Transmittance" "Absorbance"],
    line=([:solid :dash :dashdot]),
    ylims=(0.0,1.0),
    xlims=(sol.beam.λ[1], sol.beam.λ[end]),
);
gui()

# Plot the EMF pattern for normal incidence
plot(EMF2D(),
    sol.beam.λ, sol.Misc.ℓ, log10.(sol.Field.emfp[:,1,:]),
    title=("Log of EMF intensity"),
);
gui()

# plot the refractive index profile
plot(RIprofile(), sol; plotemf=true)
gui()

# plot the photonic dispersion with custom function
plot(PBGDispersion1D(), sol.Bloch)
gui()

plot(PBGDispersion1Dalt(), sol.Bloch)
gui()

plot(PBGDispersion1Dimre(), sol.Bloch)
gui()
```

And we get:

![Example 5: DBR](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack1D-jl/Spectra.png "Example 5: DBR, Spectra")

![Example 5: DBR](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack1D-jl/EMF.png "Example 5: DBR, EMF")

![Example 5: DBR](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack1D-jl/Nprofile.png "Example 5: DBR, Nprofile")

![Example 5: DBR](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack1D-jl/NprofileEMF.png "Example 5: DBR, NprofileEMF")

![Example 5: DBR](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack1D-jl/Dispersion_1d.png "Example 5: DBR, Dispersion")

![Example 5: DBR IMRE](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack1D-jl/Dispersion_1d_imre.png "Example 5: DBR, Dispersion IMRE")

![Example 5: DBR Alt](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack1D-jl/Dispersion_1d_alt.png "Example 5: DBR, Dispersion Alt")

Notice that there are two plots of indices profile, where the second one overlaps the electric field across the multilayer for both polarisations, at the default wavelength and angle of incidence. This plot appears only when the EMF is calculated. Also, notice that the EMF plot overlapping the indices profile is not in `log` but the as calculated.

