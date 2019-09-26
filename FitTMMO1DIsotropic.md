This function is used in the fitting procedure and others. The fitting procedure fits a reflection or transmission spectrum of a thin film system using the [Optim.jl](https://julianlsolvers.github.io/Optim.jl/stable/) package. The idea is to fit an input spectrum (usually an experimental spectrum) to a theoretical one based on an index of refraction model.

The theory behind it is the same as the one developed for [TMMO1DIsotropic](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMO1DIsotropic), as it uses the same functions. The idea of the package is to help with the construction of the system of interest and perform the optimisation of the thickness and the parameters of the index of refraction model. The models used here available within the [RefractiveIndicesModels.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesModels.jl) module.

It uses the `mean(abs2.(Xexp .- X)./σ)` as the objective function, where `Xexp` and `X` are the experimental and modelled spectra, and `σ` is the standard deviation of the spectrum for each wavelength.

So far, the `SAMIN()` (default) and `NelderMead()` gradient-free are the supported algorithms from [Optim.jl](https://julianlsolvers.github.io/Optim.jl/stable/).

## Main structures

The structures used here are very much the same as those in the TMMO1DIsotropic.jl to construct the system and are described in [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-Structures).

## Examples

Examples are posted in the following pages, and the full code for them can be obtained from [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/tree/master/examples).

  * [Example 1: Fit single layer reflectance spectrum](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-1:-Fit-single-layer-reflectance)
  * [Example 2: Fit single layer reflectance spectrum with SolutionSpaceEMA](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-2:-Fit-single-layer-reflectance-spectrum-with-SolutionSpaceEMA)
  * [Example 3: Fit two layers reflectance spectrum (demo)](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-3:-Fit-two-layers-reflectance-spectrum-(demo))
  * [Example 4: Fit single layer transmittance spectrum](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-4:-Fit-single-layer-transmittance-spectrum)
  * [Example 5: Fit Photonic-Crystal (DBR) reflectance spectrum](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-5:-Fit-Photonic-Crystal-(DBR)-reflectance-spectrum)
  * [Example 6: Fit Fabry-Perot (microcavity) reflectance spectrum](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-6:-Fit-Fabry-Perot-(microcavity)-reflectance-spectrum)

## Usage and description

The typical calling structure is as follow (check out the examples as well):

```julia
solution = FitTMMO1DIsotropic(specType, seed, beam, Xexp, layers;
                              σ=ones.(length(beam.λ)),
                              options=Optim.Options(),
                              alg=SAMIN(),
                              lb=0.5.*xinit,
                              ub=1.5.*xinit,
                              arrange=Generic(),
                              L=[1],
                              Ld=[1])
```

where `FitTMMO1DIsotropic` is the main function to fit the optical constants.

## Input arguments

### Type of spectrum to fit

`specType::FitProcedure`, defines the type of spectrum to fit, taking values `Reflectance()` or `Transmittance()`. This indicates as well the input spectrum to compare to.

### Initial parameters

To optimise the parameters, you need to input and initial estimation of them. This is not a minor matter, as it is always better to know your system before performing the optimisation and input the best initial guess as possible. This indeed will help to a faster optimisation process and also to a better physical meaning of the parameters. You can always try to simulate your system first with [TMMO1DIsotropic](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMO1DIsotropic) have an idea of where you are standing at. 

The `seed::Array{Array{Float64,1},1}` is constructed in a special way to cope with the quirks of the package. For instance, for a single layer on a substrate, we could do:

```julia
seed = [[3300, 0.85]]
```

where the `3300` is the thickness in nanometers and `0.85` is the porosity for some effective medium approximation model.

**Notice that the thickness is always defined first**.

The reason for wrapping into a double array is because is more organised when you have more layers to fit and also to tell the module how many layers will be fitted. Consider a two-layer system:

```julia
seed = [[300.0, 0.7],
        vcat(250.0, [1.0, 0.23, 1.0, 6e-3, 2e-2, 1e-2])]
```

where the first elements of `seed[1]` are the parameters of the first layer and the second, `seed[2]` of the second and so on. This way, you can have different parameters for different models in the layer of interest. Again, the initial guess for the thickness is in the first element of each layer, `300.0` and `250.0`.

### LightSource type

`beam::PlaneWave` can be constructed using the PlaneWave subtype of LightSource. It usually wraps the wavelength range, the angles of incidence and the polarisation. The main difference from the way used in [TMMO1DIsotropic.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMO1DIsotropic.jl) is that you have to define the optional parameter `p` for the polarisation, which defaults to `0.5`. The reason is that the optimisation is carried out over a single modelled spectrum which is basically calculated as a polarisation averaged using `p` as weight. For more details see [PlaneWave](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/PlaneWave-structure) structure inside [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-structures).

For example:

```julia
λ = 200:1000
θ = [0.] # normal incidence
pol = 1.0 # p/TM spectrum
beam = PlaneWave(λ, θ; p=pol)
```

### Absolute experimental spectrum (target)

`Xexp::Array{Float64,1}`, is the targeted spectrum to fit. Every iteration will compare the theoretical spectrum built up with the index of refraction model and thickness to `Xexp`.

If you are fitting a `specType = Reflectance()` then the input `Xexp` should be a reflectance spectrum, and if it is `specType = Transmittance()`, then the input should be a transmittance spectrum.

This array has as many elements as `beam.λ`, i.e., the spectrum ranges the whole input wavelength.

### Information of the layers

The `layers::Array{Any,1}` parameter has the information of the layers involved in the thin-film system. It is columnwise array mixing `LayerTMMO1DIso` and `ModelFit` structures. Since the modelling is carried out for semi-infinite media, the first (incident) and last (emergent) layers are built with `LayerTMMO1DIso`.

The ModelFit structure will tell the function to fit the parameters of the model. You can have different `ModelFit` layers indicating the index of refraction model to use in each one. **By default the thickness of each layer is fitted**.

## Optional arguments

### Standard deviation of the spectrum

`σ::Array{Float64,1}` contains the standard deviation of the spectrum for each wavelength. This is used in the objective function. It uses the `mean(abs2.(Xexp .- X)./σ)` as objective function, where `Xexp` and `X` are the experimental and modelled spectra. It defaults to a vector of ones when nothing is input.

### Optim.jl options

The `options = Optim.Options()` are used to tweak the optimisation process using Optim.jl. By default uses the Optim.jl default. You can pass whatever parameters are accepted within the algorithms used for the optimisation, for instance,

```julia
options = Optim.Options(g_abstol=1e-8, g_reltol=1e-8, iterations=10^5,
                        show_trace=true, store_trace=true);
```

Check [here](https://julianlsolvers.github.io/Optim.jl/stable/#user/config/) for more information.

### Optimisation algorithm

Since the optimisation of the thin film systems is different each time and for each system, using a gradient algorithm is more complicated to use. You can use the gradient using the numerical differentiation by it will take a long time. Another option is to calculate the gradient using [Zygote.jl](https://github.com/FluxML/Zygote.jl), but for now we will stick to gradient-free options.

`alg` contains the optimisation algorithm as defined by Optim.jl. By default uses `alg = SAMIN()`, which is the simulated annealing algorithm with bounds. More information (here)[https://julianlsolvers.github.io/Optim.jl/stable/#algo/samin/]. The other optimsation algorithm supported by the fitting procedure is the `alg = NelderMead()`, also avaible in Optim.jl. More information [here](https://julianlsolvers.github.io/Optim.jl/stable/#algo/nelder_mead/).

Every specific option as defined in Optim.jl for the chosen algorithm can be passed as well. For example, `alg = SAMIN(rt = 0.1)`.

### Boundaries of parameters

`lb::Array{Array{Float64,1},1}` and `ub::Array{Array{Float64,1},1}` are the boundaries for the parameters defined in the `seed`. The boundaries have the same structure as `seed`, and default to `lb = 0.5.*seed` and `ub = 1.5.*seed`, i.e. taking a 50% lower and upper values of the `seed`.

### Type of fitting

`arrange::FitProcedure` sets the type of fitting procedure. Usually, the parameters of the layers to fit are defined with the `ModelFit` structure inside the `layers`, with `arrange = Generic()` as default. This way the package fits those layers with `ModelFit` type.

The reason for `arrange` to exists lies in two other custom options to fit a thin film structure: Distributed Bragg Reflectors, with `arrange = DBR()` and Fabry-Perot (microcavities), with `arrange = MC1d()`. For these two options, the module allows creating, using only two `ModelFit` layers, a multilayer binary system (with two indices of refraction) with DBR or MC configuration. Check the examples for more details on how to do this. The MC configuration only works with a single defect splitting the whole DBR into two.

There are two more options when fitting a DBR or a FP microcavity, that allows the thickness to slightly decrease over the entire multilayer structure. Sometimes, the fabrication processes, especially, the top-down ones, tend to produce thineer layers as one digs deep enough into the substrate or bulk material. This way, the thickness of each layer as you go inside the substrate usually decreases. There is an extra option to fit a parameter `α` that will squeeze the thicknesses of each layer with a linear decay. When using this option, you need to specify either `arrange = DBRAlpha()` or `arrange = MC1dAlpha()`. If you use any of this, you need to provide a `seed` with another element, that will be the `α`. Check the example [Photonic crystal Alpha](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Photonic-crystal-Alpha) and [Fabry-Perot Microcavity Alpha](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Microcavity-Alpha) to see how it works.

### Periods of the multilayer configuration

The `arrange` parameter serves to tell the program which type of multilayer configuration you want to fit. The are two options as mentioned above, that basically alternates two different indices of refraction to form a DBR or a FP microcavity.

When `arrange = DBR()` or `DBRAlpha()` you need to set the period of the photonic crystal, i.e., how many times the two indices of refraction repeats throughout the structure. This is done by setting the optional argument `L`. If the photonic crystal is composed by repeating 5 times the two indices, then `L = [5]`. You need to wrapped it as an array.

The same thing works when seeting `arrange = MC1d()` or `MC1dAlpha()`. Here, bsesides the `L` parameter, you need to set the size of the defect, i.e., the number of times the layer that separates the DBR is repeated. This is done by setting the optional argument `Ld`. For instance, if you have a Fabry-Perot microcavity, which alternates 10 times the two layers, and they are split with a layer with a defect of size 5, then you set: `L = [10], Ld = [5]`.

Remember that you do not count the incident and emergent media.

## Output argument

The `solution` has a structure with the following fields:

 * `OptimSolverInfo`: Status info from the Optim solver

 * `spectrumFit`: Spectrum obtained with the model and the optimal parameters

 * `spectrumExp`: Input experimental spectrum

 * `optParams`: Array of arrays with optimal parameters

 * `objfunMin`: Optimum value of objective function MSE

 * `beam`: Structure of the light used

 * `fitOptions`: NamedTuple with information about the fitting procedure
