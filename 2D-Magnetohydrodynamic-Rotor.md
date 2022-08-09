The rotor problem is one of the standard problems to test the propagation of Alfven waves with a strong torsional component and is closely related to star formation. It was first published by [Balsara and Spicer, 1999(https://ui.adsabs.harvard.edu/abs/1999JCoPh.149..270B/abstract). The parameters of the test case are listed below.

<div align="center">

| Parameter | Setting | Parameter | Setting |
|:---:|:---:|:---:|:---:|
| ![x], ![y] | [0, 1] | ![Nx], ![Ny] | 201 |
| ![Gamma] | 1.4 | CFL | 0.4 |
| Solver| HLLD | Flux-limiter | minmod|
| ![tend] | 0.15 | ![P] | 1 |
| ![B] | ![Bvec]| ![r0] | 0.1 |
| ![r1] | 0.115 | ![v0] | 2 | 
</div>

Where ![x], ![y] are the dimension of the domain, ![Nx], ![Ny] are the number of cells in the two directions. The initial magnetic field is uniform following ![B]. The density and velocity of the gas are separated into three layers.

1. Core of the rotor, ![rleqr0]:
    - density ![rho=10]
    - ![x]-velocity ![vx1]
    - ![y]-velocity ![vy1]

<br>

2. Outer shell of the rotor, ![r0<r<r1]: 
    - density ![rho=1+9fr]
    - ![x]-velocity ![vx2]
    - ![y]-velocity ![vy2]

<br>

3. Ambient fluid,![rgeqr1]:
    - density ![rho=1]
    - velocity ![vx=vy=0]

Where ![fr] The dense rapidly spinning cylinder (the rotor) locates at the center of ambient fluid. The rapidly spinning rotor cases torsional Alfven waves to be launched into the ambient fluid. The magnetic field around the rotor is strong enough and the high magnetic pressure around the rotor compresses the fluid in the rotor, thus giving an oblong shape. Torsional Alfven waves transfer angular momentum from the rotor to the ambient fluid as shown in the figure below.

<p align="center">
<img src="./images/05-2d-mhd-rotor.png" width="800px" />
<p align="center">Result of the 2D MHD rotor, simulated with Scorpio.</p>

The result is comparable to [Balsara and Spicer, 1999](https://ui.adsabs.harvard.edu/abs/1999JCoPh.149..270B/abstract), and the [FLASH](https://flash.rochester.edu/site/flashcode/user_support/flash_ug_devel/node185.html) test case.

[x]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=x
[y]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=y
[Nx]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_x
[Ny]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=N_y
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
[r0<r<r1]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=r_0<r<r_1
[rgeqr1]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=r\geq%20r_1
[rho=10]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho=10
[rho=1+9fr]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho=1+9f(r)
[rho=1]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=\rho=1
[vx1]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_x=-v_0(y-0.5)/r_0 
[vy1]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_y=v_0(x-0.5)/r_0
[vx2]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_x=-f(r)v_0(y-0.5)/r_0 
[vy2]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_y=f(r)v_0(x-0.5)/r_0
[vx=vy=0]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=v_x=v_y=0
[fr]: http://chart.apis.google.com/chart?cht=tx&chf=bg,s,00000000&chco=808080&chl=f(r)=(r_1-r)/(r-r_0)