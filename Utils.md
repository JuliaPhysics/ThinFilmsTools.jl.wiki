This module wraps some useful functions used inside the ThinFilmsTools.jl module.

## Usage

To see the available functions, type:
```julia
julia> Utils.Info()

 Available functions from Utils module:
 
     build_interpolation(X)
     multipleReflections(n)
     findClosest(x, x0)
     bbRadiation(λ, T)
     wavelength2RGB(λ)
     movingAverage(x, w)
     savitzkyGolay(m, n)
     savitzkyGolay(m, n, x)
     savitzkyGolay2(m, n, x)
     flattenArrays(x)
     arrayArrays(x, y)
     averagePolarisation(pol, Xp, Xs)
     gaussian(x, p)
     lorentzian(x, p)
     voigtian(x, p)
     Info()

     To use any of these functions type: ?Utils.function

```

Also, you can check the information per functions:
```julia
julia> ?
help?> Utils.averagePolarisation
  Return the polarisation averaged spectrum.
  
      X = Utils.averagePolarisation(pol, Xp, Xs)
  
          pol: indicates the polarisation (1.0 = p, 0.0 = s, between 0.0 and 1.0 = average)
          Xp: p/TM polarisation quantity (e.g. Rp)
          Xs: s/TE polarisation quantity (e.g. Rs)
          Xavg: unpolarized quantity = pol*Rp + (1.0 - pol)*Rs

help?> Utils.bbRadiation
  Returns the spectral radiance (W·sr^-1·m^-3), given the
wavelength (m) and the absolute temperature (K).
  
  	B = Utils.bbRadiation(λ, T)
  
  		λ: range of wavelengths [m]
  		T: range of temperatures [K]
  		B: spectral radiance [W·sr^-1·m^-3]
  
  Source: https://en.wikipedia.org/wiki/Planck%27s_law

help?> Utils.Gaussian
  Multi peak Gaussian PDF curve.
  
    modelg = Utils.gaussian(x, p)
  
        x = vector with data of the x-axis
        p = [[p0], [A1, μ1, σ1], [A2, μ2, σ2],...]
            p0: offset of the total curve
            Ai: amplitude of peak i
            μi: the position of peak i (mean or expectation of the distribution)
            σi: standard deviation of peak i
            i = 1,...,n
  
  Source: https://en.wikipedia.org/wiki/Normal_distribution
```

