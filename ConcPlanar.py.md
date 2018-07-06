Primary command line options for ConcPlanar.py. Other commands can be found by running ConcPlanar.py --help

* --ID FILENAME : Specify the Gaussian fchk file FILENAME.fchk for the molecule of interest (without suffix) that should, by default, be found in the Data folder (see [[ConcDirs.cfg]] for details on the folder structure)
* --BondAxes A-B:C-D : Specify two bonds to use as axes for the plane. Note, bonds are given in the same order as the .fchk file and begin from 0 and end at (N-1) for an N atom system.
* --BondPos A-B,f : Use a point f along the bond A-B for your reference value
* --Centre : Centre the output plane at the point specified via BondPos
* --PlotType XX : Specify Cs [default] of dCs to get the concurrence or its derivative
* --Show : Show the planar plot and don't write to a file (in Images and Images/eps by default - see [[ConcDirs.cfg]])

For example:

Running "ConcPlanar.py --ID Benzene --BondAxes 0-1,0-2 --BondPos 0-1,0.5 --Centre" would produce files Benzene_XXX.png in Images and Benzene_XXX.pdf in Images/eps showing the concurrence centered around the middle of a C-C bond in benzene, taken across the plane specified by two different C-C bonds (i.e., through the plane of the molecule)


