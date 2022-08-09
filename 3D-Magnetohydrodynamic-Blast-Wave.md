The MHD blast wave was computed by numerous authors, we performed the test case following the same setting in [Gardiner & Stone (2008)](https://arxiv.org/pdf/0712.2634.pdf) using Scorpio. The test case is similar to the [2D HD blast wave](../02-2d-hd-blast-wave) problem under low $\beta$
ambient medium. The simulation setting is summarized in the following table.

<div align="center">

| Parameter | Setting | Parameter | Setting |
|:---:|:---:|:---:|:---:|
| ![x], ![y], ![z] | [-0.5, 0.5] | ![Nx], ![Ny], ![Nz] | 200 |
| ![Gamma] | 5/3 | CFL | 0.4 |
| Solver| HLLD | Flux-limiter | minmod|
| ![tend] | 0.02 | ![r0] | 0.125|
| ![B] | ![Bvec]|
</div>

Here ![x], ![y], ![z] are the dimension of the simulation domain, ![Nx], ![Ny], ![Nz] are the number of grid cells in the corresponding directions. In the initial condition, the pressure inside radius ![rleqr0] is ![P=100], while ![P=1] outside radius ![r>r0]. Below is the density at the last snapshot along the slice of ![y=0] plane, similar features as Figure 8 of [Gardiner & Stone (2008)](https://arxiv.org/pdf/0712.2634.pdf) are captured by Scorpio. A shell of a fast and weakly compressive shot dominated by the magnetic field radiating outward is clearly shown. Besides, at the two ends of the sphere parallel to the magnetic field, dense shells propagate parallel to the field direction separating the cold surrounding gas and interior hot gas are also shown by the two red crescents.

<p align="center">
    <img src="./images/04-3d-mhd-blast-wave.png" width="800px" />
<p align="center">Result of the 2D MHD blast wave, simulated with Scorpio.</p>



[x]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=x
[y]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=y
[z]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=z
[Nx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_x
[Ny]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_y
[Nz]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_z
[Gamma]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\gamma
[r0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=r_0
[r1]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=r_1
[v0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_0
[rho0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho_0
[tend]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=t_{end}
[P]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P
[B]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\vec{B}
[Bvec]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=(10/\sqrt{2},0,10/\sqrt{2})
[rleqr0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=r\leq%20r_0
[r>r0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=r>r0
[rho=10]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho=10
[Bvec]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=(10/\sqrt{2},0,10/\sqrt{2})
[P=100]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P=100
[P=1]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=P=1
[y=0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=y=0