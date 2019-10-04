Now let's see another example of a DBR (same as [Example 5](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-5:-Multilayer-stack-(Distributed-Bragg-Reflector,-DBR)) in fact) when the properties change with the wavelength and the angle of incidence.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/braggStack_2D.jl).

### Load modules

```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
using ThinFilmsTools
```

### Define beam

```julia
λi = 200 # intial wavelength [nm]
λf = 5000 # final wavelength [nm]
λ = LinRange(λi, λf, λf-λi) # wavelength range [nm]
θi = 0
θf = 90
θ = LinRange(0, 90, θf-θi)
beam = PlaneWave(λ, θ)
```

### Build up the system

```julia
l0 = LayerTMMO1DIso(RIdb.air(beam.λ))
l1 = LayerTMMO1DIso(RIdb.dummy(beam.λ, 1.45, 0.); type=:OT, d=1/4.)
l2 = LayerTMMO1DIso(RIdb.dummy(beam.λ, 3.45, 0.); type=:OT, d=1/4.)
layers = [l0, l1, l2, l1, l2, l1, l2, l1, l2, l0]
```

### Reference wavelenth
```julia
λ0 = 700.
```

### Solve

```julia
sol = TMMO1DIsotropic(beam, layers; λ0=λ0, emfflag=true, h=10, pbgflag=true)
```

### Optional examples to plot results

We first plot the reflectance for p-TM and s-TE waves:

```julia
plot(TMMOplotSpectra2D(), sol.Beam.λ, sol.Beam.θ, sol.Spectra.Rp)
gui()
plot(TMMOplotSpectra2D(), sol.Beam.λ, sol.Beam.θ, sol.Spectra.Rs)
gui()
```

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/SpectraRef_p.png "Example 6: DBR 2, Spectra Rp")

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/SpectraRef_s.png "Example 6: DBR 2, Spectra Rs")

Now the EMF for both types of polarizations, for normal incidence and for 15°:

```julia
plot(TMMOplotEMF2D(),
     sol.Beam.λ, sol.Misc.ℓ, log10.(sol.Field.emfp[:,1,:]),
     title="Log EMF intesnsity, p-TM")
gui()

plot(TMMOplotEMF2D(),
     sol.Beam.λ, sol.Misc.ℓ, log10.(sol.Field.emfs[:,1,:]), 
     title="Log EMF intesnsity, s-TE")
gui()

aux1 = findmin(abs.(sol.Beam.θ .- 15.0))[2][1]
plot(TMMOplotEMF2D(), 
     sol.Beam.λ, sol.Misc.ℓ, log10.(sol.Field.emfp[:,aux1,:]), 
     title="Log EMF intesnsity, p-TM, θ = 15 [°]")
gui()

plot(TMMOplotEMF2D(), 
     sol.Beam.λ, sol.Misc.ℓ, log10.(sol.Field.emfs[:,aux1,:]), 
     title="Log EMF intesnsity, s-TE, θ = 15 [°]")
gui()
```

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/EMF_p.png "Example 6: DBR 2, EMF p-TM, normal incidence")

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/EMF_s.png "Example 6: DBR 2, EMF s-TE, normal incidence")

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/EMF_p_15.png "Example 6: DBR 2, EMF p-TM, 15")

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/EMF_s_15.png "Example 6: DBR 2, EMF s-TE, 15")

Plot the refractive index profile

```julia
plot(TMMOPlotNprofile(), sol; plotemf=true)
gui()
```

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/Nprofile.png "Example 6: DBR 2, Nprofile")

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/NprofileEMF.png "Example 6: DBR 2, NprofileEMF")


And at last the photonic dispersion:

```julia
plot(TMMOPlotDispersion2D(), sol.Bloch; wave=:p)
gui()

plot(TMMOPlotDispersion2D(), sol.Bloch; wave=:s)
gui()

plot(TMMOPlotDispersion2Dalt(), sol.Bloch)
gui()
```

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/Dispersion_2d.png "Example 6: DBR 2, Dispersion p")

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/Dispersion_2d_s.png "Example 6: DBR 2, Dispersion s")

![Example 6: DBR 2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/braggStack2D-jl/Dispersion_2d_alt.png "Example 6: DBR 2, Dispersion both")