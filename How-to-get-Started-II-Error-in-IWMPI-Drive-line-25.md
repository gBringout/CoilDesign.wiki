 # How to get Started II - Error in IWMPI_Drive (line 25)

You want to make a coil.

You clone this repo and decide to use a stream method to make a coil.

You install the dependencies (SphericalHarmonics, regu and YALMIP TOOLBOX) as described in the [ReadMe](https://github.com/gBringout/CoilDesign/blob/master/Readme.md).

You go to the folder "streamBEM" in "CoildDesign" and start the makeCoil6.m script.

And hope to get a first design to get started with...

But:

	>>makeCoil6
	2. Load the design details
	Using file .\data\20x20_R135_H400.obj 
	Undefined function or variable 'createTargetPointGaussLegendreAndRectangle7'.
	Error in IWMPI_Drive (line 25)
	rk = createTargetPointGaussLegendreAndRectangle7(rhoReference,degreeMax,orderMax);
	Error in makeCoil6 (line 18)
	IWMPI_Drive


 # Description
This example script plane to use the spherical harmonics to define the wanted magnetic field.
To do so, the sampling points are choosen carefully to match the sample scheme.
The function to do so, 'createTargetPointGaussLegendreAndRectangle7' is not found

 # Solution
 You should also clone the Repository "SphericalHarmonics" along with the CoilDesign repo:
 ![](images/Folders.jpg)
 
 and make sure that it is properly added to matlab "path" using the "addpath" function.