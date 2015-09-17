---
title: Energy Calculation
permalink: /Energy_Calculation/
---

Finding the energy of your world
================================

For a given world ($a) that has been relaxed, to print out the total energy:

`$a->update_force();`
`p $a->energy;`

To print out the energy of a given vertex (say vertex \#2202):

`p $a->vertex(2202)->{energy};`

<b>NOTE:</b> The energy printed out is not the physical energy, but it can easily be converted into ergs. We use the following formula to calculate the energy for each vertex

\(E_v \approx \frac{ds}{8\pi}\sum \frac{\Phi_v^2}{A_v}\)

However, at the moment, all magnetic fluxes are equal to one. To convert to physical energy, you need to find what the magnetic flux is supposed to be. If you used [Hilbert](/User_Manual:_Code:_Misc:_fluxon_placement_hilbert "wikilink") or [Floyd-Steinberg](/User_Manual:_Code:_Misc:_fluxon_placement_fs "wikilink") dithering to place your fluxons, then the procedure is rather simple. First, find the total magnetic flux into the area where you placed your fluxons, and add it to the total magnetic flux out of the area. Take this total unsigned flux value and divide it by the number of fluxons you have in your world (don't include the negatively labeled fluxons). This will be roughly equivalent to the magnetic flux in each fluxon. Convert the energy you got from the code by multiplying it by the square of the magnetic flux in each fluxon.

Calculating the energy in FLUX
==============================

The energy calculation is done in two different ways, depending on if the `e_simple2` or the `e_open` force law is used. We don't recommend using the `e_simple` law. The give the same answer if the system doesn't have any (or has very few) open vertices.

`e_simple2` only accounts for the energy in vertices with closed Voronoi cells. `e_open` does a finite integral to also account for some of the energy in open vertices.

### e_simple2

This method of energy calculation works by flux equipartition. That is to say, that we assume that the total magnetic flux \(\Phi,\) in the cell is divided into each of the triangles and the amount of flux \(\phi_i,\) is proportional to the angle, \(a_i,\) of the triangle.

[thumb|200 px|right|closed Voronoi cell](/Image:closed_voronoi.png "wikilink")

The energy contained in a given magnetic field (uniform) is

\(E=\frac{VB^2}{8\pi}=\frac{l\Phi^2}{8\pi A}\)

So the total energy of the vertex is given by

\(E_v = \frac{ds}{8\pi}\sum \frac{\Phi^2 \left( \frac{a_i}{2\pi} \right)^2 }{A_i}\)

### e_open

`e_open` is a more rigorous treatment of the energy, and accounts for some of the energy in vertices with open Voronoi cells.

We need to be able to derive an expression for the magnetic field strength as a function of angle

\(B=\frac{d\Phi}{dA}=\frac{d\Phi}{d\theta}\frac{d\theta}{dA}\)

We do this because \(d\Phi/d\theta\) is a constant due to the equi-angular flux partition:

\(d\Phi=\frac{\Phi}{2\pi}d\theta.\)

Now we need to calculate \(dA/d\theta\). From the figure [thumb|300px|right|Voronoi trangle and differential of a Voronoi triangle.](/Image:energy.png "wikilink") we have

\(r=\frac{r_{o}}{\cos\theta}\)

The formula for the area of the shaded triangle is the basic formula where the base is the arclength, \(rd\theta\) and the height is \(r\).

\(dA=\frac{1}{2}bh=\frac{1}{2}rrd\theta=\frac{r_{o}^{2}}{2\cos^{2}\theta}d\theta\)

Putting this into the formula for the magnetic field strength, we get

\(B=\frac{\Phi}{2\pi}\frac{2\cos^{2}\theta}{r_{o}^{2}}=\frac{\Phi\cos^{2}\theta}{\pi r_{o}^{2}}\)

So the energy of a given Voronoi triangle is

\(E_{i}=\frac{s}{8\pi}\int B^{2}d^{2}A=\frac{s}{8\pi}\int\int B^{2}r'dr'd\theta=\frac{s\Phi^{2}}{8\pi^{3}r_{o}^{4}}\int\int_{0}^{r}\cos^{4}\theta\, r'dr'd\theta\)

\(E_{i}=\frac{s\Phi^{2}}{8\pi^{3}r_{o}^{4}}\int\frac{r^{2}}{2}\cos^{4}\theta\, d\theta=\frac{s\Phi^{2}}{16\pi^{3}r_{o}^{2}}\int\cos^{2}\theta\, d\theta\)

\(E_{i}=\frac{s\Phi^{2}}{32\pi r_{o}^{2}}\left(\theta+\cos\theta\sin\theta\right)_{\theta_{1}}^{\theta_{2}}\)

This method now accounts for much of the energy in the open part of the Voronoi cell. Note though, that it does not account for the part that is not shaded.