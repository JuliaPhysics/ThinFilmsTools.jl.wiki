Here we perform some tests for several indices of refraction supported by ThinFilmsTools.jl.

The complete code of this example can be found [here](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/indices_refraction_tests.jl).

First, we load the modules:
```julia
using Plots, LaTeXStrings
pyplot()
using ThinFilmsTools
```

### Sellmeier equation

We use the Sellmeier equation to reproduce the indices of refraction of [several glasses](https://en.wikipedia.org/wiki/Sellmeier_equation):
```julia
lg = ["BK7" "Sapphire (OW)" "Sapphire (EW)" "Fused Silica" "MgF2"]
plt = plot();
λ = float.(0.2:0.001:1.6)
B₁ = [1.03961212, 1.43134930, 1.5039759, 0.696166300, 0.48755108]
B₂ = [0.231792344, 0.65054713, 0.55069141, 0.407942600, 0.39875031]
B₃ = [1.01046945, 5.3414021, 6.5927379, 0.897479400, 0.897479400]
C₁ = [6.00069867e-3, 5.2799261e-3, 5.48041129e-3, 4.67914826e-3, 0.001882178]
C₂ = [2.00179144e-2, 1.42382647e-2, 1.47994281e-2, 1.35120631e-2, 0.008951888]
C₃ = [103.560653, 325.017834, 402.89514, 97.9340025, 566.13559]
for i in eachindex(B₁)
    n = RI.sellmeier([B₁[i], B₂[i], B₃[i], C₁[i], C₂[i], C₃[i]], λ)
    plot!(plt, λ.*1e3, real.(n), label=lg[i]);
end
xaxis!("Wavelength [nm]")
yaxis!("Sellmeier index of refraction")
gui()
```

![Sellmeier](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/RI-tests/Sellmeier.png "Sellmeier Eq")

### Drude-Lorentz model

The Drude-Lorentz dispersion model is tested for several materials, taken the values from [here](https://www.horiba.com/fileadmin/uploads/Scientific/Downloads/OpticalSchool_CN/TN/ellipsometer/Lorentz_Dispersion_Model.pdf):

**AlGaN**
```julia
ħω = 0.6:0.01:4
x = [
     [1.0], # ϵinf
     [1.0, 13.7, 7.22, 0.127], # f1, ħωₚ1, ħω₀1, Γ1
]
n = RI.drudelorentz(x, ħω)
plot(ħω, [real.(n) imag.(n)], label=["n = ℜ{N}" "k = ℑ{N}"], line=([:solid :dashdot]))
xaxis!("Energy [eV]")
yaxis!("Drude-Lorentz AlGaN index of refraction")
gui()
```

![DrudeLorentz AlGaN](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/RI-tests/DrudeLorentzAlGaN.png "DrudeLorentz AlGaN")

**SiO2**
```julia
ħω = 0.6:0.01:5
x = [
     [1.0], # ϵinf
     [1.0, 12.7, 12, 0.1], # f1, ħωₚ1, ħω₀1, Γ1
]
n = RI.drudelorentz(x, ħω)
plot(ħω, [real.(n) imag.(n)], label=["n = ℜ{N}" "k = ℑ{N}"], line=([:solid :dashdot]))
xaxis!("Energy [eV]")
yaxis!("Drude-Lorentz SiO2 index of refraction")
gui()
```

![DrudeLorentz SiO2](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/RI-tests/DrudeLorentzSiO2.png "DrudeLorentz SiO2")

**CuPc**
```julia
ħω = 0.6:0.01:5
x = [
     [1.8], # ϵinf
     [1.34, 1.686, 1.686, 0.31], # f1, ħωₚ1, ħω₀1, Γ1
     [0.152, 3.541, 3.541, 0.292], # f2, ħωₚ2, ħω₀2, Γ2
]
n = RI.drudelorentz(x, ħω)
plot(ħω, [real.(n) imag.(n)], label=["n = ℜ{N}" "k = ℑ{N}"], line=([:solid :dashdot]))
xaxis!("Energy [eV]")
yaxis!("Drude-Lorentz CuPc index of refraction")
gui()
```

![DrudeLorentz CuPc](https://github.com/lnacquaroli/ThinFilmsTools.jl/blob/master/examples/4wiki/RI-tests/DrudeLorentzCuPc.png "DrudeLorentz CuPc")