---
title: User Manual: Code: Vertex.pm
permalink: /User_Manual:_Code:_Vertex.pm/
---

*(back to the [User Manual](/User_Manual "wikilink") or the [code section](/User_Manual:_Code "wikilink"))*

`Vertex.pm` (and its associated XS file, `Vertex.xs`) implements the `Flux::Vertex` object. It consists mostly of methods that act specifically on one vertex.

`Flux::Vertex` objects are tied hash refs, so you can read and manipulate all of the data fields in the underlying VERTEX struct via hash keys in Perl.

All Flux::Vertex objects have a unique integer label each. Vertex labels between -9 and 0, inclusive, are reserved for internal use of FLUX. In particular, the vertices -1 and -2 are used for the image segment used by the photospheric boundary code.

Hash structure
==============

In addition to the basics of location, label fluxon association and links along the fluxon, vertices contain fields describing the web of neighbor relations and many vectors relevant to the force and relaxation-step calculations. The hash elements follow closely the [VERTEX](/User_Manual:_Data_Structures#VERTEX "wikilink") data structure defined in the C library.

<table border=2>
<tr>
<td>
Field

<td>
Type

<td>
RW?

<td>
Description

<tr>
<td>
line

<td>
Flux::Fluxon

<td>
ro

<td>
The fluxon that contains this vertex

<tr>
<td>
prev

<td>
Flux::Vertex

<td>
ro

<td>
The previous vertex in the fluxon's list (or undef if this is the start)

<tr>
<td>
next

<td>
Flux::Vertex

<td>
ro

<td>
The next vertex in the fluxon's list (or undef if this is the end)

<tr>
<td>
x

<td>
3-PDL

<td>
rw

<td>
The location of the vertex

<tr>
<td>
neighbors

<td>
List ref

<td>
ro

<td>
A Perl list ref containing all the neighbors of this vertex according to current calculation

<tr>
<td>
nearby

<td>
List ref

<td>
ro

<td>
A Perl list ref containing all the converse-neighbors of this vertex according to current calculation

<tr>
<td>
scr

<td>
3-PDL

<td>
rw

<td>
A scratchpad vector (used in hull calculation)

<tr>
<td>
r

<td>
float

<td>
rw

<td>
A scratchpad radius (used in hull calculation)

<tr>
<td>
a

<td>
float

<td>
rw

<td>
A scratchpad angle (used in hull calculation)

<tr>
<td>
b_3-PDL

<td>
3-PDL

<td>
rw

<td>
The calculated magnetic field at this location (if a magnetic field pseudoforce is in the WORLD's force list)

<tr>
<td>
b_mag

<td>
float

<td>
rw

<td>
The calculated field strength at this location (if a magnetic field pseudoforce is in the WORLD's force list)

<tr>
<td>
f_v

<td>
3-PDL

<td>
rw

<td>
The calculated sum of vector-centered forces at this vertex

<tr>
<td>
f_s

<td>
3-PDL

<td>
rw

<td>
The calculated sum of segment-centered forces at the following segment (or 0 for end vertices)

<tr>
<td>
f_t

<td>
3-PDL

<td>
rw

<td>
The total force at this vertex (vertex force plus the average of following and prior segment forces)

<tr>
<td>
f_s_tot

<td>
3-PDL

<td>
rw

<td>
The sum-of-magnitudes of the component segment forces acting on the following segment

<tr>
<td>
f_v_tot

<td>
float

<td>
rw

<td>
The sum-of-magnitudes of the component vertex forces acting on the vertex

<tr>
<td>
r_v

<td>
float

<td>
rw

<td>
Relevant length scales for the vertex force components

<tr>
<td>
r_s

<td>
float

<td>
rw

<td>
Relevant length scales for the segment force components

<tr>
<td>
r_cl

<td>
float

<td>
rw

<td>
Stores the distance of closest approach of any neighbor

<tr>
<td>
label

<td>
int

<td>
rw

<td>
The unique integer label for this vertex

<tr>
<td>
links_sum

<td>
float

<td>
rw

<td>
Tree accumulator for the world vertex tree

<tr>
<td>
links_n

<td>
int

<td>
rw

<td>
Count accumulator for the world vertex tree

<tr>
<td>
links_up

<td>
Flux::Vertex

<td>
ro

<td>
UP link for the world vertex tree

<tr>
<td>
links_left

<td>
Flux::Vertex

<td>
ro

<td>
LEFT link for the world vertex tree

<tr>
<td>
links_right

<td>
Flux::Vertex

<td>
ro

<td>
RIGHT link for the world vertex tree

<tr>
<td>
energy

<td>
float

<td>
rw

<td>
Calculated magnetic energy in the following segment (if an energy pseudoforce is in the WORLD's force list)

<tr>
<td>
plan_step

<td>
3-PDL

<td>
rw

<td>
Planned vector displacement at the next step (used for accelerated stepping)

</table>
Methods
=======

Constructors & I/O
------------------

### stringify

### plot_neighbors

Access methods (deprecated)
---------------------------

### id

### fluxon

### prev

### next

### neighbors

### nearby

### x

Calculations
------------

### hull

### projmatrix

### proj_neighbors

Manipulation
------------

### add_vertex_after

Flux::Vertex::add_vertex_after($vertex,$loc) where $loc is a 3-PDL with the location you want.

### reconnect