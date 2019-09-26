In this example, we would attempt to fit the reflectance spectrum of a porous silicon thin film, single layer. The light hits the air as the incident medium, with layer 1 as the film of interest supported on a substrate made of crystalline silicon as the emergent medium. See the figure below:

![Fit Single Layer](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/InterferenceOneLayer.png "Fit Single Layer")

The incident and emergent media are considered as semi-infinite, thus, only the indices of refraction are considered for the modelling aspects. So we are interested in retrieving the thickness and the porosity parameter of layer 1 from its reflectance spectrum.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/fitLayerLooyenga.jl).

### Import the modules

```julia
using Optim
using Plots
pyplot(reuse=false, size=(640, 480), grid=false)
closeall()
using ThinFilmsTools
```

### Type of spectrum

Since we have a reflectance spectrum we define a parameter `stype` to use it several times:
```julia
stype = Reflectance()
```

### Beam definition

We use the `PlaneWave` structure to build up the light source:

```julia
λ = 250:900 # Wavelength range [nm]
θ = [5.] # Angle of incidence [degrees]
pol = 0.5 # Polarisation (1.0 = p, 0.0 = s, between 0.0 and 1.0 = average)
beam = PlaneWave(λ, θ; p=pol)
```

### Define the system

Here we define the system of layers using the `LayerTMMO1dIso` structure and the indices of refraction database `RIdb`:

```julia
incident = RIdb.air(beam.λ)
emergent = RIdb.silicon(beam.λ)
layer1 = ModelFit(:looyengaspheresbin; N=(incident, emergent))
layers = [ LayerTMMO1DIso(incident),
           layer1,
           LayerTMMO1DIso(emergent) ]
```

We model the layer 1 with the binary Looyenga-Landau-Lifshitz effective medium approximation using air for the porosity and silicon as a host matrix, indicated with the optional parameter `N`.

### Obtaining the absolute reflectance spectrum

Since we have the information about the raw spectrum and the reference spectrum of reflection, we need to extraxt the absolute reflectance to fit. We proceed as follow:

```julia
# Raw measured spectrum stored in Utils
Rexp = SpectraDB.SL1ExpSpectrum(beam.λ)

# Reference measured spectrum stored in Utils
Rref = SpectraDB.SL1RefSpectrum(beam.λ)

# Theoretical reflectance spectrum for the reference
Rthe = TheoreticalSpectrum(stype, beam, incident, emergent)

# Calculate the absolute normalised measured spectra to fit 
Rexp_norm = NormalizeReflectance(beam.λ, [beam.λ Rexp], [beam.λ Rthe], [beam.λ Rref])
```

The module `SpectraDB` is exported by `ThinFilmsTools` and contains a bunch of spectra to load directly. 

### Optimisation

We proceed now with the optimisation process, setting first the `seed` as the initial guess for the algorithm, then the options, and finally run the optimisation with the simulated annealing algorithm with bounds.

```julia
seed = [3300, 0.85]
options = Optim.Options(g_abstol=1e-8, g_reltol=1e-8, iterations=10^5,
                        store_trace=true, show_trace=false)
solOptim = FitTMMO1DIsotropic(stype, [seed], beam, Rexp_norm, layers;
                              options=options, alg=SAMIN(),
                              lb=[0.5.*seed], ub=[1.5.*seed])
```

We could have just written 
```julia
solOptim = FitTMMO1DIsotropic(stype, [seed], beam, Rexp_norm, layers;
                              options)
```

since the `alg=SAMIN(), lb=[0.5.*seed], ub=[1.5.*seed]` are the default argument's values.

### Results

To visualize the results we can type the following:

```julia
# The objective function value
julia> solOptim.objfunMin
9.525392931417567e-5

# The optimal parameters
julia> solOptim.optParams
1-element Array{Array{Float64,1},1}:
 [3318.4038798880383, 0.8551086023617244]
```

The first element of `solOptim.optParams` is the thickness in nanometers, and the second element is the porosity parameter as determined from the fitting procedure.

### Plot results

Once the process finishes, we plot the results comparing the model reflectance to the data of the experimental one.

```julia
plot(PlotFitSpectrum(),
     solOptim.beam.λ, solOptim.spectrumExp, solOptim.spectrumFit)
gui() # If you are in Atom editor
```

![Fit Single Layer Results](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/fitLayerLooyengaOptim.png?raw=true "Fit Single Layer Results")
