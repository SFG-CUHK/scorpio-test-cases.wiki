Double Mach reflection is a stand test case for 2D HD simulation. It was first described by <a href="https://www.sciencedirect.com/science/article/pii/0021999184901426">PaulWoodward (1984)</a> to verify the robustness of the hydrodynamic numerical scheme and is generally being used in the fluid simulation community (
<a href="https://www.astro.princeton.edu/~jstone/Athena/doxygen/html.with_source/dmr_8c.html">Athena++</a>, 
<a href="http://plutocode.ph.unito.it/Doxygen/Test_Problems/_h_d_2_mach___reflection_2init_8c.html">PLUTO</a>, etc). 
It describes the picture when the shock wave interacts with the boundary at a certain angle.

We performed the test case using Scorpio hydrodynamic module with the generally acknowledged setting.

<div align="center">

| Parameter | Setting | Parameter | Setting |
|:---:|:---:|:---:|:---:|
| ![lx]  | 3.25 | ![ly] | 1.00 |
| ![Nx] | 520 | ![Ny] | 160 |
| ![Gamma] | 1.4 | CFL | 0.7 |
| Solver| HLLC| Flux-limiter| minmod|
| ![tend] | 0.2 | | 
</div>

Here ![lx], ![ly] are the length of the simulation domain, ![Nx], ![Ny] are the resolution of the boxes, ![Gamma] is the adiabatic gamma and CFL
is the Courant number. The HLLC solver is applied for the Riemann problem, and the minmod flux limiter is used to ensure the TVD properties. The test case end at ![tend], the initial density and velocity field are set below. The initially static gas is filled with density = 1.4, and energy density = 2.5. On top of that, starting from ![x=1/6], a shock with Mach number ![M=10] and density ![den=8] is propagating with ![theta]. The result is shown in the figure below.

<p align="center">
<img src="./images/01-double-mach-reflection.png" width="800px" />
<p align="center">Figure 1. Result of the double Mach reflection, simulated with Scorpio</p>
</p>

The simulation result is expected, and the features of the double Mach reflection problem are well resolved by Scorpio (<a href="https://arxiv.org/pdf/1404.6510.pdf">Friedmann 2014</a>). 


[lx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=l_x
[ly]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=l_y
[Nx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_x
[Ny]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_y
[Gamma]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\gamma
[tend]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=t_{end}
[t=0.2]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=t=0.2
[x=1/6]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=x=1/6
[M=10]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=M=10
[theta]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\theta=-30^\circ
[den=8]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho=8