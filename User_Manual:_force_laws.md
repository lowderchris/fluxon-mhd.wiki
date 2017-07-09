# User Manual: Force Laws
FLUX relaxes the fluxon grid to an equilibrium between forces. The forces are calculated by routines in [[physics.c|User_Manual:_Code:_physics.c]]. You queue up the force laws at run time. They are accessible by name from the Perl side. Force routines have a well-defined interface, so that they may be mixed and matched at the code level (but, of course, they lead to different physics).

The force law queue is maintained as an array of function pointers, in the [[WORLD|User_Manual:_Data_Structures#WORLD]] data structure. You can access it using the [[World::forces|User_Manual:_Perl_Interface#forces]] method from the Perl interface. The force routines are executed in order on each vertex, accumulating both vector forces and their sum-of-components into the corresponding [[VERTEX|User_Manual:_Data_Structures#VERTEX]].

Two types of force are handled: *segment-centered* and *vertex-centered* forces. Vertex centered forces, such as the [[|curvature|User_Manual:_Lorentz_Force]] component of the Lorentz force, accumulate into one vector and segment centered forces, such as the [[|magnetic pressure|User_Manual:_Lorentz_Force]] component, accumulate into another. The stepping software averages the segment-centered forces from the segment before each vertex and the segment following that vertex, and adds that mean to the vertex force, to get the resultant total force for step calculation.

Force routines may also be used to calculate ancillary parameters. In particular, some forces just calculate the magnetic field, or the magnetic energy.

Forces and nomenclature
=======================

The force subroutines generally have a single-letter prefix that indicates what they calculate, followed by a name of some sort. Prefixes are:

f_:Actually accumulates something into the force accumulators.
b_:Calculates some approximation of the B field at the fluxel center.
e_:Calculates the magnetic energy associated with a particular fluxel.

Force laws with highly abbreviated names (e.g. `f_p_eqa_radial`) tend to generate true forces (which may, e.g., be represented in units of Newtons), while force laws with less abbreviated names (e.g. `f_pressure_equi2`) tend to generate *field-normalized forces* (which have units of, e.g., Newtons/Gauss).

Standard force combinations
===========================

At a minimum, it's necessary to have a pressure force, a matching curvature force, and a vertex pseudoforce.

Early results with FLUX used `f_pressure_equi2`, `f_curvature`, and `f_vertex`.

Current forces and status
=========================

'' **This table is being edited... please stand by...** '' [drzowie](/drzowie) 17:22, 20 August 2007 (MDT)

<table border=1>
<tr>
<td>
ID

<td>
what

<td>
Norm

<td>
Status

<td>
Description

<tr>
<td>
b_eqa

<td>
B-field

<td>
N

<td>
Iffy

<td>
Uses angular equipartition to estimate the B field at the center of each fluxel. The B field is averaged over <img alt="\theta" src="images/math/3e346b30f72b7310835e673d13991b19.png"> around the segment. (Does not take curvature into account)

<tr>
<td>
b_simple

<td>
B-field

<td>
N

<td>
OK

<td>
Uses simple area division to get the magnetic field. This is too simple for anything but test cases, as it gives 0 for the last field line, which hoses the force balance for even mildly interesting systems.

<tr>
<tr>
<td>
e_simple

<td>
Energy

<td>
N

<td>
OK

<td>
Estimates the magnetic energy in the following segment, using the fluxon's flux and dividing by the cross-sectional area. This works well but consistently underestimates, both because it assumes constant field strength througout the Voronoi cell and also because the outermost fluxels (with open cells) end up with zero energy.

<tr>
<td>
e_simple2

<td>
Energy

<td>
N

<td>
OK

<td>
Estimates the magnetic energy in the following segment, using segmentwise equipartition: each triangle used in the Voronoi cell boundary is given its angular share of flux, and the energy is estimated by dividing that share by the area of the cell. Like `e_simple`, it underestimates consistently. It is not as bad as `e_simple`, both because outermost cells are not completely ignored and because some acknowledgement is made of gradients in field strength.

<tr>
<td>
e_open

<td>
Energy

<td>
N

<td>
OK

<td>
Similar to `e_simple2`, but has a hack that includes part of each open Voronoi cell, reducing the underestimation.

<tr>
<td>
e_eqa

<td>
Energy

<td>
N

<td>
OK

<td>
Uses complete angular equipartition to estimate the energy in each fluxel segment.

<tr>
<tr>
<td>
f_curvature

<td>
vertex

<td>
Y

<td>
OK

<td>
Original field-normalized curvature force - just the angle of curvature, divided by the length scale. The length is the *harmonic* mean of the lengths fo the two segments associated with the vertex.

<tr>
<td>
f_pressure_equi

<td>
segment

<td>
Y

<td>
Deprecated

<td>
This was the original angular-equipartition force. It is almost exactly a factor of two too small, because it neglects one of two terms in the geometric calculation of field strenth. (The calculated one is <img alt="\nabla(dN/rdr)" src="images/math/6caa60c27ccf58078794cdb5ba17829a.png"> and the other one is <img alt="\nabla(dN/rd\theta)" src="images/math/42ef0f81bf1b60139bbfe0e24697296f.png">.) This yields field configurations that are too stable: they don't fly apart as they should.

<tr>
<td>
f_pressure_equi2

<td>
segment

<td>
Y

<td>
OK

<td>
This is the currently used angular-equipartition force. It is a copy-paste from `f_pressure_equi`, but is multiplied by a factor of 2. In a nearly-conformal field configuration (where the cells are close to round) the two terms mentioned above are nearly equal, so rather than explicitly calculate the angular term we simply double the radial term.

</table>
