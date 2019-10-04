Here we will calculate the spectra of a single layer of SnO2 deposited onto a silicon wafer, giving a three media system with air as incident one and silicon as a substrate.

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/singleLayer.jl).

### Load modules
We will use the `Plots` and `LaTeXStrings` packages for plotting and then load the modules for the calculations. The [RefractiveIndicesDB.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesDB.jl) and [RefractiveIndicesModels.jl](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/RefractiveIndicesModels.jl) are part of ThinFilmsTools.jl and export the `RIdb` and `DF` modules, respectively to handle the builtin functions.

```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
using ThinFilmsTools
```

### Define the parameters of the beam
The first thing to do is to define the parameters for the beam (the incident light to the structure), by setting the wavelength range (nanometers) and the angle of incidence. The `λ0` parameter is the reference wavelength. Note that the angle of incidence must be wrapped into a vector. We set it to normal incidence.

```julia
λi = 400 # intial wavelength [nm]
λf = 1000 # final wavelength [nm]
λ = LinRange(λi, λf, λf-λi+1) # wavelength range [nm]
θ = [0.] # angle of incidence [degrees]
beam = PlaneWave(λ, θ)
```

### Define layers for the structure
Here we define the information for each layer of interest that will be used in the calculations. For each layer we let type `:GT` (geometrical or physical thickness, taken by default), the index of refraction `n` and the thickness `d`.

```julia
layers = [LayerTMMO1DIso(RIdb.air(beam.λ)),
          LayerTMMO1DIso(RIdb.sno2f(beam.λ); d=150., nλ0=RIdb.sno2f([beam.λ[150]])),
          LayerTMMO1DIso(RIdb.silicon(beam.λ))]
```

### Reference wavelength

```julia
λ0 = 700.
```

### Call the main script
After defining the parameters we call the main function for it `TMMO1DIsotropic` and store the results in `sol`:

```julia
sol = TMMO1DIsotropic(beam, layers; λ0=λ0)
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
plot(TMMOplotNprofile(), sol)
gui()
```
![Example 1: Single layer](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/singleLayer-jl/Nprofile.png "Example 1: Single layer, Index of refraction profile")

This last plot is useful to see the indexes of refraction, at the reference wavelength, across the structure. The light strikes the system from the left to the right, being the incident medium the leftmost one and the substrate the rightmost one.