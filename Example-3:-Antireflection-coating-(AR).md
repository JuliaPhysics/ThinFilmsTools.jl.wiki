Let's calculate an AR spectrum defining three different layers plus the incident and emergent media. The parameters for each layer are taken from [Solar Energy Materials & Solar Cells 95, 3069 (2011)](https://dx.doi.org/10.1016/j.solmat.2011.06.036).

The complete code can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/arCoating.jl).

### Load modules
We will use the `Plots` and `LaTeXStrings` packages for plotting and then load the modules for the calculations. The `RIdb.jl` and `RefractiveIndicesModels.jl` are not part of `ThinFilmsTools.jl` itself, as they are the database for the index of refraction and mixing rules.

```julia
using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
using ThinFilmsTools
```

### Define the parameters of the beam
The first thing to do is to define the parameters for the beam or the incident light to the structure, by setting the wavelength range (nanometers) and the angle of incidence. The `λ0` parameter is the reference wavelength. Note that the angle of incidence must be wrapped into a vector.

```julia
λi = 400 # intial wavelength [nm]
λf = 1000 # final wavelength [nm]
λ = LinRange(λi, λf, λf-λi+1) # wavelength range [nm]
λ0 = 700. # reference wavelength
θ = [0.] # angle of incidence [degrees]
beam = PlaneWave(λ, θ)
```

### Define layers for the structure
Here we define the information for each layer of interest that will be used in the calculations. For each layer we have to define the type `:GT` (geometrical or physical thickness), the index of refraction `n` and the thickness `d`.

```julia
layers = [ LayerTMMO1DIso(RIdb.air(beam.λ)),
           LayerTMMO1DIso(RI.looyengaspheresbin(0.89,RIdb.air(beam.λ),RIdb.silicon(beam.λ)); d=77.),
           LayerTMMO1DIso(RI.looyengaspheresbin(0.70,RIdb.air(beam.λ),RIdb.silicon(beam.λ)); d=56.),
           LayerTMMO1DIso(RI.looyengaspheresbin(0.41,RIdb.air(beam.λ),RIdb.silicon(beam.λ)), d=39.),
           LayerTMMO1DIso(RIdb.silicon(beam.λ)) ]
```

You could also do

```julia
l0 = LayerTMMO1DIso(RIdb.air(beam.λ))
l1 = LayerTMMO1DIso(RI.looyengaspheresbin(0.89,RIdb.air(beam.λ),RIdb.silicon(beam.λ)); d=77.)
l2 = LayerTMMO1DIso(RI.looyengaspheresbin(0.70,RIdb.air(beam.λ),RIdb.silicon(beam.λ)); d=56.)
l3 = LayerTMMO1DIso(RI.looyengaspheresbin(0.41,RIdb.air(beam.λ),RIdb.silicon(beam.λ)), d=39.)
l4 = LayerTMMO1DIso(RIdb.silicon(beam.λ))
layers = [l0, l1, l2, l3, l4, l5]
```

### Call main script
After defining the parameters we call the main function for it `TMMO1DIsotropic` and store the results in `sol`:

```julia
sol = TMMO1DIsotropic(beam, layers)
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
plot(TMMOplotNprofile(), sol)
gui()
```
![Example 3: AR Coating](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/arCoating-jl/Nprofile.png "Example 3: AR Coating, Index of refraction profile")

The light strikes the system from the left to the right, being the incident medium the leftmost one and the substrate the rightmost one.