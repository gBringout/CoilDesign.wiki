 # How to get Started IV - Error in makeCoil6 (line 180)

You want to make a coil.

You clone this repo and decide to use a stream method to make a coil.

You install the dependencies (SphericalHarmonics, regu and YALMIP TOOLBOX) as described in the [ReadMe](https://github.com/gBringout/CoilDesign/blob/master/Readme.md).

You go to the folder "streamBEM" in "CoildDesign" and start the makeCoil6.m script.

And hope to get a first design to get started with...

All works fine until step 6 - Optimisation...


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
	Undefined function or variable 'csvd'.

	Error in makeCoil6 (line 180)
		[U,s,V] = csvd(coil.Ctarget);

 # Description
This scripts are using external function to make the regularization.

 # Solution
 
The regu package was not installed / not added to matlab path.
Check that you added the function via "addpath"
