The example here will use a custom-built [Lorentzian](https://en.wikipedia.org/wiki/Cauchy_distribution) shape line with one and two modes and fit them using the FitCurveModel tool.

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

### Lorentzian: 1 peak
```julia
seed1 = [[0.0], # offset
         [15.0, 0.0, 0.5]] # peak
```

### Generate data

We generate some data using the Lorentzian model. For this, we use the same function to model, with some parameters:
```julia
y_data = Utils.Lorentzian(x, seed1) .+ randn(len_x)
```

### Optimise

We run the optimiser and plot the results:
```julia
sol = FitCurveModel(:Lorentzian, x, y_data, seed1)
plot(PlotFitSpectrum(), x, y_data, sol.ymodel)
gui()
```

![Fit Lorentzian single peak](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitCurveModelLorentzian1.png "Fit Lorentzian single peak")

### Lorentzian: 2 peaks

Now let's try the same thing, but with one more peak:
```julia
seed2 = [[0.0], # offset
         [15.0, -1.0, 0.5], # first peak
         [30.0, 1.0, 0.5]] # second peak
y_data = Utils.Lorentzian(x, seed2) .+ randn(len_x)
sol = FitCurveModel(:Lorentzian, x, y_data, seed2)
plot(PlotFitSpectrum(), x, y_data, sol.ymodel)
gui()
```

![Fit Lorentzian double peak](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitCurveModelLorentzian2.png "Fit Lorentzian double peak")