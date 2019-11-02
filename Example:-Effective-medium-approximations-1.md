Here we will show some of the functionalities of the effective medium approximations (EMA) supported by ThinFilmsTools.jl.

The complete code of this example can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/emaExamples.jl).

First, we load the modules:
```julia
using Plots, LaTeXStrings
pyplot()
using ThinFilmsTools
```

Then, we define a single wavelength for a two-phases system to run the examples. We choose a silicon matrix as host material filled with air pores:
```julia
λ = [632.8]
n = [RIdb.air(λ) RIdb.silicon(λ)]
p = LinRange(0,1,100)
```

We call the functions to obtain the effective indices of refraction for the Looyenga, Bruggeman, Maxwell-Garnett and Monecke EMA, using spheres inclusions. The comprehension lists allows to build the `neff` arrays for each porosity:
```julia
neff_looyenga = [RI.looyenga([p[i] 1.0-p[i]], n)[1] for i in eachindex(p)]
neff_bruggeman = [RI.bruggeman(p[i], n)[1] for i in eachindex(p)]
neff_maxwell = [RI.maxwell([p[i] 1.0-p[i]], n)[1] for i in eachindex(p)]
neff_monecke = [RI.monecke(p[i], n)[1] for i in eachindex(p)]
```

Finally, we plot the results:
```julia
plot(p, real.(neff_looyenga), label="Looyenga", line=(:solid))
plot!(p, real.(neff_bruggeman), label="Bruggeman", line=(:dash))
plot!(p, real.(neff_maxwell), label="Maxwell", line=(:dashdot))
plot!(p, real.(neff_monecke), label="Monecke", line=(3.0, :solid))
xaxis!("Porosity, %")
yaxis!("Effective dielectric permittivity")
gui()
```

![EMA](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/RI-tests/EMA.png "Effective medium approximations")
