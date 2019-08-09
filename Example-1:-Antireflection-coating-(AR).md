Last Update: Aug 9, 2019<br>

Let's calculate an AR spectra defining three different layers plus the incident and emergent media. The parameters for each are taken from [Solar Energy Materials & Solar Cells 95, 3069 (2011)](https://dx.doi.org/10.1016/j.solmat.2011.06.036).


### Load modules
We will use the Plots and LaTeXStrings packages for plotting and then load the modules for the calculations. The RIdb.jl and MixingRules.jl are not part of ThinFilmsTools.jl itself, as they are database for index of refraction and mixing rules.

```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
include("ThinFilmsTools.jl")
using Main.ThinFilmsTools
include("RIdb.jl") # collection of refractive indexes data
using Main.RIdb: air, silicon
include("MixingRules.jl") # collection of mixing rules for dielectric functions
using Main.MixingRules: looyengaspheres
```

### Define layers for the structure
Here we define the information for each layer of interest that will be used in the calculations. For each layer we have to define the type ```julia :GT``` (geometrical or physical thickness), the index of refraction ```julia n``` and the thickness ```julia d```.

```julia
layers = [ LayerTMMO(type=:GT, n=air(beam.λ), d=0.),
           LayerTMMO(type=:GT, n=looyengaspheres(air(beam.λ),silicon(beam.λ),0.89), d=77.),
           LayerTMMO(type=:GT, n=looyengaspheres(air(beam.λ),silicon(beam.λ),0.70), d=56.),
           LayerTMMO(type=:GT, n=looyengaspheres(air(beam.λ),silicon(beam.λ),0.41), d=39.),
           LayerTMMO(type=:GT, n=silicon(beam.λ), d=0.) ]
```

You could also do

```julia
l0 = LayerTMMO(type=:GT, n=air(beam.λ), d=0.)]
l1 = LayerTMMO(type=:GT, n=looyengaspheres(air(beam.λ),silicon(beam.λ),0.89), d=77.)
l2 = LayerTMMO(type=:GT, n=looyengaspheres(air(beam.λ),silicon(beam.λ),0.70), d=56.)
l3 = LayerTMMO(type=:GT, n=looyengaspheres(air(beam.λ),silicon(beam.λ),0.41), d=39.)
l4 = LayerTMMO(type=:GT, n=silicon(beam.λ), d=0.)
layers = [l0, l1, l2, l3, l4, l5]
```
