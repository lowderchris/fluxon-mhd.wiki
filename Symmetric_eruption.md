---
title: Symmetric eruption
permalink: /Symmetric_eruption/
---

Kickoff discussion 15-Nov-2007
==============================

Present: Spiro, Etienne, Craig, Laurel

Demo images from Laurel:

[200px](/Image:_symmetric-demo "wikilink")[200px](/Image:_symmetric-demo-side "wikilink")

2nd discussion 4-Dec-2007
=========================

Initial images from Laurel:

[200px](/Image:symmetry_1.png "wikilink") [200px](/Image:symmetry_2.png "wikilink") [200px](/Image:symetry_plot.gif "wikilink")

Goals
-----

Compare ideal behavior of these axisymmetric fields with the reconnective behavior.

Techniques
----------

Spiro wants to deliver a background plane with a circular negative spot on it, and a surrounding circular positive spot. We dither field lines onto the spot.

Background field in the Spiro simulations is uniform -- hard to do with current fluxon code. (Additional photospheric condition needs to be spliced into the code).

Previous run with ARMS
======================

Initial Magnetic configuration
------------------------------

[thumb|300px|Figure 2.1: Initial axisymmetric topology](/Image:_Topo_conf_init_ARMS.gif#fileÃ¢â¬Å½ "wikilink")

The magnetic field configuration is given by a vertical uniform field and the field due to a vertical magnetic dipole located under the bottom boundary. The resulting field is axi-symmetric about the dipole axis and is given by:

\(B_x(x,y,z) =\frac{\mu_0 m_0}{4\pi} \frac{3(z-z_0)x}{(x^2 +y^2 + (z-z_0)^2)^{5/2}}\)

\(B_y(x,y,z) =\frac{\mu_0 m_0}{4\pi} \frac{3(z-z_0)y}{(x^2 +y^2 + (z-z_0)^2)^{5/2}}\)

\(B_z(x,y,z) =\frac{\mu_0 m_0}{4\pi} \frac{2(z-z_0)^2-(x^2+y^2)}{(x^2 +y^2 + (z-z_0)^2)^{5/2}} - B_v.\)

With \(B_v (=1)\) the uniform background field , \(m_0 (=25)\) the magnetic dipole strength and \(z_0 (=-1.5)\) the depth of the dipole (located below the bottom surface) and \(\mu_0(=4\pi)\). The corresponding topology is illustrated in Fig. 2.1.

The superposition of the uniform negative vertical magnetic field and the positive dipole field produces a magnetic null point positioned along the symmetry axis at height:

\(z_n=(\mu_0 m_0/2\pi B_v)^{1/3}+z_0 \approx 2.2\)

For the simple fields assumed here, the fan surface is a section of a sphere. The intersection of the fan with the bottom boundary, therefore, is simply a circle of radius \(r_F = 3.7\). Within this circle, the net magnetic flux is precisely zero, since all field lines inside the fan close back to the solar surface. Outside of this circle, all field lines are open.

Bottom boundary constraint
--------------------------

[thumb|300px|Figure 2.2: Bottom boundary cut of the magnetic profile and of the rotation rate](/Image:_Driving_profile.jpg "wikilink")

The bottom boundary is assumed to be line-tied, with the tangential velocity \(\vec v_\perp(x,y,z=0)\) given by:

\(\vec v_\perp = v_0  f(t) k_B \frac{B_r-B_l}{B_z}\tanh \left(k_B\frac{B_z-B_l}{B_r-B_l}\right)\hat z \times \nabla B_z\) with \(\quad f(t)=\frac{1}{2}\left[1-\cos\left(2\pi\frac{t-t_l}{t_r-t_l}\right)\right]\)

for \(t \in [t_l,t_r]\) and \(B_z \in [B_l,B_r]\) with \(v_0 (=3.7 \times 10^{-5})\) and \(k_B=15\). The magnitude of the twisting motion is assumed to vanish at all other times and surface locations. We set \(t_l=100\) and \(t_r=1100\), to allow a brief period of relaxation of the initial state before switching on the motions. The cosine time profile allows a gradual acceleration from rest and deceleration to rest of the imposed flows. We also set \(B_l=0.1\) and \(B_r=13\), so that only the positive polarity flux is rotated. The resultant spatial profile has an approximately solid-body rotation of the positive flux near the axis, with a smooth but steep falloff to zero near the polarity inversion line, as shown in Fig. 2.2 . Our objective is to accumulate slowly a large amount of free energy in the magnetic field, while delaying as long as possible the buildup of strong currents near the fan surface. The maximum velocity of the imposed twisting motions is about 1% of the local AlfvÃÂ©n speed.

Other boundary conditions
-------------------------

The top boundary is open (no gradients though!) and the sides boundaries are reflecting boundaries with null gradients of the variables.

System evolution
----------------

[thumb|right|400px|Figure 2.3: White field lines: open field. Blue field lines: closed field. Yellow isosurface: density](/Image:Evolution_system_ARMS.jpg "wikilink")

The magnetic evolution is shown in Fig. 2.3. The temporal variation of the total magnetic energy is presented in Fig. 2.4 .

[thumb|left|400px|Figure 2.4: Variation of the magnetic and kinetic energies within the numerical domain.](/Image:Evol_Energy_ARMS.jpg "wikilink")

Non-axisymmetric Magnetic configuration
---------------------------------------

The coronal (open field) is now tilted with an angle \(\theta\) with the vertical axis \(z\)

\(B_x(x,y,z) =\frac{\mu_0 m_0}{4\pi} \frac{3(z-z_0)x}{(x^2 +y^2 + (z-z_0)^2)^{5/2}} + B_v \sin(\theta)\)

\(B_y(x,y,z) =\frac{\mu_0 m_0}{4\pi} \frac{3(z-z_0)y}{(x^2 +y^2 + (z-z_0)^2)^{5/2}}\)

\(B_z(x,y,z) =\frac{\mu_0 m_0}{4\pi} \frac{2(z-z_0)^2-(x^2+y^2)}{(x^2 +y^2 + (z-z_0)^2)^{5/2}} - B_v\cos(\theta).\)

I have used differnt values for \(\theta \in [10;30]\) . A good start would be \(\theta =15\).

Simulations with FLUX
=====================

Progress
--------

[200px|Figure 3.1 (a): 500 fluxons with a radius of 8. Fully relaxed.](/Image:_500-top "wikilink") [200px|Figure 3.1 (b): 500 fluxons with a radius of 8. Fully relaxed.](/Image:_500-side "wikilink")

[200px|Figure 3.2 (a): 200 fluxons, uniform Bz, fully relaxed.](/Image:_200-unif-side "wikilink") [200px|Figure 3.2 (b): 200 fluxons, uniform Bz, fully relaxed.](/Image:_200-unif-top "wikilink")

LR 1/9/08: So far I have been able to set up and relax the system. I have tried it with a system of radius 8 with 100 and 500 fluxons. In each case the result is essentially the same and looks fine (image below for the 500 case). I was a little worried about the open field though. It looked rather splayed for a field that was supposed to be straight. So I tried a system of uniform field, the same size, with 200 fluxons. Indeed the field is splayed. I am not sure if this splay is too great for the purposes of this project. If it is, we will need to modify the code to support two closed boundaries and an open boundary (closed on the bottom and sides of a cylinder, open on the top). This might help to straighten the external field if we need it.

LR 1/15/08: Rotation code works, need to do some long-run tests.

Hemispherical Simulation
------------------------

For this simulation, I used 600 fluxons. The base was 15 units in radius and the height was also 15 units. The system rotated until it opened through the boundary. It stayed essentially symmetrical the whole time. Note that this was before we figured out the time glitch, so the times here don't correspond to the same as in the ARMS simulations.

conclusion: the hemispherical boundary did not provide enough of a vertical field to initiate symmetry breaking, try a cylindrical boundary.

[200px](/Image:600_hem_start.png "wikilink") [200px](/Image:600_hem_end.png "wikilink") [200px](/Image:600_hem_energy.jpg "wikilink")

[Media:hemisphere_top.mov](/Media:hemisphere_top.mov "wikilink")

[Media:hemisphere_side.mov](/Media:hemisphere_side.mov "wikilink")

Vertical Cylinder
-----------------

radius=12

height=50

number of fluxons=250

The times do correspond to the ARMS simulations. The simulation appears to be on the verge of 'kinking', but it is at time=1150 so it is at a lull in turning, so it may take another day to see the results.

[200px](/Image:250_vert_side_early.png "wikilink") [200px](/Image:250_vert_side_middle.png "wikilink") [200px](/Image:250_vert_energy.jpg "wikilink") [200px](/Image:time_vs_turn.jpg "wikilink")

[Media:vert_cyl_side_to920.mov](/Media:vert_cyl_side_to920.mov "wikilink")

[Media:vert_cyl_top_to920.mov](/Media:vert_cyl_top_to920.mov "wikilink")

[Media:vert_cyl_top_900to1180.mov](/Media:vert_cyl_top_900to1180.mov "wikilink")

Tilted Cylinder
---------------

angle=15 degrees

radius=12

height=50

number of fluxons=250

I believe that the simulation has 'kinked' already, but again is in a twisting lull. Hopefully we will see more definitive results soon.

[200px](/Image:250_15deg_side_early.png "wikilink") [200px](/Image:250_15deg_side_middle.png "wikilink") [200px](/Image:250_15deg_side_middle_zoomout.png "wikilink") [200px](/Image:250_15deg_energy.jpg "wikilink")

[Media:15deg_cyl_top_to1180.mov](/Media:15deg_cyl_top_to1180.mov "wikilink")

[Media:15deg_cyl_side_to1180.mov](/Media:15deg_cyl_side_to1180.mov "wikilink")