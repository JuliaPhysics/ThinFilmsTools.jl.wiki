## Example 2: antireflection (AR) coating
Last Update: Aug 9, 2019<br>

Let's calculate an AR spectra defining three different layers plus the incident and emergent media. The parameters for each are taken from [Solar Energy Materials & Solar Cells 95, 3069 (2011)](https://dx.doi.org/10.1016/j.solmat.2011.06.036).


### Load modules
```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
closeall()
include("ThinFilmsTools.jl")
using Main.ThinFilmsTools
include("RIdb.jl") # collection of refractive indexes data
using Main.RIdb: air, silicon
include("MixingRules.jl") # collection of mixing rules for dielectric functions
using Main.MixingRules: looyengaspheres
```

### Define the parameters of the beam

```julia
# Define beam
λi = 400 # intial wavelength [nm]
λf = 1000 # final wavelength [nm]
λ = LinRange(λi, λf, λf-λi+1) # wavelength range [nm]
λ0 = 700. # reference wavelength
θ = [0.] # angle of incidence [degrees]
beam = PlaneWave(λ, λ0, θ)
```