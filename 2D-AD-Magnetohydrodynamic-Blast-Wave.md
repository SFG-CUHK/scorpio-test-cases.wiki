Two-fluid MHD was introduced by [Tilley & Balsara (2008)](https://academic.oup.com/mnras/article/389/3/1058/1016391?login=true) with isothermal two-fluid MHD, and the adiabatic version in [Tilley, Balsara & Meyer (2012)](https://www.sciencedirect.com/science/article/pii/S1384107611001321?via%3Dihub). It studied the behavior of the spherical blast wave triggered by the high uniform density region within a radius ![r] and propagate radially outward. Below are the initial conditions of the simulation setting.

<div align="center">

| Parameter | Setting | Parameter | Setting |
|:---:|:---:|:---:|:---:|
| ![x], ![y]  | [0.1 x 0.1] | ![Nx], ![Ny] | 400 |
| ![Gammai] | 5/3 | ![Gamman] | 1.4 |
| ![rhoiin] | 0.0126 | ![rhoiout] | 0.00126 |
| ![rhonin] | 10 | ![rhonout] | 0.1 |
| ![pnin] | 4347.8 | ![pnout] | 4.3478 |
| ![piin] | 0.43478 | ![piout] | 4.3478 x 10<sup>-4</sup> |
| ![mui] | 29.0 | ![mun] | 2.3 |
| ![r] | 0.1 | ![alphaAD] | 3.5468 x 10 <sup>-2</sup>|
| ![B]| ![0,sqrt8] | ![vi], ![vn] | 0 |
| CFL![i] | 0.2 | CFL![n] | 0.2 |
| Solver![i] | HLLMHD| Solver![n] | HLLCHD |
| ![tend] | 0.006 | | |
</div>


Below is the output of the code. Figure 1 shows the density of ions (left) and neutrals (right). Figure 2 shows the cross-section along the x-direction of density (left) and velocity (right) of the two types of fluids. Similar result compares with Figure 5 & Figure 6 (c, f) of [Tilley, Balsara & Meyer (2012)](https://www.sciencedirect.com/science/article/pii/S1384107611001321?via%3Dihub). 

<p align="center">
<img src="./images/07-density_ion_contour.png" width="45%" /><span> </span><img src="./images/07-density_neutral_contour.png" width="45%" />
<p align="center">Figure 1. Result of the 2D AD MHD blast wave, simulated with Scorpio.</p>

<p align="center">
<img src="./images/07-density.png" width="45%" /><span> </span><img src="./images/07-velocity.png" width="45%" />
<p align="center">Figure 2. Result of the 2D AD MHD blast wave, simulated with Scorpio.</p>

[i]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=_i
[n]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=_n

[x]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=l_x
[y]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=l_y
[r]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=l_r

[Nx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_x
[Ny]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_y

[vi]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_i
[vn]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_n

[Gammai]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\gamma_i
[Gamman]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\gamma_n

[rhoiin]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho_{ion,%20in}
[rhoiout]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho_{ion,%20out}

[rhonin]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho_{neutral,%20in}
[rhonout]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho_{neutral,%20out}

[piin]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P_{ion,%20in}
[piout]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P_{ion,%20out}

[pnin]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P_{neutral,%20in}
[pnout]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P_{neutral,%20out}

[alphaAD]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\alpha_{AD}
[tend]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=t_{end}

[mui]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\mu_i
[mun]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\mu_n

[B]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\bec{B}
[0,sqrt8]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=[0,\sqrt{2}]

<!-- Different between magnetic field strength? -->

