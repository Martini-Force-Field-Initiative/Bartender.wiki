# Example workflow

In this small example, we will use Bartender to obtain bonded parameters for 2 units of polyethylene terephthalate.

The xyz file with the atomistic structure, which we will call **ligand.xyz** is as follows:

```
46

O -3.771 -8.617 15.375
C -3.844 -8.496 13.959
C -3.684 -7.020 13.540
O -3.757 -6.878 12.113
C -3.653 -5.711 11.398
O -3.475 -4.635 12.020
C -3.743 -5.721 9.977
C -3.942 -6.931 9.269
C -4.031 -6.946 7.866
C -3.924 -5.750 7.114
C -3.725 -4.544 7.825
C -3.636 -4.525 9.224
C -4.014 -5.757 5.694
O -4.192 -6.830 5.068
O -3.908 -4.585 4.996
C -3.977 -4.415 3.578
C -3.811 -2.928 3.216
O -3.886 -2.790 1.791
C -3.646 -1.629 1.122
O -4.649 -0.988 0.730
C -2.320 -1.216 0.818
C -1.228 -2.092 1.022
C 0.088 -1.695 0.727
C 0.363 -0.405 0.216
C -0.732 0.469 0.013
C -2.049 0.074 0.308
C 1.692 0.004 -0.086
O 1.964 1.237 -0.577
O 2.678 -0.749 0.082
H -3.710 -9.545 15.614
H -2.984 -9.049 13.582
H -4.856 -8.812 13.700
H -4.544 -6.473 13.926
H -2.674 -6.709 13.805
H -4.028 -7.869 9.818
H -4.183 -7.896 7.356
H -3.637 -3.603 7.281
H -3.484 -3.575 9.737
H -3.116 -4.955 3.182
H -4.987 -4.717 3.300
H -4.670 -2.385 3.611
H -2.800 -2.624 3.488
H -1.406 -3.094 1.414
H 0.906 -2.396 0.898
H -0.557 1.470 -0.380
H -2.869 0.772 0.141
```

The Bartender input file, which we will call **bartender.inp** is:

```
BEADS
1 27,28,29
2 44,45,23/2,25/2,24
3 26,21/2,25/2,46
4 22,23/2,43,21/2
5 42,41,20,18,19,17
6 15,40,13,16,39,14
7 10/2,9,36,8/2
8 10/2,11,12/2,37
9 35,7,12/2,38,8/2
10 33,6,34,4,5,3
11 2,30,31,1,32
BONDS
1,2
2,3
2,4
3,4
3,5
5,6
6,7
7,8
7,9
8,9
9,10
10,11
ANGLES
1,2,3
4,3,5
3,5,6
5,6,7
6,7,8
5,6,11
7,9,10
9,10,11
4,6,7
1,6,11
DIHEDRALS
7,9,10,11
1,5,6,11
IMPROPERS
3,5,6,7
2,3,4,1
2,4,3,5
7,8,9,6
9,7,8,10
```
Note that:

1. There are no virtual sites in this molecule.
1. Several atoms are split between more than one bead, like the atom 23, a carbon, half of which
belongs to the bead 2, with the other half on the bead 4.
1. The order of the subsections needs to be as follows: "BEADS","VSITES", and then bonded terms ("BONDS, "ANGLES", etc).
For example, the BONDS section cannot be placed before the BEADS or VSITES sections. VSITES must be placed after BEADS.
1. It is easy to make the mistake of referring to atoms or beads that are not defined. For instance, our system has 46 atoms. If the BEADS section refers to atom 47, Bartender will crash with an error down the line. Similarly, if, in our example, BONDS, ANGLES, etc., refer to a bead number 12, when we have only 11 beads, the program will crash.

**NOTE**: We are working in improving the error messages for when these common problems happen.




Let's run Bartender as:

```
bartender -time 100 ligand.xyz bartender.inp
```

Note that the flag __-time__ has been used to request a very short simulation of 100 ps. This is only for this example to run quickly, and on a laptop. Longer simulation times are needed for real use (the default of 10 ns should suffice for rigid molecules).

Note also that the flag is given __before__ the required arguments (geometry and input files). This is the required order.

If you are on a laptop, this run will take a few minutes. Bartender will probably print a few warnings. Some common warnings are:

1. For every dihedral, say between beads 1-2-3-4, the angles 1-2-3 and 2-3-4 need to be present in the input, as lacking those parameters will lead to instabilities. Furthermore, it is preferable to have them as Restricted Bending Potential (ReB, or type 10 in Gromacs). Bartender will add ReB term for every such angle, and comment the regular harmonic term, if present, printing a warning on each case.
2. Some of the force constants or RMSDs might be beyond Bartender's thresholds. In that case, Bartender will print an alarm. In many cases, these parameters are still OK, but it's good to check the PNGs for the fits, and to be mindful of the terms affected if you see instabilities in your CG simulation.
3. In some cases, a dihedral energy landscape is too complex to be represented by a simple periodic function, and the simple periodic fit fails. Bartender will print a warning in that case. Note that the Ryckaert-Bellemans fit is likely to still work.

In our case, we might see more warnings than normal due to the very short trajectory used.

When Bartender finishes running, it will have generated several files

### Topology output

The topology output from Bartender (i.e., the file to be used for MD simulations) is a Gromacs-formatted itp file containing the fitted parameters and the fit RMSD. The file is called **gmx_out.itp**. For our example, the file is given below. We'll give the file split in pieces, so we can explain each part separately:

```
[bonds]
; i j  funct    length   force.c.
  3 5   1      0.383     18868.97 ; rmsd:     2.57
  5 6   1      0.300      5000.00 ; rmsd:     1.96
;  6 7   1      0.389     44939.18 ; rmsd:     1.65
 10 11  1      0.247      5000.00 ; rmsd:     1.90
[constraints]
; i j  funct    length  
  1 2   1      0.205     149185.69 ; rmsd:     1.41
  2 3   1      0.233     205189.71 ; rmsd:     0.98
  2 4   1      0.234     244160.39 ; rmsd:     1.55
  3 4   1      0.266     428694.89 ; rmsd:     0.50
;  3 5   1      0.383     18868.97 ; rmsd:     2.57
  6 7   1      0.389     44939.18 ; rmsd:     1.65
  7 8   1      0.266     395882.82 ; rmsd:     1.72
  7 9   1      0.233     260122.47 ; rmsd:     1.29
  8 9   1      0.234     261029.38 ; rmsd:     1.52
  9 10  1      0.306     103471.59 ; rmsd:     1.38
```

Bartender uses a simple criterion based on the force constant value of the fitted Hooke function to decide whether a distance
is represented as an harmonic function ([bonds]) of as a constraint. For the ''intermediate'' cases, the preferred type is used, but the other is given, commented out. That is the case of the interaction/distance between beads 6 and 7, which are given in the [constraint] section but also --commented out-- in the [bonds] section. Similarly, the 3-5 interaction is given as a bond, but also given as a commented-out constraint. Switching these "borderline" interactions, especially from bonds to constraints, could solve some instability problems.

```
[angles]
; i     j       k       funct   angle   force_constant
  1     2       3          1     145.20    628.64 ; rmsd:     1.28
  4     3       5          1     59.75    643.03 ; rmsd:     1.62
  3     5       6          1     143.30     73.99 ; rmsd:     2.32
  5     6       7          1     136.80     78.47 ; rmsd:     1.83
  6     7       8          1     60.53   1122.88 ; rmsd:     0.91
;  5     6       11         1     138.77     73.77 ; rmsd:     1.98
;  7     9       10         1     134.06    526.52 ; rmsd:     1.31
;  9     10      11         1     124.90     90.93 ; rmsd:     1.76
  4     6       7          1     149.08     52.24 ; rmsd:     2.24
  1     6       11         1     156.73     83.43 ; rmsd:     2.27
;;  1     2       3          2     144.23   2005.70 ; Harmonic-Cos (Gromos96) potential rmsd:     1.07
;;  4     3       5          2     60.10    885.74 ; Harmonic-Cos (Gromos96) potential rmsd:     1.51
;;  3     5       6          2     137.01    257.93 ; Harmonic-Cos (Gromos96) potential rmsd:     1.68
;;  5     6       7          2     132.99    166.60 ; Harmonic-Cos (Gromos96) potential rmsd:     1.93
;;  6     7       8          2     60.71   1495.39 ; Harmonic-Cos (Gromos96) potential rmsd:     0.88
;;  5     6       11         2     134.65    199.20 ; Harmonic-Cos (Gromos96) potential rmsd:     1.65
;;  7     9       10         2     133.39   1017.06 ; Harmonic-Cos (Gromos96) potential rmsd:     1.42
;;  9     10      11         2     123.32    163.63 ; Harmonic-Cos (Gromos96) potential rmsd:     1.47
;;  4     6       7          2     140.22    184.69 ; Harmonic-Cos (Gromos96) potential rmsd:     2.23
;;  1     6       11         2     148.70    443.48 ; Harmonic-Cos (Gromos96) potential rmsd:     2.31
```

By default, Bartender uses Hooke terms for angles. Still, it attempts to also fit Harmonic-cos (function type 2 in Gromacs),
which are given commented.
For angles that are involved in a dihedral (for instance, the angle 1-2-3 and 2-3-4 are involved in the dihedral 1-2-3-4),
Bartender prefers Restricted Bending potentials (ReB, type 10 in Gromacs, see below), but, if Hooke terms were requested, it will also write them, commented out. This is the case of angles 5-6-11, 7-9-10 and 9-10-11.

```
[angles]
; i     j       k       funct   angle   force_constant
; ReB
  7     9       10        10     134.77    513.26 ; rmsd:     1.28 
;  9     10      11        10     180.00     14.72 ; rmsd:     2.96 

;The previous angle is involved in a dihedral, and its too close to planarity,so I'm commenting it out and offering a displaced and rescaled version here
  9     10      11        10     140.00     29.43 
  1     5       6         10     217.56     46.32 ; rmsd:     3.38 
  5     6       11        10     213.76     54.30 ; rmsd:     2.58 
```

Even though not ReB angle was requested in the input file, Bartender obtained terms for angles that are involved in dihedrals (see above), whether they were absent, or present but as harmonic angles. Note that these angles can not reach a value of 180, or the corresponding dihedral will become ill-formed, and, the simulation, unstable. Thus, if an angle's equilibrium value approaches that, Bartender will comment it out, print a warning to the file, and displace the equilibrium  back, as well as increase the value of the force constant.

```
[dihedrals]
; i     j       k    l       funct   phase       kd    pn
  7     9       10   11         1     188.96      2.32   3 ; rmsd:     0.91
  1     5       6    11         1     176.42      5.58   1 ; rmsd:     1.40
;;  7     9       10   11         3      4.30  1.88 -8.50 -14.83  6.56 13.16 ;; Ryckaert-Belleman's potential. rmsd:     0.54 
;;  1     5       6    11         3     10.04  0.53 -7.43 18.73  1.79 -16.04 ;; Ryckaert-Belleman's potential. rmsd:     1.13 
;;  7     9       10   11        11     22053.80 4534.87 4460.29 4525.27 4444.57  4300.94 ;; Combined bending-torsion potential. rmsd:     0.76 
```

Dihedrals are parametrized as simple periodic (function type 1 in Gromacs), Ryckaert-Bellemans (type 3 in Gromacs) and Combined bending-torsion potential (type 11, only if the corresponding angles are defined in the input).

We have generally seen good results with the Rickaert-Bellemans parameters, as the function is flexible enough to model the complexity of coarse-grained dihedrals, which often "hide" several different atomistic interactions.

```
;Improper 
; i     j       k    l       funct   angle       kd    
  3     5       6    7          2     133.56     16.37 ; rmsd:     1.69   
  2     3       4    1          2      0.00    616.64 ; rmsd:     0.96   
  2     4       3    5          2     180.00     86.54 ; rmsd:     1.94   
  7     8       9    6          2      0.00     82.58 ; rmsd:     1.64   
  9     7       8    10         2      0.00    291.15 ; rmsd:     1.60  
```

Impropers are generally simple and treated with Hooke angles.


### Check/Analysis files

* When it starts to run, Bartender produces a file called **Beads.pdb**
The file for our system follows:

```
REMARK WRITTEN WITH GOCHEM :-) 
ATOM      0  O   UNK    11      -3.771  -8.617  15.375  0.00 90.91           O  
ATOM      0  C   UNK    11      -3.844  -8.496  13.959  0.00 90.91           C  
ATOM      0  C   UNK    10      -3.684  -7.020  13.540  0.00 81.82           C  
ATOM      0  O   UNK    10      -3.757  -6.878  12.113  0.00 81.82           O  
ATOM      0  C   UNK    10      -3.653  -5.711  11.398  0.00 81.82           C  
ATOM      0  O   UNK    10      -3.475  -4.635  12.020  0.00 81.82           O  
ATOM      0  C   UNK     9      -3.743  -5.721   9.977  0.00 72.73           C  
ATOM      0  C   UNK     9      -3.942  -6.931   9.269  0.00 63.64           C  
ATOM      0  C   UNK     7      -4.031  -6.946   7.866  0.00 54.55           C  
ATOM      0  C   UNK     8      -3.924  -5.750   7.114  0.00 59.09           C  
ATOM      0  C   UNK     8      -3.725  -4.544   7.825  0.00 63.64           C  
ATOM      0  C   UNK     9      -3.636  -4.525   9.224  0.00 68.18           C  
ATOM      0  C   UNK     6      -4.014  -5.757   5.694  0.00 45.45           C  
ATOM      0  O   UNK     6      -4.192  -6.830   5.068  0.00 45.45           O  
ATOM      0  O   UNK     6      -3.908  -4.585   4.996  0.00 45.45           O  
ATOM      0  C   UNK     6      -3.977  -4.415   3.578  0.00 45.45           C  
ATOM      0  C   UNK     5      -3.811  -2.928   3.216  0.00 36.36           C  
ATOM      0  O   UNK     5      -3.886  -2.790   1.791  0.00 36.36           O  
ATOM      0  C   UNK     5      -3.646  -1.629   1.122  0.00 36.36           C  
ATOM      0  O   UNK     5      -4.649  -0.988   0.730  0.00 36.36           O  
ATOM      0  C   UNK     4      -2.320  -1.216   0.818  0.00 22.73           C  
ATOM      0  C   UNK     4      -1.228  -2.092   1.022  0.00 27.27           C  
ATOM      0  C   UNK     4       0.088  -1.695   0.727  0.00 18.18           C  
ATOM      0  C   UNK     2       0.363  -0.405   0.216  0.00  9.09           C  
ATOM      0  C   UNK     3      -0.732   0.469   0.013  0.00 13.64           C  
ATOM      0  C   UNK     3      -2.049   0.074   0.308  0.00 18.18           C  
ATOM      0  C   UNK     1       1.692   0.004  -0.086  0.00  0.00           C  
ATOM      0  O   UNK     1       1.964   1.237  -0.577  0.00  0.00           O  
ATOM      0  O   UNK     1       2.678  -0.749   0.082  0.00  0.00           O  
ATOM      0  H   UNK    11      -3.710  -9.545  15.614  0.00 90.91           H  
ATOM      0  H   UNK    11      -2.984  -9.049  13.582  0.00 90.91           H  
ATOM      0  H   UNK    11      -4.856  -8.812  13.700  0.00 90.91           H  
ATOM      0  H   UNK    10      -4.544  -6.473  13.926  0.00 81.82           H  
ATOM      0  H   UNK    10      -2.674  -6.709  13.805  0.00 81.82           H  
ATOM      0  H   UNK     9      -4.028  -7.869   9.818  0.00 72.73           H  
ATOM      0  H   UNK     7      -4.183  -7.896   7.356  0.00 54.55           H  
ATOM      0  H   UNK     8      -3.637  -3.603   7.281  0.00 63.64           H  
ATOM      0  H   UNK     9      -3.484  -3.575   9.737  0.00 72.73           H  
ATOM      0  H   UNK     6      -3.116  -4.955   3.182  0.00 45.45           H  
ATOM      0  H   UNK     6      -4.987  -4.717   3.300  0.00 45.45           H  
ATOM      0  H   UNK     5      -4.670  -2.385   3.611  0.00 36.36           H  
ATOM      0  H   UNK     5      -2.800  -2.624   3.488  0.00 36.36           H  
ATOM      0  H   UNK     4      -1.406  -3.094   1.414  0.00 27.27           H  
ATOM      0  H   UNK     2       0.906  -2.396   0.898  0.00  9.09           H  
ATOM      0  H   UNK     2      -0.557   1.470  -0.380  0.00  9.09           H  
ATOM      0  H   UNK     3      -2.869   0.772   0.141  0.00 18.18           H  
TER
END
```
The file is PDB-formatted, and contains the same coordinates as the input geometry.
Note, however, that the "residue number" column (the 5th column, in this file) contains integers that
repeat among different atoms. This field contains the number for the bead to which the corresponding atom belongs
(or, one of them, if the atom belongs to more than one). Similarly, the second to last field, the temperature-factor
field, contains numbers that represent the bead to which the atom belongs, interpolated between 0 and 99.
Several visualization programs (such as VMD and PyMOL) allow you to color atoms by their temperature factors.
Thus, you use the Beads.pdb file to color your molecule so atoms belonging to the same bead appear in the same color.

An example of our molecule visualized in that way is given below:

![beads](graphics/beads.png)

* Bartender produces a set of images in PNG format, one for each fitted function. If a bond term is fitted to N functions,
say, Simple periodic and Ryckaert-Bellemans, for N=2, there will be N PNG files for that term.

An example of the file, for the harmonic/Hooke fit of angle 6-7-8 (Angle_Hooke_6-7-8.png) is shown below

![angle6-7-8](graphics/AH678.png)

The blue line corresponds to the fitted function (an harmonic function, in this case) while the red triangles show the energies from the MD trajectory, to which the function was fitted. Note that, in our example, a very short trajectory was used, so poor fits are expected.

The same information can be found in the directory **xvg**, also created by the Bartender run. Inside this directory, there are files containing the same information as the corresponding (and similarly named) PNG files, but in Grace's XVG format. This format is just plain text with some additional information about axes and legends. If Grace is installed, they can be quickly plotted with:

```
xmgrace  file.xvg
```

It is also very easy to write a Python/Matplotlib script that ignores Grace's extra text (lines starting with "@"). 
and plots the data (such a script can be found in the development branch of github.com/rmera/gomd. [This](https://github.com/rmera/gomd/blob/devel/plot/plots.py) is a direct link to the script). The data can also be opened with Notepad or similar, and copy-pasted into any spreadsheet software. The file for the same angle 6-7-8 as the PNG shown, xvg/Angle_Hooke_6-7-8.xvg, is given below:

```
@    xaxis  label "Length or angle (A or deg)"
@    yaxis  label "Energy (kJ/mol)"
@TYPE xy
@ view 0.15, 0.15, 0.75, 0.85
@ legend on
@ legend box on
@ legend loctype view
@ legend 0.78, 0.8
@ legend length 2
@ s0 legend "Points"
@ s1 legend "Fitted function"
52.825210 8.851045 10.143528
53.825210 8.851045 7.680327
54.825210 6.019390 5.559174
55.825210 3.491319 3.780068
56.825210 1.548485 2.343010
57.825210 2.446239 1.248000
58.825210 1.003839 0.495037
59.825210 0.171896 0.084122
60.825210 -0.000000 0.015255
61.825210 1.003839 0.288435
62.825210 0.453355 0.903664
63.825210 1.871091 1.860939
64.825210 1.871091 3.160263
65.825210 3.835494 4.801634
66.825210 8.851045 6.785052
67.825210 8.851045 9.110519
```

Note that the units are given as kJ/mol vs Angstroms (for bond length terms) or degrees (for all other terms)

### Files related to the xtb calculations. 

1. gochem.inp is the input for xtb built by Bartender
1. gochem.out contains the output from xtb. This is the file to check if 
Bartender complains of not being able to produce a trajectory (`panic: Failed produce a readable XTB QM-MD trajectory open xtb.trj: no such file or directory`). It will often be found that xtb did not run (e.g., for not being installed properly).
1. xtb.trj is the trajectory, the file that Bartender actually uses for the rest of the process



