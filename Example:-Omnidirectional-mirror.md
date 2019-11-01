We explore a design of multilayer stack that permits omnidirectional reflectivity for all polarisations of incident light over a wide selectable range of frequencies was used in fabricating an all-dielectric omnidirectional reflector. This example was taken from [Science 282, 1679 (1998)](https://science.sciencemag.org/content/282/5394/1679).

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/omnidirectionalReflector.jl).

### Load modules

```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
using ThinFilmsTools
```

We define a function for the index of refraction of the substrate, taking the data from [here](https://refractiveindex.info/?shelf=main&book=NaCl&page=Li). It may differ from that of the article.

```julia
function nacl(x::Float64)
    x /= 1000.0
    n = sqrt(complex(1.0 + 0.00055+0.19800/(1.0 - (0.050/x)^2) + 0.48398/(1.0 - (0.100/x)^2) + 0.38696/(1.0 - (0.128/x)^2) + 0.25998/(1.0 - (0.158/x)^2) + 0.08796/(1.0 - (40.50/x)^2) + 3.17064/(1.0 - (60.98/x)^2) + 0.30038/(1.0 - (120.34/x)^2)))
    return n
end
```

### Define beam
```julia
λi = 4900 # intial wavelength [nm]
λf = 25000 # final wavelength [nm]
λ = LinRange(λi, λf, 2000) # wavelength range [nm]
θi = 0
θf = 80
θ = LinRange(θi, θf, θf-θi+1) # angle of incidence [degrees]
beam = PlaneWave(λ, θ)
```

### Build up layers
```julia
l0 = LayerTMMO1DIso(RIdb.air(beam.λ))
l1 = LayerTMMO1DIso(RIdb.dummy(beam.λ, 4.6, 0.); d=800.)
l2 = LayerTMMO1DIso(RIdb.dummy(beam.λ, 1.6, 0.); d=1650.)
l3 = LayerTMMO1DIso(nacl.(beam.λ)) # Notice the "." in nacl to use the array input
layers = [l0, l1, l2, l1, l2, l1, l2, l1, l2, l1, l3]
```

### Reference wavelength

```julia
λ0 = 12000.
```

### Solve

```julia
sol = TMMO1DIsotropic(beam, layers; λ0=λ0, pbgflag=true)
```

### Optional examples to plot results

Let's first plot the spectra for 0, 45 and 80 degrees:

```julia
t45 = findmin(abs.(sol.Beam.θ .- 45.0))[2][1]
t80 = findmin(abs.(sol.Beam.θ .- 80.0))[2][1]

p1 = plot(TMMOplotSpectra1D(),
          sol.Beam.λ, [sol.Spectra.Rp[:,1,:], sol.Spectra.Rs[:,1,:]],
          label=["p-wave" "s-wave"], yaxis=("Reflectance", (0., 1.)),
          xlims=(sol.Beam.λ[1], sol.Beam.λ[end]),
          title=(L"$\theta$ = 0 [$\degree$]"));
p2 = plot(TMMOplotSpectra1D(),
          sol.Beam.λ, [sol.Spectra.Rp[:,t45,:], sol.Spectra.Rs[:,t45,:]],
          label=["p-wave" "s-wave"], yaxis=("Reflectance", (0., 1.)),
          xlims=(sol.Beam.λ[1], sol.Beam.λ[end]),
          title=(L"$\theta$ = 45 [$\degree$]"));
p3 = plot(TMMOplotSpectra1D(),
          sol.Beam.λ, [sol.Spectra.Rp[:,t80,:], sol.Spectra.Rs[:,t80,:]],
          label=["p-wave" "s-wave"], yaxis=("Reflectance", (0., 1.)),
          xlims=(sol.Beam.λ[1], sol.Beam.λ[end]),
          title=(L"$\theta$ = 80 [$\degree$]"));
plot(p1, p2, p3, layout=(3,1))
gui()
```

![Example 7: OM](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/omnidirectionalMirror-jl/Spectra.png "Example 7: OM, Spectra")

And now let's plot the reflectance for both polarization on the entire range of angles:

```julia
plot(TMMOplotSpectra2D(),
     sol.Beam.λ, sol.Beam.θ, sol.Spectra.Rp,
     title=("p-wave Reflectance"))
gui()
plot(TMMOplotSpectra2D(),
     sol.Beam.λ, sol.Beam.θ, sol.Spectra.Rs,
     title=("s-wave Reflectance"))
gui()
```

![Example 7: OM](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/omnidirectionalMirror-jl/RefSpectra_p.png "Example 7: OM, Rp")

![Example 7: OM](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/omnidirectionalMirror-jl/RefSpectra_s.png "Example 7: OM, Rs")


The refractive index profile

```julia
plot(TMMOplotNprofile(), sol)
gui()
```

![Example 7: OM](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/omnidirectionalMirror-jl/Nprofile.png "Example 7: OM, Nprofile")

And the photonic dispersion

```julia
plot(TMMOPlotDispersion2Dalt(), sol.Bloch)
gui()
```

![Example 7: OM](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/omnidirectionalMirror-jl/Dispersion2d_alt.png "Example 7: OM, Dispersion")