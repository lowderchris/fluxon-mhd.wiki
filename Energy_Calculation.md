# Energy Calculation
Finding the energy of your world
================================

For a given world ($a) that has been relaxed, to print out the total energy:

`$a->update_force();`
`p $a->energy;`

To print out the energy of a given vertex (say vertex \#2202):

`p $a->vertex(2202)->{energy};`

<b>NOTE:</b> The energy printed out is not the physical energy, but it can easily be converted into ergs. We use the following formula to calculate the energy for each vertex

![E_v \approx \frac{ds}{8\pi}\sum \frac{\Phi_v^2}{A_v}](images/math/582a9ce90495e6bea41f43bc6d54ef0a.png)

However, at the moment, all magnetic fluxes are equal to one. To convert to physical energy, you need to find what the magnetic flux is supposed to be. If you used [[Hilbert|User_Manual:_Code:_Misc:_fluxon_placement_hilbert]] or [[Floyd-Steinberg|User_Manual:_Code:_Misc:_fluxon_placement_fs]] dithering to place your fluxons, then the procedure is rather simple. First, find the total magnetic flux into the area where you placed your fluxons, and add it to the total magnetic flux out of the area. Take this total unsigned flux value and divide it by the number of fluxons you have in your world (don't include the negatively labeled fluxons). This will be roughly equivalent to the magnetic flux in each fluxon. Convert the energy you got from the code by multiplying it by the square of the magnetic flux in each fluxon.

Calculating the energy in FLUX
==============================

The energy calculation is done in two different ways, depending on if the `e_simple2` or the `e_open` force law is used. We don't recommend using the `e_simple` law. The give the same answer if the system doesn't have any (or has very few) open vertices.

`e_simple2` only accounts for the energy in vertices with closed Voronoi cells. `e_open` does a finite integral to also account for some of the energy in open vertices.

### e_simple2

This method of energy calculation works by flux equipartition. That is to say, that we assume that the total magnetic flux ![\Phi](images/math/a18cef03d985d4d714f4d61ade8c30fa.png), in the cell is divided into each of the triangles and the amount of flux ![\phi_i](images/math/ebf8a861726e14c55dfd5293a11e9d85.png), is proportional to the angle, ![a_i](images/math/23964da68639b41804773393e0ad820c.png), of the triangle.

[[images/Closed_voronoi.png]]

The energy contained in a given magnetic field (uniform) is

![E=\frac{VB^2}{8\pi}=\frac{l\Phi^2}{8\pi A}](images/math/f2284033e03051973e948c37fb74d83e.png)

So the total energy of the vertex is given by

![E_v = \frac{ds}{8\pi}\sum \frac{\Phi^2 \left( \frac{a_i}{2\pi} \right)^2 }{A_i}](images/math/ec08ef0edf94a07e77a40505d0848e21.png)

### e_open

`e_open` is a more rigorous treatment of the energy, and accounts for some of the energy in vertices with open Voronoi cells.

We need to be able to derive an expression for the magnetic field strength as a function of angle

![B=\frac{d\Phi}{dA}=\frac{d\Phi}{d\theta}\frac{d\theta}{dA}](images/math/01876b8a41397e738adac51e7428b5ce.png)

We do this because ![d\Phi \over d\theta](images/math/b4ab8b00c77c29883e49e80507605137.png) is a constant due to the equi-angular flux partition:

![d\Phi=\frac{\Phi}{2\pi}d\theta](images/math/2e249998408db27c06cb7566c5e541ec.png)

Now we need to calculate ![dA \over d\theta](images/math/ab258ae2952bdcafa7ffe37f090f7de5.png). From the figure [[images/Energy.png]] we have

![r=\frac{r_{o}}{\cos\theta}](images/math/6ccf9e42b9ae32dd815a53b8366c7554.png)

The formula for the area of the shaded triangle is the basic formula where the base is the arclength, ![rd\theta](images/math/a97ac7e3c36ab1a892f9a207c635a042.png) and the height is r.

![dA=\frac{1}{2}bh=\frac{1}{2}rrd\theta=\frac{r_{o}^{2}}{2\cos^{2}\theta}d\theta](images/math/5c25a09a4102bccc45e1bc0aa0bfe498.png)

Putting this into the formula for the magnetic field strength, we get

![B=\frac{\Phi}{2\pi}\frac{2\cos^{2}\theta}{r_{o}^{2}}=\frac{\Phi\cos^{2}\theta}{\pi r_{o}^{2}}](images/math/c895dde0ef82df970930d798daa03ea6.png)

So the energy of a given Voronoi triangle is

![E_{i}=\frac{s}{8\pi}\int B^{2}d^{2}A=\frac{s}{8\pi}\int\int B^{2}r'dr'd\theta=\frac{s\Phi^{2}}{8\pi^{3}r_{o}^{4}}\int\int_{0}^{r}\cos^{4}\theta\, r'dr'd\theta](images/math/cd34144144ba91dd5e0c2599e883d3bf.png)

![E_{i}=\frac{s\Phi^{2}}{8\pi^{3}r_{o}^{4}}\int\frac{r^{2}}{2}\cos^{4}\theta\, d\theta=\frac{s\Phi^{2}}{16\pi^{3}r_{o}^{2}}\int\cos^{2}\theta\, d\theta](images/math/cddd87bd1d6758970b994936c5c201b4.png)

![E_{i}=\frac{s\Phi^{2}}{32\pi r_{o}^{2}}\left(\theta+\cos\theta\sin\theta\right)_{\theta_{1}}^{\theta_{2}}](images/math/ab8b7d223a53211c198bad7542e7dd59.png)

This method now accounts for much of the energy in the open part of the Voronoi cell. Note though, that it does not account for the part that is not shaded.
