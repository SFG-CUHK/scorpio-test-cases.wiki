Follow the test case in [Skinner & Ostriker (2010)](https://iopscience.iop.org/article/10.1088/0067-0049/188/1/290/meta) and [Gardiner & Stone (2008)](https://arxiv.org/pdf/0712.2634.pdf), we investigate a 2D circular shock wave with setting similar to [Skinner & Ostriker (2010)](https://iopscience.iop.org/article/10.1088/0067-0049/188/1/290/meta).

<div align="center">

| Parameter | Setting | Parameter | Setting |
|:---:|:---:|:---:|:---:|
| ![x] | [-0.5, 0.5] | ![y] | [-0.75, 0.75] |
| ![Nx] | 800 | ![Ny] | 1200 |
| ![Gamma] | 5/3 | CFL | 0.4 |
| ![r0] | 0.1 | ![rho0] | 1 |
| Solver | HLLC| Flux-limiter| minmod|
| ![tend] | 0.2 | |
</div>

We increase the simulation resolution to ![800x1200] from ![200x300] in [Skinner & Ostriker (2010)](https://iopscience.iop.org/article/10.1088/0067-0049/188/1/290/meta). In the initial conditions, the pressure of gas within radius ![r0] is ![P=10], while ![P=0.1] for the background gases and the density of the gas is ![rho0] uniformly in the whole domain. The hot gas inside the ![r<r_0] the region will result in a circular blast wave radiating outward. Below are the plots of the last snapshot calculated by Scorpio.

<div align="center">

| <p align="center">(a) Density of the box at the end of the simulation</p> | <p align="center">(b) Radial density and velocity profile of the same snapshot</p> |
| :---: | :---: |
| <img src="./images/02-hd-blast-wave.png" width="400px"/> | <img src="./images/02-hd-blast-wave-profile.png" width="400px" /> |

<p align="center">Result of the 2D hydrodynamic blast wave, simulated with Scorpio.</p>
</div>
       

The result are comparable to Figure 5 & 6 in [Skinner & Ostriker (2010)](https://iopscience.iop.org/article/10.1088/0067-0049/188/1/290/meta).

[x]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=x
[y]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=y
[Nx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_x
[Ny]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_y
[Gamma]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\gamma
[r0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=r_0
[rho0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho_0
[tend]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=t_{end}
[P=10]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P=10
[P=0.1]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P=0.1
[r<r_0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=r<r_0
[800x1200]:  http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=800\times1200
[200x300]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=200\times300