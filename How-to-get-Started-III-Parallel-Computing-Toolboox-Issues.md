 # How to get Started III - Error in Cn7 (line 48)

You want to make a coil.

You clone this repo and decide to use a stream method to make a coil.

You install the dependencies (SphericalHarmonics, regu and YALMIP TOOLBOX) as described in the [ReadMe](https://github.com/gBringout/CoilDesign/blob/master/Readme.md).

You go to the folder "streamBEM" in "CoildDesign" and start the makeCoil6.m script.

And hope to get a first design to get started with.

All works fine until step 4 - Calculating of the matrices...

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
		gcp is not included in your installed products. These products offer 'gcp':
		  Parallel Computing Toolbox

		Error in Cn7 (line 48)
			poolobj = gcp('nocreate'); % If no pool, do not create new one.

		Error in makeCoil6 (line 123)
		[coil.Cx,coil.Cy,coil.Cz] = Cn7(coil.node,coil.triangle,coil.basis,rk);


 # Description
This design functions were implemented using "parfor" loops in Matlab to parallelize some intensive calculations steps.

 # Solution
 
If you do not have those package, depending on the Matlab version you are using, you may get an error at this steps.

An easy solution is to comment to step making an issues:
-> Line 48 in Cn7 in this case

	elseif matlabVersion >= 8.2 
		poolobj = gcp('nocreate'); % If no pool, do not create new one.
		if isempty(poolobj)
			parpool;
		end
	end



 You could also find a way to either fix this part for your version of matlab/octave.
 
 I commented it.
 
 I will look for a better solution.