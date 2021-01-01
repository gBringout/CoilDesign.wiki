You have setup the code, run the examples and adapted your first surface to your need.

The calculation run well, calcualtion are quickly done but in step 7. you can see some error messages:
    
	2. Load the design details
	Using file .\data\cylinder1.obj 
	3.Process the mesh
	Re-order the node to have all the border on the top of the node vector
	2 border detected on the coil 
	Process the triangle
	- Done in     0 sec.
	Calculate the basis function
	- Done in     0 sec.
	Ploting the mesh and the target points
	4.Calculate the requires matrices
	Calculating the Cn matrix.
	Loop n=  530 - Done in    50 sec.
	5. Normalising the set of basis function
	Reduction of the matrix
	6.Optimisation
	Standard Tikhonov
	7. Extract the wire path
	**Error during the ordering of the point belonging to the wire **
	**no good match founded, i=1 , k=93 **
	**Error during the ordering of the point belonging to the wire **
	**no good match founded, i=2 , k=93 **
	**Error during the ordering of the point belonging to the wire **
	**no good match founded, i=18 , k=114 **
	**Nb Level: 10, Minimal Spacing: 2.8e-03, Time spent:    16.**
	Calculation of the Field

The Magnetic fields are calculated, so everything seems fine.
But looking closer to your wire-path, you can notice some issues:

First example: How to improve the wire extracted from a coil design, which is good but not optimal.