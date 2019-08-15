This type contains the information about the geometry of the heater use to excite the films, where `HeaterGeometry <: HeaterInformation`. The method considers a planar geometry of the heater with defined width and length. To construct with this structure type

```julia
HeaterGeometry(b, l, ρh)
```

### Heater half-width

`b::Float64` is the heater half-width, in units of meter. The half-width appears naturally in the theory so it is a characteristic parameter instead of the width itself.

### Heater length

`l::Float64` is the length of the heater, in units of meter. The length is defined, independently of the number of probes in the system, the distance between the pads used to measure the voltage drop, not those to drive the electrical current.

### Heat capacitance of the heater

`ρh::Float64` is the product of the heater density (kg per cubic meter) times the heat capacity (calories per degree).
