The `RefractiveIndicesDB.jl` is a small database compiled with several indices of refraction of different materials. The module information is exported by `ThinFilmsTools.jl` under the name of `RIdb`. All the functions exported are to be used as a function of the wavelength, and in some cases other parameters, such as temperature.

### Usage

To see the available indices, type:

```julia
julia> RIdb.Info()
Available functions for materials index of refraction:
   aluminum(λ), λ ∈ []
   air(λ), λ ∈ any
   bk7(λ), λ ∈ []
   chrome(λ), λ ∈ []
   dummy(λ), λ ∈ any
   glass(λ), λ ∈ []
   gold(λ), λ ∈ []
   silicon(λ), λ ∈ []
   silicontemperature(λ, T), λ ∈ [], T ∈ [20,450]
   silver(λ), λ ∈ []
   sno2f(λ), λ ∈ []
   h2o(λ), λ ∈ []
   etoh(λ), λ ∈ []
```

And to see the details, write:

```julia
help?> RIdb.aluminum
  Returns the index of refraction of aluminum in complex format
  for a given range of wavelengths in nm.
      N = aluminum(λ)
  Input args:
      λ = wavelength range (nm)
  
  Source: http://www-swiss.ai.mit.edu/~jaffer/FreeSnell/nk.html

help?> RIdb.silicontemperature
  Returns the index of refraction of crystalline silicon in complex
  format, for a given range of wavelengths in nm and a one temperature value.
      N = silicontemperature(λ, T)
  Input args:
      λ = wavelength range (nm)
      T = value of temperature (C)
  Note: temperature in C (valid range: 20-450)
  
  Source: http://refractiveindex.info/
```
