In this example, we will fit the transmittance spectrum of a scandium oxide thin film coating atop a fused silica UV graded glass substrate. The light hits the air medium, then the oxide film and finally passes through the substrate.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitLayerSc2O3_ForouhiBloomerModified.jl). Also there is another example using the same spectrum but fitting a different model [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitLayerSc2O3_ForouhiBloomer.jl).

###  Load modules
```julia
using Optim
using Plots
pyplot(reuse=false, size=(640, 480), grid=false)
closeall()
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

We define the layers as the incident medium to be air and the substrate is fused silica, with the indices of refraction from the database. We model the layer with the modified Forouhi-Bloomer model. For the example of using the Forouhi-Bloomer model, check [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitLayerSc2O3_ForouhiBloomer.jl).

```julia
incident = RIdb.air(beam.λ)
emergent = RIdb.fusedsilicauv2(beam.λ)

layers = [ LayerTMMO1DIso(incident),
           ModelFit(:forouhibloomermodified),
           LayerTMMO1DIso(emergent) ]
```

### Measured absolute transmittance

Get the transmittance spectrum from the spectra database.

```julia
Texp = SpectraDB.ScandiaSpectrum(beam.λ)
```

### Optimisation

```julia
options = Optim.Options(g_abstol=1e-8, g_reltol=1e-8, iterations=10^5,
                        show_trace=true, store_trace=true);

seed = [vcat(95.0, [2.0, 63.0, 15.0, 0.1, 4.0])]
solOptim = FitTMMO1DIsotropic(Transmittance(),
                              seed, beam, Texp, layers;
                              options=options, alg=SAMIN(),
                              lb=0.1.*seed, ub=2.0.*seed)

plot(PlotFitSpectrum(),
     solOptim.beam.λ, solOptim.spectrumExp, solOptim.spectrumFit,
     xaxis=("Wavelength [nm]"), yaxis=("Transmittance"))
gui()
```

![Fit results](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitLayerSc2O3_ForouhiBloomerModified.png "Fit results")