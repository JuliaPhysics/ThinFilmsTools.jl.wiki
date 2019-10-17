Simulation of the temperature rise response to the sinusoidal heating excitation through a metallic heater atop a system of thin-film multilayer using a matrix formalism. The thermal response is given for a range of frequency which is determined by the electrical current excitation source. We consider a heater placed at the top of the system and a semi-infinite boundary condition on the substrate. For further details see [https://arxiv.org/abs/1811.00571](https://arxiv.org/abs/1811.00571).

## Main structures

Details about the main structures to construct the models can be found in [Common Structures](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Common-Structures).

## Examples

Examples are posted in the following pages, and the full code for them can be obtained from [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/tree/master/examples).

  * [Example 1: Heater on a substrate](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-1:-Heater-on-a-substrate-(single-layer))
  * [Example 2: Heater on two layers](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-2:-Heater-on-two-layers)
  * [Example 3: Heater on three layers](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Example-3:-Heater-on-three-layers)

## Usage and description

To call the main program we can do as follow:

```julia
solution = ThreeOmega(layers, hgeometry, source, thresistances;
                      int_limit=1.0e6)
```

Where `ThreeOmega` is the main function exported from the module [`ThinFilmsTools.jl`](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Home).

## Input arguments

### Layer information

The first input `layers` is constructed using the [`LayerTOM`](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/LayerTOM-structure) structure conveniently exported by the main module. Here, all the information about the layers is set, regarding the cross-plane thermal conductivity `ky` (in units of Watt/meter/Kelvin), the in-plane/cross-plane thermal conductivities ratio `kxy` (dimensionless), the thickness of the layer (in units of meter), and the heat capacitance `ρC`, which is the product of the material density (in units of kg per cubic meter) times the heat capacity (in units of calories per degree).

For instance:

```julia
layers = [
   LayerTOM(310.0, 1.0, 0.2e-6, 2.441e6), # heater
   LayerTOM(0.1, 1.0, 1.0e-6, 2320.0*700.0*0.1), # specimen_1
   LayerTOM(160.0, 1.0, 525.0e-6, 2320.0*700.0), # substrate
]
```

**Remember that the first layer must always be the heater.**

### Heater Information

We construct now the second input argument using the [`HeaterGeometry`](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/HeaterGeometry-structure) structure to wrap the heater half-width `b` (in units of meter), the heater length `l` (in units of meter) and the heater thermal resistances `Rh`. For instance,

```julia
b = (12.5/2)*1e-6
l = 1.0e-3
Rh = [8.5e-4 1e-12.]
hgeometry = HeaterGeometry(b, l, Rh)
```

### Heater source

Here we define the third input wrapping the electrical source power `p` (in units of Watt) and the linear frequency range of the simulation `f` (in units of Hertz) with the structure [`Source`](https://github.com/lnacquaroli/ThinFilmsTools.jl/wiki/Source-structure). For instance:

```julia
p = 0.030^2*22.11
f = exp10.(LinRange(0, 9, 1500))
source = Source(p, f)
```

### Interface resistances

The method implemented here allows us to input the resistances given by the interfaces between layers. `thresistances::Array{Float64,1}` sets the resistance for each interface in units of Kelvin*meter/Watt. The parameter is an `Array` where `length(thresistances) == size(layers,2) - 1`.

## Optional input argument

### Integration limit

`int_limit::Float64` sets the upper integration limit for the numerical integration with `QuadGK` package. This is an optional parameter with a default value of `1.0e6`.

## Output arguments

`solution::NamedTuple` contains the following fields:

`solution.f`, with the frequency range input.

`solution.ΔThreal`, with the real part of the temperature rise

`solution.ΔThimag`, with the imaginary part of the temperature rise

`solution.int_error` is the error returned from `QuadGK` process at each frequency.
