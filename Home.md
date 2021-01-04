Welcome to the [ThinFilmsTools.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl) wiki!

The package provides tools for the design and characterisation of thin films written in Julia. Check [Julia language](https://julialang.org/) for how to install and setup the environment.

So far, it includes options for thin-film systems to study optics using a matrix method and thermal properties through the 3-omega technique. The systems could be made by single layers or stacked multilayers (photonic crystals).

## Installation

This package is not yet registered. It can be installed in Julia with the following ([see further](https://docs.julialang.org/en/v1/stdlib/Pkg/index.html#Adding-unregistered-packages-1)):
```julia
julia> ]
pkg> add https://github.com/lnacquaroli/ThinFilmsTools.jl
```

ThinFilmsTools.jl is compatible with Julia version 1.1 or later.

## ThinFilmsTools.jl

The package includes modules for the calculation of parameters of thin films: [tmm_optics](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMOptics) (replacing [TMMOptics.jl](https://github.com/lnacquaroli/TMMOptics.jl)) for the simulation of optical properties of thin films, [fit_tmm_optics](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/FitTMMOptics) to fit thin films spectrum and [three_omega](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/ThreeOmega) to model the thermal properties of thin films based on the 3ω method.

The package also contains a number of indices of refraction for different materials in a database [RefractiveIndicesDB.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesDB.jl) ready to use.

For the simulation of the index of refraction mixtures, there is also available a database [RefractiveIndicesModels.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesModels.jl) that contains several mixing rules for this.

The [fit_curve_model](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/FitCurveModel) allows fitting the spectral line shapes of different processes using a simple function. It supports three models for an arbitrary number of peaks: Gaussian, Lorentzian, and Voigtian.

A bunch of functions and recipes are included ([PlottingTools.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/PlottingTools.jl)) for convenience to plot results from `fit_tmm_optics`, `tmm_optics` and `three_omega`.

Examples are added inside each of the main functions to describe their functionality.

### Dependencies

ThinFilmsTools.jl depends on the following (non-in-Base) packages:

 * [RecipesBase.jl](https://github.com/JuliaPlots/RecipesBase.jl)
 * [Plots.jl](https://github.com/JuliaPlots/Plots.jl) - This is not a direct dependency, but if you plan to use the recipes from PlottingTools.jl you will have to install Plots.jl as well.
   * Plots.jl needs a backend to work, usually [GR.jl](https://github.com/jheinen/GR.jl) or [PyPlot.jl](https://github.com/JuliaPy/PyPlot.jl) work just fine.
 * [LaTeXStrings.jl](https://github.com/stevengj/LaTeXStrings.jl)
 * [Optim.jl](https://github.com/JuliaNLSolvers/Optim.jl/)
 * [BlackBoxOptim.jl](https://github.com/robertfeldt/BlackBoxOptim.jl)
 * [QuadGK.jl](https://github.com/JuliaMath/QuadGK.jl)
 * [Interpolations.jl](https://github.com/JuliaMath/Interpolations.jl)
 * [Polynomials.jl](https://github.com/JuliaMath/Polynomials.jl)

## Interesting projects I found on github

 * [ChemometricsTools.jl](https://github.com/caseykneale/ChemometricsTools.jl)
 * [GPlot.jl](https://github.com/tlienart/GPlot.jl)
 * [ABCDBeamTrace.jl](https://github.com/ngedwin98/ABCDBeamTrace.jl)
 * [Spectra.jl](https://github.com/charlesll/Spectra.jl)