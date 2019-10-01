The example here will use a custom-built Gaussian shape line with one and two modes and fit them using the FitCurveModel tool.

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

