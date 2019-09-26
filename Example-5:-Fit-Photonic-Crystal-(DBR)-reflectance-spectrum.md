In this example, we will fit the optional input arguments of the fitting function to optimise the thicknesses and porosities of a porous silicon photonic crystal or Distributed Bragg Reflector (DBR). The DBR is composed by alternating two layers with different indices of refraction and thicknesses:

![Interference Bragg](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/InterferencePhotonicCrystal.png "DBR")

Here we will retrieve the thicknesses and the porosities of the porous silicon DBR from its experimental reflectance spectrum. We will see that, for a DBR made out of two layers (binary) we can set the optional input parameters `arrange=DBR()`, and `L = [9]` to define a DBR structure with 9 periods.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitPhotonicCrystalExp.jl).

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

Notice that in the previous examples, the layers to fit were guessed by their `ModelFit` type. Here we set the same type for the layers to fit, but will use an input optional argument to tell the package that we want to fit a DBR with a certain period.

```julia
incident = RIdb.air(beam.λ)
emergent = RIdb.silicon(beam.λ)

layer1 = ModelFit(:looyengaspheresbin; N=(incident, emergent))
layer2 = ModelFit(:looyengaspheresbin; N=(incident, emergent))
layers = [ LayerTMMO1DIso(incident),
           layer1,
           layer2,
           LayerTMMO1DIso(emergent) ]
```

### Absolute reflectance spectrum to fit stored in SpectraDB

```julia
Rexp = SpectraDB.BraggSpectrum(beam.λ)
```

### Optimisation

```julia
options = Optim.Options(g_abstol=1e-8, g_reltol=1e-8, iterations=10^5,
                        show_trace=true, store_trace=true);

seed = [[69, 0.54], [119.0, 0.77]]
solOptim = FitTMMO1DIsotropic(Reflectance(),
                              seed, beam, Rexp, layers;
                              options=options, arrange=DBR(), L=[9],
                              alg=SAMIN(), lb=0.5.*seed, ub=1.5.*seed)

plot(PlotFitSpectrum(),
     solOptim.beam.λ, solOptim.spectrumExp, solOptim.spectrumFit)
gui()
```

![Comparison Bragg](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitPhotonicCrystalExp.png "Comparison Bragg")

With results:
```julia
julia> solOptim.optParams
2-element Array{Array{Float64,1},1}:
 [65.41628875855483, 0.5419602297079263]
 [116.16663084515959, 0.7705897698326816]

julia> solOptim.objfunMin
1.3692797234845714e-5
```

### Optimisation using the `α` parameter

The fitting function allows using an optional input argument to tell the optimisation procedure to force the thicknesses of the layers to linearly decrease from the first layer up (interface with incident medium) to the last one (interface with the substrate). For some fabrication processes, this may work, for others not so much.

Notice that the `seed2` now has another element, the third, which has the initial guess for the `α` parameter.

```julia
seed2 = [[69, 0.54], [119.0, 0.77], [0.995]]
solOptim2 = FitTMMO1DIsotropic(Reflectance(),
                               seed2, beam, Rexp, layers;
                               options=options, arrange=DBRAlpha(), L=[9],
                               alg=SAMIN(), lb=0.5.*seed2, ub=1.5.*seed2)
plot(PlotFitSpectrum(),
     solOptim2.beam.λ, solOptim2.spectrumExp, solOptim2.spectrumFit)
gui()
```

![Comparison Bragg Alpha](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitPhotonicCrystalExpAlpha.png "Comparison Bragg Alpha")

With results:
```julia
julia> solOptim2.objfunMin
1.3219529493331543e-5
julia> solOptim2.optParams
3-element Array{Array{Float64,1},1}:
 [65.46215728990738, 0.5404651925538813]
 [115.69225654008376, 0.7694224262512993]
 [1.0000035853066784]
```
