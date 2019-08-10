Last Update: Aug 9, 2019<br>

Here we will calculate the spectra of a single layer of SnO2 deposited onto a silicon wafer, giving a three media system with air as incident one and silicon as substrate.

### Load modules
We will use the `Plots` and `LaTeXStrings` packages for plotting and then load the modules for the calculations. The `RIdb.jl` and `MixingRules.jl` are not part of `ThinFilmsTools.jl` itself, as they are database for index of refraction and mixing rules.

```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
include("ThinFilmsTools.jl")
using Main.ThinFilmsTools
include("RIdb.jl") # collection of refractive indexes data
using Main.RIdb: sno2f, air, silicon
```

### Define the parameters of the beam
The first thing to do is to define the parameters for the beam or the incident light to the structure, by setting the wavelength range (nanometers) and the angle of incidence. The `λ0` parameter is the reference wavelength. Note that the angle of incidence must be wrapped into a vector. We set it to normal incidence.

```julia
λi = 400 # intial wavelength [nm]
λf = 1000 # final wavelength [nm]
λ = LinRange(λi, λf, λf-λi+1) # wavelength range [nm]
λ0 = 700. # reference wavelength
θ = [0.] # angle of incidence [degrees]
```

### Define layers for the structure
Here we define the information for each layer of interest that will be used in the calculations. For each layer we have to define the type `:GT` (geometrical or physical thickness), the index of refraction `n` and the thickness `d`.

```julia
layers = [ LayerTMMO(type=:GT, n=air(beam.λ), d=0.),
           LayerTMMO(type=:GT, n=sno2f(beam.λ), d=150.),
           LayerTMMO(type=:GT, n=silicon(beam.λ), d=0.) ]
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

![Example 1: Single layer](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/singleLayer-jl/Spectra.png "Example 1: Single layer, Spectra")

And to plot the profile of indexes of refraction inside the structure:

```julia
TMMOplotNprofile(sol;)
```
![Example 1: Single layer](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/singleLayer-jl/Nprofile.png "Example 1: Single layer, Index of refraction profile")

This last plot is useful to see the indexes of refraction, at the reference wavelength, across the structure. The light strike the system from the left to the right, being the incident medium the leftmost one and the substrate the rightmost one.