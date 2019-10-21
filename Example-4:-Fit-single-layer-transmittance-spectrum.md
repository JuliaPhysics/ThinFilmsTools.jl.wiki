In this example, we will fit the transmittance spectrum of a scandium oxide thin film coating atop a fused silica UV graded glass substrate. The light hits the air medium, then the oxide film and finally passes through the substrate.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitLayerSc2O3_ForouhiBloomerModified.jl). Also there is another example using the same spectrum but fitting a different model [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitLayerSc2O3_ForouhiBloomer.jl).

###  Load modules
```julia
using Optim
using Plots
pyplot()
using ThinFilmsTools
```

### Light source
```julia
# Wavelength range [nm]
λ = 200:1100
# Angle of incidence [degrees]
θ = [0.]
# Polarisation (1.0 = p, 0.0 = s, between 0.0 and 1.0 = average)
pol = 0.5
beam = PlaneWave(λ, θ; p=pol)
```

### System of layers

We define the layers as the incident medium to be air and the substrate is fused silica, with the indices of refraction from the database. We model the layer with the modified Forouhi-Bloomer model. For the example of using the Forouhi-Bloomer model, check [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitLayerSc2O3_ForouhiBloomer.jl). This model accepts an arbitrary number of oscillators, so we will show how to fit with one and two, respectively,

```julia
incident = RIdb.air(beam.λ)
emergent = RIdb.fusedsilicauv2(beam.λ)

layers = [
   LayerTMMO(incident),
   ModelFit(:forouhibloomermodified),
   LayerTMMO(emergent),
]
```

### Measured absolute transmittance

Get the transmittance spectrum from the spectra database.

```julia
Texp = SpectraDB.ScandiaSpectrum(beam.λ)
```

### Optimisation

```julia
options = Optim.Options(
   g_abstol=1e-8, g_reltol=1e-8, iterations=10^5, show_trace=true, store_trace=true,
);
```

#### One oscillator
```julia
seed = [vcat(95.0, # thickness
              [2.0, # high-frequency index
               0.2, 11.0, 69.0, 3.0], # osc 1
        ),
]

solOptim = FitTMMOptics(
    Transmittance(), seed, beam, Texp, layers;
    options=options, alg=SAMIN(), lb=0.2.*seed, ub=2.0.*seed,
)

plot(FitSpectrum(),
    solOptim.Beam.λ, solOptim.spectrumExp, solOptim.spectrumFit,
    xaxis=("Wavelength [nm]"), yaxis=("Transmittance"),
)
gui()
```

![Fit results](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitLayerSc2O3_ForouhiBloomer.png "Fit results")

#### Two oscillators

Now we will seed with a two-oscillator using the same model:

```julia
seed2 = [vcat(95.0, # thickness
              [2.0, # high-frequency index
               0.2, 11.0, 69.0, 3.0, # osc 1
               0.2, 11.0, 69.0, 3.0, # osc 2
              ]
        ),
]

solOptim2 = FitTMMOptics(
    Transmittance(), seed2, beam, Texp, layers;
    options=options, alg=SAMIN(), lb=0.1.*seed2, ub=2.0.*seed2,
)

plot(FitSpectrum(),
    solOptim2.Beam.λ, solOptim2.spectrumExp, solOptim2.spectrumFit,
    xaxis=("Wavelength [nm]"), yaxis=("Transmittance"),
)
gui()
```

![Fit results](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitLayerSc2O3_ForouhiBloomer_2osc.png "Fit results")