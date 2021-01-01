 # How to get Started I - Dependencies are installed and all is well

You want to make a coil.

You clone this repo and decide to use a stream method to make a coil.

You install the dependencies (SphericalHarmonics, regu and YALMIP TOOLBOX) as described in the [ReadMe](https://github.com/gBringout/CoilDesign/blob/master/Readme.md).

You go to the folder "streamBEM" in "CoildDesign" and start the makeCoil6.m script.

And hope to get a first design to get started with...


	>> makeCoil6
	2. Load the design details
	Using file .\data\20x20_R135_H400.obj 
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
	Loop n=  320 - Done in     3 sec.
	5. Normalising the set of basis function
	  Reduction of the matrix
	6.Optimisation
	  Standard Tikhonov
	7. Extract the wire path
	Error during the ordering of the point belonging to the wire 
	no good match founded, i=24 , k=18 
	Nb Level: 24, Minimal Spacing: 8.7e-03, Time spent:     8.
	Nb Level: 26, Minimal Spacing: 8.1e-03, Time spent:     9.
	Nb Level: 28, Minimal Spacing: 7.6e-03, Time spent:    10.
	Calculation of the Field


 # Description
Congratulation, you did not run in any issues and have access to the whole data of a nice coil :)

|![](images/IWMPI_Drive.jpg)|![](images/IWMPI_Drive_workspace.jpg)| 