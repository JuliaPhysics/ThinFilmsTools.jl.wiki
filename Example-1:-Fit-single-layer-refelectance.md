In this example, we would attempt to fit the reflectance spectrum of a porous silicon thin film, single layer. The light hits the air as the incident medium, with layer 1 as the film of interest supported on a substrate made of crystalline silicon as the emergent medium. See the figure below:

![Fit Single Layer](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/fitSpectra/FitLayerLooyenga.png?raw=true "Fit Single Layer")

So we are interested in retrieving the thickness and the porosity parameter of a layer 1 from its reflectance spectrum.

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
           ,layer1,
           LayerTMMO1DIso(emergent) ]
```

We model the layer 1 with the binary Looyenga-Landau-Lifshitz effective medium approximation using air for the porosity and silicon as a host matrix, indicated with the optional parameter `N`.

