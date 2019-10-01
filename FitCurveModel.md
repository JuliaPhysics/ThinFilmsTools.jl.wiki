This module is intended for the fitting of [spectral bell-shaped curves](https://en.wikipedia.org/wiki/Spectral_line_shape) that one often encounters in experimental measurements.

Inside the [Utils](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Utils) module are available different bell-shaped curves such as [Gaussian](https://en.wikipedia.org/wiki/Normal_distribution), [Lorentzian](https://en.wikipedia.org/wiki/Cauchy_distribution) or [Voigt](https://en.wikipedia.org/wiki/Voigt_profile) profile to modelling different phenomena.

Here, we provide a small method to use those models and fit them in order to obtain useful information about the underlying processes.

## Usage

In order to use this module we can invoke as follow:

```julia
solution = FitCurveModel(model, x_data, y_data, seed;
                         options=options, alg=SAMIN(), lb=-2.0.*seed, ub=2.0.*seed,
                         σ::Array{T1,1}=ones(length(ydata)), options=Optim.Options())
```

## Input arguments

### Model

`model::Symbol` tells the function which type of model to use for the fitting. There are three models so far that you can check in the Utils module: `:Gaussian`, `:Lorentzian` and `:Voigtian`. Depending on the model you need to pass the right `seed`.

### Data

`x_data::Array{Float64,1}` is the x-axis data of the spectrum. Normally, here you have the wavelength, the frequency or energy, depending on the measurement.

`y_data::Array{Float64,1}` is the y-axis data of the spectrum. It has the same length as `x_data`.

Be sure that `length(xdata) == length(ydata)`.

### Initial guess

`seed::Array{Array{Float64,1},1}` are the initial guess of the parameters to optimise. Th way to construct this input parameter depends on the number of peaks to fit. For instance, to fit one Gaussian peak we can have:
```julia
seed = [[0.0], # offset of the curve
        [15.0, 0.0, sqrt(0.2)]] # parameters of the Gaussian peak
```

Now, say you what to fit two Voigtian peaks, you can write:
```julia
seed = [[1.0], # offset of the curve
        [10.0, -1.6, 0.0, 1.53], # parameters of the first Voigtian peak
        [24.0, 5.0, 0.0, 1.53]]  # parameters of the second Voigtian peak
```

This way of input allows determining how many peaks you want to fit. **Remember that the first element of `seed` is the offset**.

The parameters allowed in each model can be found in the [Utils](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Utils) module.

