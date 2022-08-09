
It is a 2D MHD problem that first studied by [Orszag & Tang(1998)](https://doi.org/10.1017/S002211207900210X). 
It studied the behavior of a rotating conducting fluid under a periodically perturbed magnetic field. We follow the standard setting of the O-T vortex and perform the simulation using Scorpio. The initial setting is shown below (identical to [Philip (2004)](https://www.astro.princeton.edu/~jstone/Athena/tests/orszag-tang/pagesource.html)).

<div align="center">

| Parameter | Setting | Parameter | Setting |
|:---:|:---:|:---:|:---:|
| ![x] | [0, 1] | ![y] | [0, 1] |
| ![Nx] | 401 | ![Ny] | 403 |
| ![Gamma] | 5/3 | CFL | 0.4 |
| Solver    | HLLD | Flux-limiter | minmod |
| ![tend] | 10 | ![rho0] | ![25/(36\pi)] |
| ![P0] | ![5/(12\pi)] | ![B0] | ![1/(4\pi)] |
</div>

Here ![x], ![y] are the dimension of the simulation domain, ![Nx], ![Ny] are the resolution of the boxes. The HLLD solver is applied for the Riemann problem, and the minmod flux limiter is used to ensure the TVD properties. The test case end at ![tend]
and the adiabatic fluid is initially uniform with density ![rho0] and pressure ![P0]. The initial velocity and magnetic field are described by the following equations.

<div align="center">

![eq1]
<br>

![eq2]

</div>

Where ![vx], ![vy] are the and ![x], ![y] components of velocity, ![Bx], ![By] are the ![x] and ![y] magnetic fields vectors and ![B0] is the magnitude the magmatic field. 

<p align="center">
    <img src="./images/03-orszag-tang-vortex.png" width="800px" />
    <p align="center">Result of the Orszag-Tang vortex, simulated with Scorpio</p>
</p>

The simulation finished normally, and the result is comparable with other experiments ([Philip (2004)](https://www.astro.princeton.edu/~jstone/Athena/tests/orszag-tang/pagesource.html), [Dai & .Woodward (1998)](https://doi.org/10.1006/jcph.1998.5944)).

[x]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=x
[y]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=y
[Nx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_x
[Ny]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_y
[vx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_x
[vy]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_y
[Bx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=B_x
[By]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=B_y
[Gamma]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\gamma
[r0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=r_0
[B0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=B_0
[rho0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho_0
[tend]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=t_{end}
[P0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P_0
[eq1]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_x=-\sin(2\pi%20y)\qquad%20v_y=\sin(2\pi%20x)
[eq2]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=B_x=-B_0\sin(2\pi%20y)\qquad%20B_y=B_0\sin(4\pi%20x) 
[25/(36\pi)]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=25/(36\pi)
[5/(12\pi)]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=5/(12\pi)
[1/(4\pi)]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=1/(4\pi)