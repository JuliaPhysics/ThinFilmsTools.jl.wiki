The example here will use a custom-built [Gaussian](https://en.wikipedia.org/wiki/Normal_distribution) shape line with one and two modes and fit them using the FitCurveModel tool.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitBellShapes.jl).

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

### Gaussian: 1 peak
```julia
seed1 = [[0.0], # offset
         [15.0, 0.0, sqrt(0.2)]] # peak
```

### Generate data

We generate some data using the Gaussian model. For this, we use the same function to model, with some parameters:
```julia
y_data = Utils.Gaussian(x, seed1) .+ randn(len_x)
```

### Optimise

We run the optimiser and plot the results:
```julia
sol = FitCurveModel(:Gaussian, x, y_data, seed1)
plot(PlotFitSpectrum(), x, y_data, sol.ymodel)
gui()
```

![Fit Gaussian single peak](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitCurveModelGaussian1.png "Fit Gaussian single peak")

### Gaussian: 2 peaks

Now let's try the same thing, but with one more peak:
```julia
seed2 = [[1.0], # offset
         [15.0, -1.0, sqrt(0.2)], # first peak
         [10.0, 1.5, sqrt(0.1)]] # second peak
y_data = Utils.Gaussian(x, seed2) .+ randn(len_x)
sol = FitCurveModel(:Gaussian, x, y_data, seed2)
plot(PlotFitSpectrum(), x, y_data, sol.ymodel)
gui()
```

![Fit Gaussian double peak](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitCurveModelGaussian2.png "Fit Gaussian double peak")