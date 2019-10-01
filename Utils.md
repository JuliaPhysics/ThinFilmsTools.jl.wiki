This module wraps some functions used inside the ThinFilmsTools.jl module and that sometimes are useful to have at hand.

## Usage

To see the available functions, type:
```julia
julia> Utils.Info()

 Available functions from Utils module:
 
     build_interpolation(X)
     multipleReflections(n)
     bbRadiation(λ, T)
     wavelength2RGB(λ)
     movingAverage(x, w)
     flattenArrays(x)
     arrayArrays(x, y)
     averagePolarisation(pol, Xp, Xs)
     Gaussian1(x, p)
     Gaussian2(x, p)
     Gaussian3(x, p)
     Lorentzian1(x, p)
     Lorentzian2(x, p)
     Lorentzian3(x, p)
     Voigt1(x, p)
     Voigt2(x, p)
     Voigt3(x, p)
```

Also, you can check the information per functions:
```julia
julia> ?
help?> Utils.averagePolarisation
  Return the polarisation averaged spectrum.
  
      X = averagePolarisation(pol, Xp, Xs)
  
          pol: indicates the polarisation (1.0 = p, 0.0 = s, between 0.0 and 1.0 = average)
          Xp: p/TM polarisation quantity (e.g. Rp)
          Xs: s/TE polarisation quantity (e.g. Rs)
          Xavg: unpolarized quantity = pol*Rp + (1.0 - pol)*Rs

help?> Utils.bbRadiation
  Returns the spectral radiance (W·sr^-1·m^-3), given the
wavelength (m) and the absolute temperature (K).
  
  	B = bbRadiation(λ, T)
  
  		λ: range of wavelengths [m]
  		T: range of temperatures [K]
  		B: spectral radiance [W·sr^-1·m^-3]
  
  Source: https://en.wikipedia.org/wiki/Planck%27s_law
```