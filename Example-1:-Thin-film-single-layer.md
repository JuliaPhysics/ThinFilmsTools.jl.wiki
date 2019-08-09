Last Update: Aug 9, 2019<br>

Here we will calculate the spectra of a single layer of $SnO_2$ deposited onto a silicon wafer, defining three different layers plus the incident and emergent media.

using Plots, LaTeXStrings
pyplot(reuse=false, grid=false)
closeall()
include("ThinFilmsTools.jl")
using Main.ThinFilmsTools
include("RIdb.jl") # collection of refractive indexes data
using Main.RIdb: sno2f, air, silicon