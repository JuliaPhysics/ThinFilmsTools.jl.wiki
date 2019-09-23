This module contains different functions to be used in the fitting procedure and others. The fitting procedure fits a reflection or transmission spectrum of a thin film system using the [Optim.jl](https://julianlsolvers.github.io/Optim.jl/stable/) package.

The theory behind it is the same as the one developed for [TMMO1DIsotropic.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMO1DIsotropic.jl), as it uses the same functions. The idea of the package is to help with the construction of the system of interest and perform the optimisation of the thickness and the parameters of the index of refraction model. The models used here available within the [RefractiveIndicesModels.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesModels.jl) module.

## Main structures

The structures used here are very much the same as those in the TMMO1DIsotropic.jl to construct the system and are described in [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-Structures).

## Examples

Examples are posted in the following pages, and the full code for them can be obtained from [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/tree/master/examples).


