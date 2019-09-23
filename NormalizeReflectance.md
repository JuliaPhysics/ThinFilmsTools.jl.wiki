This function returns the normalised reflectance of an input raw, reference, and theoretical measurement.

The idea is that when measuring the reflection of a single layer, you setup the spectrophotometer, using a reference (known material). You set this as the reference and then you place your sample to measure. When doing this, you need to normalise the sample spectrum removing the information of the reference and make it absolute. The reference is always known so you can then find its spectrum from a database and subtract it from the sample's meaurement.

## Usage

Normalize the experimental reflectance dividing by the reference reflectance and multiplying by the theoretical one. The experimental and the reference reflectances must have the same scale.

```julia
R = NormalizeReflectance(λ, Rexp, Rthe, Rref)
```

## Input arguments

`λ::Array{Float64,1}`: wavelength range of interest [nm]. This is the wavelength you want your spectrum returned.

`Rexp::Array{Float64,2}`: 2-columns array with the experimental wavelength in first one and the experimental reflectance in the second. This is the raw spectrum of the sample.

`Rthe::Array{Float64,2}`: 2-columns array with the theoretical wavelength in first one and theoretical reflectance in the second. This is the theoretical spectrum of the reference.

`Rref::Array{Float64,2}`: 2-columns array with the reference wavelength in first one and reference reflectance in the second. This is the reference spectrum.

## Output argument

`R::Array{Float64,1}`: absolute reflectance spectrum. The output has the same scale as the theoretical reflectance with the same length as λ.
