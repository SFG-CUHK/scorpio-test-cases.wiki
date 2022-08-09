The ion-neutral C-shock was presented by [Wardle (1990)](https://ui.adsabs.harvard.edu/abs/1990MNRAS.246...98W/abstract), [Tóth (1994)](https://articles.adsabs.harvard.edu/pdf/1994ApJ...425..171T) and used as a test case problem for two-fluid codes in  [Tóth (1994)](https://articles.adsabs.harvard.edu/pdf/1994ApJ...425..171T), [Tilley & Balsara (2008)](https://academic.oup.com/mnras/article/389/3/1058/1016391?login=true), etc. The problem initially consists of uniform profile of both ion and neutral flow within a one-dimensional grid. One end of the grid is a reflecting boundary, while the other end used an inflow boundary condition. The fluids (and the inflow) flows toward the reflective boundary with a supersonic speed, and sup-Alfvenic for the ions, and result in a continuous (C) type shock at the reflective boundary. Below is the initial conditions of the simulation.

 

<div align="center">

| Parameter | Setting | Parameter | Setting |
|:---:|:---:|:---:|:---:|
| ![lx]  | 0.02 | ![Nx] | 512 |
| ![Gammai] | 5/3 | ![Gamman] | 1.0001 |
| ![rhoi] | 0.0074 | ![rhon] | 3.45|
| CFL![i] | 0.6 | CFL![n] | 0.6 |
| ![B]| 0.344 | ![vi], ![vn] | -2.2605 |
| Solver![i] | HLLMHD| Solver![n] | HLLCHD |
|Flux-limiter| minmod| ![tend] | 0.01636 | | 
</div>


Below is the density profile of the simulation compare with [Tilley & Balsara (2008)](https://academic.oup.com/mnras/article/389/3/1058/1016391?login=true).

<p align="center">
    <img src="./images/06-c-shock-instability.png" width="50%" />

</p>

<p align="center">
Result of the C-shock, simulated with Scorpio. 
</p>


[lx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=l_x
[Nx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_x
[Gammai]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\gamma_i
[Gamman]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\gamma_n
[i]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=_i
[n]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=_n
[rhoi]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho_i
[rhon]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho_n
[vn]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_n
[vi]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_i
[B]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\vec{B}
[tend]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=t_{end}