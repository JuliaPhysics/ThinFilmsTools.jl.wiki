This function is used in the fitting procedure, to fit a reflection or transmission spectrum of a thin-film system using the [Optim.jl](https://julianlsolvers.github.io/Optim.jl/stable/) and the [BlackBoxOptim.jl](https://github.com/robertfeldt/BlackBoxOptim.jl) packages. The idea is to fit an input spectrum (usually an experimental spectrum) to a theoretical one based on an index of refraction model.

The theory behind it is the same as the one developed for [TMMOptics](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMOptics), as it uses the same functions. The idea of the package is to help with the construction of the system of interest and perform the optimisation of the thickness and the parameters of the index of refraction model. The models used here available within the [RefractiveIndicesModels.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesModels.jl) module.

By default uses the `mean(abs2.(Xexp .- X)./σ)` as the objective function, where `Xexp` and `X` are the experimental and modelled spectra, and `σ` is the standard deviation of the spectrum for each wavelength. Other metric options are available as well.

[BlackBoxOptim.jl](https://github.com/robertfeldt/BlackBoxOptim.jl) is a global optimization package and all the algorithms are supported and the options can be passed as well. This option is actually faster when exploring data you don not know a priori. It does not use any gradient information.

From [Optim.jl](https://julianlsolvers.github.io/Optim.jl/stable/), the `SAMIN()` (default), `LBFGS()`, `NewtonTrustRegion()` and `NelderMead()` are the supported. The `LBFGS()` and `NewtonTrustRegion()` require the jacobian (gradient) and hessian to perform the optimisation, but the procedure run using the auto-differentiation from Optim.jl. This makes the optimisation computation heavier, but for two or three parameters, `LBFGS()` and `NewtonTrustRegion()` work well. Otherwise, the `SAMIN()` is the way to go as it supports boundaries to the parameters. If one knows well the system to fit and what the parameters look like, then you can try the `LBFGS()` right away. However, if one is lost about the values of the parameters, the best choice is the `SAMIN()` (and patience). For convergence speed on `SAMIN()` one can play with the algorithm's options. Another way to get into the rough idea of the parameters to fit is by performing simulations with the `TMMOptics` function setting up the system to fit, and changing the parameters manually with some insight from other materials.

**Note**: When using an effective medium approximation to fit a layer keep in mind that only two components can build up that layer, i.e., only two indices of refraction can be set per layer. This is not a restriction from the models (except for the Bruggeman and Monecke) since they accept multi-component input, but of the design.

## Main structures

The structures used here are very much the same as those in the `TMMOptics` to construct the system and are described in [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-Structures).

## Examples

Examples are posted in the following pages, and the full code for them can be obtained from [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/tree/master/examples).

  * [Example: Fit single layer reflectance spectrum](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-single-layer-reflectance)
  * [Example: Fit single layer reflectance spectrum with SolutionSpaceEMA](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-single-layer-reflectance-spectrum-with-SolutionSpaceEMA)
  * [Example: Fit two layers reflectance spectrum (demo)](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-two-layers-reflectance-spectrum-(demo))
  * [Example: Fit single layer transmittance spectrum](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-single-layer-transmittance-spectrum)
  * [Example: Fit Photonic-Crystal (DBR) reflectance spectrum](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-Photonic-Crystal-(DBR)-reflectance-spectrum)
  * [Example: Fit Fabry-Perot (microcavity) reflectance spectrum](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-Fabry-Perot-(microcavity)-reflectance-spectrum)
(https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-single-layer-transmittance-spectrum-(2))
 * [Example: Fit two layers with separating layer in between (demo)](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-two-layers-with-separating-layer-in-between-(demo))
 * [Example: Fit single layer ellipsometry 1](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-single-layer-ellipsometry-1)
 * [Example: Fit single layer transmittance spectrum with BlackBoxOptim](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example:-Fit-single-layer-transmittance-spectrum-with-BlackBoxOptim)

## Usage and description

The typical calling structure is as follow (check out the examples as well):

```julia
solution = FitTMMOptics(
               specType,
               seed,
               beam,
               layers;
               order=1:length(layers),
               σ=ones.(length(beam.λ)),
               options=Optim.Options(),
               alg=SAMIN(),
               lb=0.5.*xinit,
               ub=1.5.*xinit,
               alpha=false,
               oftype=MeanAbs(),
               SearchRange=(-1.0, 1.0),
               NumDimensions=2,
               FitnessScheme=ScalarFitnessScheme{true}(),
               PopulationSize=50,
               MaxTime=0.0,
               Method=:adaptive_de_rand_1_bin_radiuslimited,
               MaxNumStepsWithoutFuncEvals=100,
               RngSeed=1234,
               MaxFuncEvals=0,
               SaveTrace=false,
               SaveFitnessTraceToCsv=false,
               CallbackInterval=-1.0,
               TargetFitness=nothing,
               TraceMode=:compact,
               MinDeltaFitnessTolerance=1.0e-50,
               FitnessTolerance=1.0e-8,
               TraceInterval=0.5,
               MaxStepsWithoutProgress=10000,
               MaxSteps=10000,
               SaveParameters=false,
               SearchSpace=false,
               NumRepetitions=1,
               RandomizeRngSeed=true,
)
```

where `FitTMMOptics` is the main function to fit the optical constants.

## Input arguments

### Type of spectrum to fit

`specType::FitProcedure`, defines the type of spectrum to fit, taking values `Reflectance(Xexp)`, `Transmittance(Xexp)` or `Ellipsometry(Xexp)`. This indicates as well the input spectrum to compare to. All of these options are subtypes of `FitProcedure` and accept the experimental spectrum `Xexp` in one column for the `Reflectance(Xexp)` and `Transmittance(Xexp)` cases, and a two columns array for the `Ellipsometry(Xexp)` parameters: `Xexp = [Ψ Δ]`.

Notice that for the `Ellipsometry([Ψ Δ])` option, the inputs are the `Ψ` and `Δ` parameters in degrees. However, the module will first transform them into the ratio `ρ = tan(Ψ)*exp(im*Δ)`, and then optimise the real and imaginary part of this ratio, as suggested in many textbooks (see, for instance, Handbook of ellipsometry, Tompkins and Irene 2005). This is done in order to avoid complications with the spectra given in degrees from many ellipsometers.

**Xexp array has as many elements as `beam.λ`, i.e., the spectrum ranges the whole input wavelength**.

### Initial parameters

To optimise the parameters, you need to input and initial estimation of them. This is not a minor matter, as it is always better to know your system before performing the optimisation and input the best initial guess as possible. This indeed will help to a faster optimisation process and also to a better physical meaning of the parameters. You can always try to simulate your system first with [TMMOptics](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMOptics) have an idea of where you are standing. 

The `seed::Array{Array{Float64,1},1}` is constructed in a special way to cope with the quirks of the package. For instance, for a single layer on a substrate, we could do:

```julia
seed = [[3300, 0.85]]
```

where the first elements of `seed[1]` are the parameters of the first layer and the second, `seed[2]` of the second and so on. This way, you can have different parameters for different models in the layer of interest. Again, the initial guess for the thickness is in the first element of each layer, `300.0` and `250.0`.

You need to put as many elements in `seed` as `ModelFit` layers are defined. Also, the order matters, so if you defined two `ModelFit` layers. The reason for wrapping into a double array is because allows organised when you have more layers to fit and also to tell the module how many layers will be fitted. Consider a two-layer system:
```julia
layers = [
    LayerTMMO(incident),
    ModelFit(:looyenga; N=(n1, n2)),
    ModelFit(:sellmeier),
    LayerTMMO(emergent),
]
```

the seed should be
```julia
seed = [
   [300.0, 0.7],
   vcat(250.0, [1.0, 0.23, 1.0, 6e-3, 2e-2, 1e-2]),
]
```

**Notice that the thickness is always defined first**.

The parameters required by each model built inside the package are described in the [RefractiveIndicesModels.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesModels.jl) module.

### LightSource type

`beam::PlaneWave` can be constructed using the PlaneWave subtype of LightSource. It usually wraps the wavelength range, the angles of incidence and the polarisation. The main difference from the way used in [TMMOptics.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/TMMOptics.jl) is that you have to define the optional parameter `p` for the polarisation, which defaults to `0.5`. The reason is that the optimisation is carried out over a single modelled spectrum which is basically calculated as a polarisation averaged using `p` as weight. For more details see [PlaneWave](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/PlaneWave-structure) structure inside [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-structures).

For example:

```julia
λ = 200:1000
θ = [0.] # normal incidence
pol = 1.0 # p/TM spectrum
beam = PlaneWave(λ, θ; p=pol)
```

### Information of the layers

The `layers::Array{Any,1}` parameter has the information of the layers involved in the thin-film system. It is column-wise array mixing `LayerTMMO` and `ModelFit` structures. Since the modelling is carried out for semi-infinite media, the first (incident) and last (emergent) layers are built with `LayerTMMO`.

The `ModelFit` structure will tell the function to fit the parameters of the model. You can have different `ModelFit` layers indicating the index of refraction model to use in each one. **By default the thickness of each layer is fitted**.

When you have multiple `ModelFit` you have to order them as they appear in your structure. The system is built considering the first (incident) medium that light hits and the last one the substrate. Check the examples for more details on how to build this and the information of the `LayerTMMO` and `ModelFit` structures in [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-Structures).

## Optional arguments

### Standard deviation of the spectrum

`σ::Array{Float64,1}` contains the standard deviation of the spectrum for each wavelength. This is used in the objective function. It uses the `mean(abs2.(Xexp .- X)./σ)` as an objective function, where `Xexp` and `X` are the experimental and modelled spectra. It defaults to a vector of ones when nothing is input.

### Optim.jl options

The `options = Optim.Options()` are used to tweak the optimisation process using Optim.jl. By default uses the Optim.jl default. You can pass whatever parameters are accepted within the algorithms used for the optimisation, for instance,

```julia
options = Optim.Options(
     g_abstol=1e-8, g_reltol=1e-8, iterations=10^5, show_trace=true, store_trace=true,
);
```

Check [here](https://julianlsolvers.github.io/Optim.jl/stable/#user/config/) for more information.

### Optimisation algorithm

`alg` contains the optimisation algorithm as defined by Optim.jl. By default uses `alg = SAMIN()`, which is the simulated annealing algorithm with bounds. More information [here](https://julianlsolvers.github.io/Optim.jl/stable/#algo/samin/). The other optimisation algorithms supported by the fitting procedure are the `NelderMead()` and `LBFGS()`, also available in Optim.jl. More information [here](https://julianlsolvers.github.io/Optim.jl/stable/). Every specific option as defined in Optim.jl for the chosen algorithm can be passed as well. For example, `alg = SAMIN(rt = 0.1)`.

If you want to use the [BlackBoxOptim.jl](https://github.com/robertfeldt/BlackBoxOptim.jl) package, then you can define `alg = :BBO` and set the desired method inside the options.

### Boundaries of parameters

`lb::Array{Array{Float64,1},1}` and `ub::Array{Array{Float64,1},1}` are the boundaries for the parameters defined in the `seed`. The boundaries have the same structure as `seed`, and default to `lb = 0.5.*seed` and `ub = 1.5.*seed`, i.e. taking a 50% lower and upper values of the `seed`.

### Order of the layer structure

The structure of the thin-film system can be set when for instance you want to fit a multilayer, using two or three layers only. For instance, if you want to fit a DBR or Bragg reflector, you can construct your layers like
```julia
layers = [
    LayerTMMO(incident), #1
    ModelFit(:looyenga; N=(incident, emergent)), #2
    ModelFit(:looyenga; N=(incident, emergent)), #3
    LayerTMMO(emergent), #4
]
```

The numbers commented on each line are the indices used to define the order in which you want them to appear:
```julia
order = [1 # incident medium
         repeat([2, 3], 9) # DBR
         4 # substrate
]
```

In this case, we construct the DBR using a period of 9 with the second and third layers. This way, you can pass this into the main function, and the thin-film system to fit will be that in order using the layers defined above.

### Monotonic decrease of thickness

For a multilayer case depending on your fabrication process (particularly, top-bottom) it can be considered that the thickness of each layer decreases as the thin-film grows into the substrate. This can be taken into account by setting `alpha=true`. Also, you need to add the initial guess for this parameter at the end of the `seed` input. For instance, if you want to fit the thicknesses and porosity of a binary Bragg reflector, you can set `alpha=true` and the `seed` as:
```julia
seed = [
   [300.0, 0.8], # layer 1 of the DBR
   [50.0, 0.5], # layer 2 of the DBR
   [0.95], # alpha
]
```

By default, `alpha=false`.

### Metric of the objective function

You can set the metric to consider in the objective function to optimise the spectrum. By default, `oftype=MeanAbs()`, but it can also be set to `SumAbs()` and `SumMeanAbs()`. Consider the modelled spectrum `X` and the experimental spectrum `Xexp`:
```julia
_absq = abs2.(X .- Xexp)./σ
_mse = mean(_absq, dims=1)
_sse = sum(_absq, dims=1)
```

Then the metrics are calculated as:
```julia
MeanAbs() -> mean(_absq)
SumAbs() -> sum(_absq)
SumMeanAbs() -> sum(_mse + _sse)/size(Xexp, 1) -> approximated to χ²
```

### BlackBoxOptim options

`optbbo` contains the options declared for the optimisation with the BlackBoxOptim algorithms. The options that are available are as follow:

```julia
optbbo = (
    SearchRange=(-1.0, 1.0),
    NumDimensions=2,
    FitnessScheme=ScalarFitnessScheme{true}(),
    PopulationSize=50,
    MaxTime=0.0,
    Method=:adaptive_de_rand_1_bin_radiuslimited,
    MaxNumStepsWithoutFuncEvals=100,
    RngSeed=1234,
    MaxFuncEvals=0,
    SaveTrace=false,
    SaveFitnessTraceToCsv=false,
    CallbackInterval=-1.0,
    TargetFitness=nothing,
    TraceMode=:compact,
    MinDeltaFitnessTolerance=1.0e-50,
    FitnessTolerance=1.0e-8,
    TraceInterval=0.5,
    MaxStepsWithoutProgress=10000,
    MaxSteps=10000,
    SaveParameters=false,
    SearchSpace=false,
    NumRepetitions=1,
    RandomizeRngSeed=true,
)
```

For more information about them check the [BlackBoxOptim.jl](https://github.com/robertfeldt/BlackBoxOptim.jl) site and the `BlackBoxOptim.DefaultParameters`.

## Output argument

The `solution` is a NamedTuple structure with the following fields:

 * `OptimSolverInfo`: Status info from the Optim solver

 * `spectrumFit`: Spectrum obtained with the model and the optimal parameters

 * `spectrumExp`: Input experimental spectrum

 * `optParams`: Array of arrays with optimal parameters

 * `objfunMin`: Optimum value of objective function MSE

 * `Beam`: Structure of the light used

 * `fitOptions`: NamedTuple with information about the fitting procedure
