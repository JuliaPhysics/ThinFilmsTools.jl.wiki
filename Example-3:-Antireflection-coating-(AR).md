Last Update: Aug 12, 2019<br>

Let's calculate an AR spectra defining three different layers plus the incident and emergent media. The parameters for each layer are taken from [Solar Energy Materials & Solar Cells 95, 3069 (2011)](https://dx.doi.org/10.1016/j.solmat.2011.06.036).


### Load modules
We will use the `Plots` and `LaTeXStrings` packages for plotting and then load the modules for the calculations. The `RIdb.jl` and `MixingRules.jl` are not part of `ThinFilmsTools.jl` itself, as they are database for index of refraction and mixing rules.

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

### Define the parameters of the beam
The first thing to do is to define the parameters for the beam or the incident light to the structure, by setting the wavelength range (nanometers) and the angle of incidence. The `λ0` parameter is the reference wavelength. Note that the angle of incidence must be wrapped into a vector.

```julia
λi = 400 # intial wavelength [nm]
λf = 1000 # final wavelength [nm]
λ = LinRange(λi, λf, λf-λi+1) # wavelength range [nm]
λ0 = 700. # reference wavelength
θ = [0.] # angle of incidence [degrees]
beam = PlaneWave(λ, λ0, θ)
```

### Define layers for the structure
Here we define the information for each layer of interest that will be used in the calculations. For each layer we have to define the type `:GT` (geometrical or physical thickness), the index of refraction `n` and the thickness `d`.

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


### Call main script
After defining the parameters we call the main function for it `TMMOptics` and store the results in `sol`:

```julia
sol = TMMOptics(beam, layers)
```

### Optional examples to plot results
The results can be plotted using some recipes and functions included in the package. For instance, for plotting the Reflectance, Transmittance and Absorbance spectra, we could do:

```julia
plot(TMMOplotSpectra1D(), sol.Beam.λ,
     [sol.Spectra.Rp, sol.Spectra.Tp, 1.0.-(sol.Spectra.Rp.+sol.Spectra.Tp)],
     label=["Reflectance" "Transmittance" "Absorbance"],
     line=([:solid :dash :dashdot]), grid=false)
gui()
```

![Example 3: AR Coating](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/arCoating-jl/Spectra.png "Example 3: AR Coating, Spectra")

And to plot the profile of indexes of refraction inside the structure:


```julia
TMMOplotNprofile(sol;)
```
![Example 3: AR Coating](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/arCoating-jl/Nprofile.png "Example 3: AR Coating, Index of refraction profile")

The light strike the system from the left to the right, being the incident medium the leftmost one and the substrate the rightmost one.