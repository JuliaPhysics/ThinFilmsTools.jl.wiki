This module contains a bunch of functions and recipes for convenience to plot results from both [TMMO1DIsotropic.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMO1DIsotropic.jl) and [ThreeOmegaMethod.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/ThreeOmegaMethod.jl). Thus, its usage is optional respect to [ThinFilmsTools.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl).

All the functions and recipes are based on [Plots.jl](https://github.com/JuliaPlots/Plots.jl) with the [PyPlot.jl](https://github.com/JuliaPy/PyPlot.jl) backend.

## Plotting options

### ThreeOmegaMethod

The results from `ThreeOmegaMethod` are quite simple and the recipe to plot them can be invoked as follow:

```julia
plotTOMplot, solution; s=(640,480))
gui()
```

where `solution` is a structure returned by `ThreeOmegaMethod`, and `s` is is an optional parameter for the size of the figure.

### TMMO1DIsotropic

The options to plot the results from `TMMO1DIsotropic` are more numerous given the amount of results obtained from running this method.

#### Plot spectra 1D for wavelengths

Plot the spectrum of reflectance, transmittance or/and absorbance as a function of the wavelength.

```julia
plot(TMMOplotSpectra1D(), λ, S; s=(640,480))
gui()
```

where `λ` is the wavelength range, and `S` is the array of spectra.

#### Plot spectra 1D for angles of incidence

Plot the spectrum of reflectance, transmittance or/and absorbance as a function of the angle of incidence.

```julia
plot(TMMOplotSpectraAngle1D(), θ, S, s=(640,480))
gui()
```

where `θ` is the array of angles of incidence, and `S` is the array of spectra.

#### Plot spectra 2D for wavelengths and angles of incidence

When you calculate the spectra for both parameters, you can use this recipe to plot the spectra (reflectance, transmittance and absorbance) for λ and θ.

```julia
plot(TMMOplotSpectra2D(), λ, θ, S; num_levels=80, s=(640,480))
gui()
```

where `num_levels` is an optional parameter for the number of levels in the contour plot.

