

This function computes the solution space for a window range of two parameters, for instance, the optical thickness and porosity. It only works with two parameters and for a single layer between incident and emergent media. It is a brute force search over a window of parameters and it could be useful to give an idea of where the minimum could be.

It uses the `mean(abs2.(Xexp .- X))` as objective function, where `Xexp` and `X` are the experimental and modelled spectra.

## Usage

```julia
sol = SpaceSolution2D(specType, b, beam, Xexp, layers)
```

## Input arguments

### Type of spectrum to fit

`specType::FitProcedure`, defines the type of spectrum to fit, taking values `Reflectance()` or `Transmittance()`. This indicates as well the input spectrum to compare to.

### Boundaries of the parameters

This sets the window over which to explore the solution space using the `BoundariesFit` structure.

`b::BoundariesFit`: lower and upper boundaries for the two parameters to explore, for instance

```julia
b = BoundariesFit(x1i, x1f, x2i, x2f; Nx1=20, Nx2=20)
```

where `x1i` and `x1f` are the lower and upper boundaries of the first parameter, respectively, and `x2i` and `x2f` are the lower and upper boundaries of the second parameter, respectively. `Nx1` and `Nx2` indicate the number of points to search in the solution space for each parameter.

### LightSource type

`beam::PlaneWave` can be constructed using the PlaneWave subtype of LightSource. It usually wraps the wavelength range, the angles of incidence and the polarisation. The main difference from the way used in TMMO1DIsotropic.jl is that you have to define the optional parameter p for the polarisation, which defaults to 0.5. The reason is that the optimisation is carried out over a single modelled spectrum which is basically calculated as a polarisation averaged using p as weight. For more details see [PlaneWave](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/PlaneWave-structure) structure inside [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-Structures).

### Absolute experimental spectrum

`Xexp:Array{Float64,1}` is the targeted spectrum to fit. Every iteration will compare the theoretical spectrum built up with the index of refraction model and thickness to Xexp.

If you are fitting a `specType = Reflectance()` then the input Xexp should be a reflectance spectrum, and if it is `specType = Transmittance()`, then the input should be a transmittance spectrum.

This array has as many elements as `beam.λ`, i.e., the spectrum ranges the whole input wavelength.

### Information of the layers 

The `layers` parameter has the information of the layers involved in the thin-film system. It is columnwise array of three layers. For the SpaceSolution2D function, the system must be single layered only: `length(vec(layers)) = 3`. The `typeof` first and third are `LayerTMMO1DIso` while the `typeof` of the second layer is `ModelFit`.

The `ModelFit` structure will tell the function to fit the parameters of the model for the second layer and not the others.

### Output arguments

`sol::SpaceSolution2D` structure with the following fields:

* `solSpace`: matrix with objective function values for the whole space

* `objfunMin`: minimum value of the objective function found

* `optOD`: optimum value of optical thickness

* `optParams`: optimum value of the other parameter

* `optThickness`: optimum value of thickness

* `spectrumFit`: optimum spectrum obtained with the optimal parameters

* `spectrumExp`: experimental spectrum

* `x1`: whole range of the first parameter explored

* `x2`: whole range of the second parameter explored

* `beam`: information of the light used

