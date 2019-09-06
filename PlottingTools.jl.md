This module contains a bunch of functions and recipes for convenience to plot results from [TMMO1DIsotropic.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMO1DIsotropic.jl), [FitReflectance.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/FitReflectance.jl), [FitTransmittance.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/FitTransmittance.jl) and [ThreeOmegaMethod.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/ThreeOmegaMethod.jl).

All the functions and recipes are based on [Plots.jl](https://github.com/JuliaPlots/Plots.jl) with the [PyPlot.jl](https://github.com/JuliaPy/PyPlot.jl) backend. The reason for this ([at least for now](https://github.com/jheinen/GR.jl/issues/96)), is that it supports multiple window plotting.

This is an optional module that exports functions for convenience, otherwise, you can use your own.

## Plotting options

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

#### EMF plot for depth and wavelengths

Plot the electromagnetic field distribution (EMF) for depth and λ, at a given angle of incidence θ. In this case, you have to select yourself which angle of incidence you chose by passing the correct emf array:

```julia 
plot(TMMOplotEMF2D(), λ, ℓ, emf; num_levels=80, s=(640,480))
gui()
```

where `ℓ` is the depth of the multilayer that takes into account the `h` parameter, and `emf` is the selected field distribution to plot.

#### EMF plot for depth and angles of incidence

Plot the electromagnetic field distribution (EMF) for depth and θ, at a given λ. In this case, you have to select yourself which wavelength you chose by passing the correct emf array:

```julia 
plot(TMMOplotEMF2D(), θ, ℓ, emf; num_levels=80, s=(640,480))
gui()
```

#### Refractive indices profile

Plot the indices of refraction at certain wavelength (default to λ0) and angle of incidence (default to θ[1]) of a multilayer structure computed from `TMMO1DIsotropic`.

```julia
TMMOplotNprofile(solution;
                 wave=:b, λ=solution.Beam.λ0, θ=solution.Beam.θ[1],
                 s=(640,480))
```

If the EMF was also calculated, `emfflag=true`, then a second plot shows the EMF overlapping the profile of indices of refraction across the multilayer. This is useful to see the field distribution inside the structure. Here, you can pass the optional parameter `wave=:p` for p/TM-wave, or `wave=:s` for the s/TE-wave of the EMF to overlap. By default `wave=:b`, plots both types of polarisation.

#### Photonic dispersion

Plots the photonic dispersion of a binary perfect photonic crystal, using the indices of refraction and the thicknesses of the two different layers of the structure.

```julia
TMMOplotdispersion(solution; s=(640,480))
```

This plot also draw the light line and the range to midrange ratio as described [here](https://science.sciencemag.org/content/282/5394/1679).

### FitReflectance and FitTransmittance

The results from any of these fitting procedures can be plotted using the following recipe:

```julia
plot(SpectraComparisonPlot(), solution.beam.λ, solution.Rexp, solution.Rmodel)
gui()
```

### ThreeOmegaMethod

The results from `ThreeOmegaMethod` are quite simple and the recipe to plot them can be invoked as follow:

```julia
plotTOMplot, solution; s=(640,480))
gui()
```

where `solution` is a structure returned by `ThreeOmegaMethod`, and `s` is is an optional parameter for the size of the figure.
