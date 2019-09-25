Here we have a similar system as in [Example 1], with a porous silicon layer between the incident medium, air, and a crystalline silicon substrate.

We will use the brute force search to explore the solution space in order to check the objective function minima.

### Load modules

```julia
using Plots
pyplot(reuse=false, size=(640, 480), grid=false)
closeall()
using Optim
using ThinFilmsTools
```

### Type of spectrum
```julia
stype = Reflectance()
```

### Light source
```julia
λ = 250:900 # Wavelength range [nm]
θ = [5.] # Angle of incidence [degrees]
pol = 0.5 # Polarisation (1.0 = p, 0.0 = s, between 0.0 and 1.0 = average)
beam = PlaneWave(λ, θ; p=pol)
```

### Layer system

Here we use the indices of refraction of air and silicon from the database and select the Looyenga model for the effective medium approximation, with air and silicon as components of the effective medium.

```julia
# Refractive indices of the incident and substrate media
incident = RIdb.air(beam.λ)
emergent = RIdb.silicon(beam.λ)

# Define the RI model to use
layers = [ LayerTMMO1DIso(incident),
           ModelFit(:looyengaspheresbin; N=(incident, emergent)),
           LayerTMMO1DIso(emergent) ]
```

### Normalisation of reflectance spectrum

We use the information stored in the `SpectraDB` database and normalise the reflection measurement to obtain the absolute one.
```julia
# Raw measured spectrum stored in Utils
Rexp = SpectraDB.SL2ExpSpectrum(beam.λ)

# Reference measured spectrum stored in Utils
Rref = SpectraDB.SL2RefSpectrum(beam.λ)

# Theoretical reflectance spectrum for the reference
Rthe = TheoreticalSpectrum(stype, beam, incident, emergent)

# Calculate the absolute normalised measured spectra to fit 
Rexp_norm = NormalizeReflectance(beam.λ, [beam.λ Rexp], [beam.λ Rthe], [beam.λ Rref])
```

### Solution space exploration

We explore the solution space by selecting a range of values for the optimisation parameters, thickness, and porosity. Remember that `SpaceSolution2D` only works with two parameters. We create boundaries using the `BoundariesFit` structure.

When using `SolutionSpaceEMA`, remember that the instead of fitting the thickness in the first parameter, we fit the optical thickness, i.e., the thickness times the average index of refraction of the layer over the wavelength. After, we plot the results.

```julia
# Boundaries for the space solution and number of grid points
b = BoundariesFit(7000.0, 7300.0, 0.5, 0.65)

# Brute force search
sol = SolutionSpaceEMA(stype, b, beam, Rexp_norm, layers)

plot(SpaceSolutionOFplot(),
     sol.od, sol.p, sol.solSpace,
     xaxis=("Optical thickness [nm]"), yaxis=("Porosity"); num_levels=50)
gui()

plot(PlotFitSpectrum(),
     sol.beam.λ, sol.spectrumExp, sol.spectrumFit,
     xaxis=("Wavelength [nm]"), yaxis=("Reflectance"))
gui()
```
[//]: # <img src="https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitLayerLooyenga2DSolSpace.png" align="center" width="450" alt="Solution space">

[//]: # <img src="https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitLayerLooyengaComparisonSolSpace.png" align="center" width="450" alt="Comparison solution space">

![Solution space](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitLayerLooyenga2DSolSpace.png "Solution space")

![Comparison solution space](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitLayerLooyengaComparisonSolSpace.png "Comparison solution space")

### Optimization using `Optim`

The results from solution space are not optimal, but serve as a good initial guess for the optimisation algorithm.

```julia
# Take the seed as the output from the 2D search
seed = vcat(sol.optThickness, sol.optParams)

options = Optim.Options(g_abstol=1e-8, g_reltol=1e-8, iterations=10^5, store_trace=true, show_trace=true)

solOptim = FitTMMO1DIsotropic(ftype, [seed], beam, Rexp_norm, layers;
                              options=options, alg=SAMIN(), 
                              lb=[0.8.*seed], ub=[1.2.*seed])

plot(PlotFitSpectrum(),
     solOptim.beam.λ, solOptim.spectrumExp, solOptim.spectrumFit)
gui()
```

![Fit results](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitLayerLooyenga2DSolSpaceOptim.png?raw=true "Fit results")