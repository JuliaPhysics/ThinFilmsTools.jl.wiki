In this example, we will fit the optional input arguments of the fitting function to optimise the thicknesses and porosities of a porous silicon Fabry-Perot microcavity (MC). The MC is composed by alternating two layers with different indices of refraction and thicknesses, with a defect separating two DBRs. So basically, we have a layer that spatially separates two DBRs. This layer is sometimes called a defect of the crystal.

![MC structure](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/InterferenceMicrocavity.png "MC structure")

Here we will retrieve the thicknesses and the porosities of the porous silicon MC from its experimental reflectance spectrum. We will see that for an MC made out of two layers (binary) we can set the optional input parameters `arrange=MC()`, and `L = [4, 4], Ld = [2]` to define an MC structure that has two DBRs with period size 4, wrapping a defect layer of size 2. The size of the defect layer indicates how many times this layer is repeated.

By default, the defect layer is the same as that making up layer 1, i.e., the one interfacing the incident medium.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitFabryPerotExp.jl).

### Load modules
```julia
using Optim
using Plots
pyplot(reuse=false, size=(640, 480), grid=false)
closeall()
using ThinFilmsTools
```

### Define the beam
```julia
# Wavelength range [nm]
λ = 400:1000
# Angle of incidence [degrees]
θ = [5.]
# Polarisation (1.0 = p, 0.0 = s, between 0.0 and 1.0 = average)
pol = 0.5
beam = PlaneWave(λ, θ; p=pol)
```

### System of layers

Notice that in the previous examples, the layers to fit were guessed by their `ModelFit` type. Here we set the same type for the layers to fit, but will use an input optional argument to tell the package that we want to fit an MC with certain periods and defect.

```julia
n1 = RIdb.air(beam.λ)
n2 = RIdb.silicon(beam.λ)
n3 = RIdb.glass(beam.λ)

layers = [ LayerTMMO1DIso(n1),
           ModelFit(:looyengaspheresbin; N=(n1, n2)),
           ModelFit(:looyengaspheresbin; N=(n1, n2)),
           LayerTMMO1DIso(n3) ]
```

### Absolute reflectance spectrum to fit stored in SpectraDB

```julia
Rexp = SpectraDB.FPSpectrum(beam.λ)
```

### Optimisation

```julia
options = Optim.Options(g_abstol=1e-8, g_reltol=1e-8, iterations=10^5,
                        show_trace=true, store_trace=true);

seed = [[119.0, 0.8], [76.0, 0.5]]
solOptim = FitTMMO1DIsotropic(Reflectance(),
                              seed, beam, Rexp, layers;
                              options=options, arrange=MC1d(), L=[4, 4], Ld=[2],
                              alg=SAMIN(), lb=0.5.*seed, ub=1.5.*seed)

plot(PlotFitSpectrum(),
     solOptim.beam.λ, solOptim.spectrumExp, solOptim.spectrumFit)
gui()
```

![Comparison MC](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitFabryPerotExp.png "Comparison MC")

With results:
```julia
julia> solOptim.optParams
2-element Array{Array{Float64,1},1}:
 [116.52419727682924, 0.7816184241334484]
 [73.93398663356709, 0.4597968275231493]

julia> solOptim.objfunMin
0.0033145868585552725
```

### Optimisation using the `α` parameter

The fitting function allows using an optional input argument to tell the optimisation procedure to force the thicknesses of the layers to linearly decrease from the first layer up (interface with incident medium) to the last one (interface with the substrate). For some fabrication processes, this may work, for others not so much.

Notice that the `seed2` now has another element, the third, which has the initial guess for the `α` parameter.

```julia
seed2 = [[120, 0.8], [83.0, 0.5], [0.995]]

solOptim2 = FitTMMO1DIsotropic(Reflectance(),
                               seed2, beam, Rexp, layers;
                               options=options, arrange=MC1dAlpha(), L=[4, 4], Ld=[2],
                               alg=SAMIN(), lb=0.5.*seed2, ub=1.5.*seed2)

plot(PlotFitSpectrum(),
     solOptim2.beam.λ, solOptim2.spectrumExp, solOptim2.spectrumFit)
gui()
```

![Comparison MC Alpha](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitFabryPerotExpAlpha.png "Comparison MC Alpha")

With results:
```julia
julia> solOptim2.optParams
3-element Array{Array{Float64,1},1}:
 [132.61183373396022, 0.8227550696493791]
 [81.49660393832916, 0.5213004951407139]
 [0.9957202527076071]

julia> solOptim2.objfunMin
0.001328667311428254
```
