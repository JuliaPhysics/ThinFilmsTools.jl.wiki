Simulation of the propagation of plane waves through arbitrary layered system of thin film stacks using optical matrices. Performs the calculation of reflectance, transmittance, absorptance, electromagnetic field and photonic band gap (for photonic crystals only) using the transfer matrix formalism. For further details see [https://arxiv.org/abs/1809.07708](https://arxiv.org/abs/1809.07708).

## Usage

The typical calling structure is as follow:

```julia
solution = TMMOptics(beam, layers; emfflag=false, h=1, pbgflag=false)
```

Where `TMMOptics` is the main function to compute the optical quantities exported from the module `ThinFilmsTools.jl`.

