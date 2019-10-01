The example here will use a custom-built [Voigtian](https://en.wikipedia.org/wiki/Voigt_profile) shape line with one and two modes and fit them using the FitCurveModel tool.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitBellShapes.jl).

The fitting procedure with the Voigt profile is considerably heavier, in terms of computation, since involves the evaluation of the [Faddeeva's function](https://en.wikipedia.org/wiki/Faddeeva_function) at each iteration.

### Load modules
```julia
using Plots, LaTeXStrings
pyplot()
using ThinFilmsTools
```

### X-axis length

Let's define now the x-axis span:
```julia
x = -10:0.01:10
len_x = length(x)
```

### Voigtian: 1 peak
```julia
seed1 = [[0.0], # offset
         [18.0, 0.0, 0.0, 1.53]] # peak
```

### Generate data

We generate some data using the Voigtian model. For this, we use the same function to model, with some parameters:
```julia
y_data = Utils.Voigtian(x, seed1) .+ randn(len_x)
```

### Optimise

We run the optimiser and plot the results:
```julia
sol = FitCurveModel(:Voigtian, x, y_data, seed1)
plot(PlotFitSpectrum(), x, y_data, sol.ymodel)
gui()
```

![Fit Voigtian single peak](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitCurveModelVoigtian1.png "Fit Voigtian single peak")

### Voigtian: 2 peaks

Now let's try the same thing, but with one more peak:
```julia
seed2 = [[0.0], # offset
         [10.0, -1.6, 0.0, 1.53], # first peak
         [24.0, 5.0, 0.0, 1.53]] # second peak
y_data = Utils.Voigtian(x, seed2) .+ randn(len_x)
sol = FitCurveModel(:Voigtian, x, y_data, seed2)
plot(PlotFitSpectrum(), x, y_data, sol.ymodel)
gui()
```

![Fit Voigtian double peak](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitCurveModelVoigtian2.png "Fit Voigtian double peak")