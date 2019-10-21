In this example, we will fit the transmittance spectrum of a hafnium oxide thin film coating atop a fused silica UV graded glass substrate. The light hits the air medium, then the oxide film and finally passes through the substrate.

We will use the Tauc-Lorentz parametrization of the dielectric function in this case, for different numbers of oscillators.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitLayerHfO2_TaucLorentz.jl). Also, there is another example using the same spectrum but fitting a different model [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitLayerHfO2_ForouhiBloomerModified.jl).

## Load modules

```julia
using Optim
using Plots
pyplot()
using ThinFilmsTools
```

## Set the light source

```julia
# Wavelength range [nm]
λ = 200:1100
# Angle of incidence [degrees]
θ = [0.]
# Polarisation (1.0 = p, 0.0 = s, between 0.0 and 1.0 = average)
pol = 0.5
beam = PlaneWave(λ, θ; p=pol)
```

## Define the layers
```julia
# Refractive indices of incident (0) and substrate (2)
incident = RIdb.air(beam.λ)
emergent = RIdb.fusedsilicauv2(beam.λ)

# Define the RI model to use
layers = [
    LayerTMMO(incident),
    ModelFit(:tauclorentz),
    LayerTMMO(emergent),
]
```

## Experimental spectrum from the SpectraDB
```julia
Texp = SpectraDB.HafniaSpectrum(beam.λ)
```

## Optimisation
```julia
options = Optim.Options(
    g_abstol=1e-8, g_reltol=1e-8, iterations=10^5, show_trace=true, store_trace=true,
);
```

### One oscillator

```julia
seed = [vcat(175.0, # thickness
             [3.0, # high-frequency index
               2.5, 2.5, 2.37, 5.0], # osc 1
        ),
]

solOptim = FitTMMOptics(
    Transmittance(), seed, beam, Texp, layers;
    options=options, alg=SAMIN(), lb=0.2.*seed, ub=10.0.*seed,
)

plot(FitSpectrum(),
    solOptim.Beam.λ, solOptim.spectrumExp, solOptim.spectrumFit,
    xaxis=("Wavelength [nm]"), yaxis=("Transmittance"),
)
gui()
```

### Two oscillators

```julia
seed2 = [vcat(185.0, # thickness
              [2.0, # high-frequency permittivity
                25.0, 7.0, 0.5, 5.0, # osc 1
                10.0, 7.0, 0.5, 5.0, # osc 2
              ]
        ),
]

solOptim2 = FitTMMOptics(
    Transmittance(), seed2, beam, Texp, layers;
    options=options, alg=SAMIN(), lb=0.1.*seed2, ub=10.0.*seed2,
)

plot(FitSpectrum(),
    solOptim2.Beam.λ, solOptim2.spectrumExp, solOptim2.spectrumFit,
    xaxis=("Wavelength [nm]"), yaxis=("Transmittance"),
)
gui()
```

### Three oscillators

```julia
seed3 = [vcat(195.0, # thickness
              [4.0, # high-frequency permittivity
               10.0, 7.0, 0.3, 3.0, # osc 1
               1.5, 0.4, 0.3, 0.5, # osc 2
               0.5, 0.1, 0.1, 0.1, # osc 3
              ]
        ),
]

solOptim3 = FitTMMOptics(
    Transmittance(), seed3, beam, Texp, layers;
    options=options, alg=SAMIN(), lb=0.1.*seed3, ub=10.0.*seed3,
)

plot(FitSpectrum(),
    solOptim3.Beam.λ, solOptim3.spectrumExp, solOptim3.spectrumFit,
    xaxis=("Wavelength [nm]"), yaxis=("Transmittance"),
)
gui()
```