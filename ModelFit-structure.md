`ModelFit` is a `FitSpectrum` subtype constructor to be used in conjunction with `LayerTMMO1DIso` when building your system for the fitting procedure, either with [FitReflectance.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/FitReflectance.jl) or [FitTransmittance.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/FitTransmittance.jl).

To call this subtype we can type, for instance

```julia
n1 = RIdb.air(beam.λ)
n2 = RIdb.silicon(beam.λ)
model1 = :looyengaspheresbin
ModelFit(model1; N=(n1, n2))
```

```julia
model2 = :sellmeier
ModelFit(model2)
```

## Input arguments

The required input argument is the model, which is set as `Symbol`.

In the first case above, we defined a `model1 = :looyengaspheresbin` which is the Looyenga-Laundau-Lifshitz effective medium. This model is thought for fitting the so-called porosity, or the volume of `n1` in the total volume `n1 + n2`.

If you used any effective medium approximation model ([RefractiveIndicesModels.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesModels.jl)), you must input the two indices of refraction that compose the layer. **For now, only binary mixtures are available**.

In the second case, `model2 = :sellmeier` sets to fit this layer using [Sellmeier's equation](https://en.wikipedia.org/wiki/Sellmeier_equation). In this case, there is no need to input any optional arguments, as all the parameters will estimated in the fitting procedure.

To see which other models you can use, check out the [RefractiveIndicesModels.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesModels.jl).

