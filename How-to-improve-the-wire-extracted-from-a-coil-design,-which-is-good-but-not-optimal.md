 # How to improve the wire extracted from a coil design, which is good but not optimal.
You have setup the code, run the examples and adapted your first surface to your need.

The calculation run well, calculation are quickly done but in step 7. you can see some error messages:
    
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
	Error during the ordering of the point belonging to the wire 
	no good match founded, i=1 , k=93 
	Error during the ordering of the point belonging to the wire 
	no good match founded, i=2 , k=93 
	Error during the ordering of the point belonging to the wire 
	no good match founded, i=18 , k=114 
	Nb Level: 10, Minimal Spacing: 2.8e-03, Time spent:    16.
	Calculation of the Field

The Magnetic fields are calculated, so everything seems fine.
But looking closer to your wire-path, you can notice some issues:

![](images/WirePathIssues1.jpg) ![](images/WirePathIssues2.jpg)

 # Description

The exctraction of the wirepath are link to functions and algorithm which need improvements.

You could contribute to a more robust function and submit it.

Or a quick way to fix such an issue is to make some manual change to the wire.

 # Quick solution
Lets looks closer at the wire and see which one have issues.
Here we have 20 wire path, so a subplot from 4x5 will be good enough to display all the wire with sufficiant resolution:

	figure
	for i=1:size(wire,2)
		subplot(4,5,i)
		displayWire(wire(i),1)
		title(sprintf('Wire %i',i))
	end

![](images/WirePathIssues3.jpg)

There you will be able to look closely to the wire-path which may have a defect.
How? Visualy you see glitches for 1 and 3. For 4 you may also see a glitch are looking at each point using the data cursor. It is important that each point "following" each other, sothat later the simulated electrical current in each part of the wire-path follows the intended design:

![](images/WirePathIssues4.jpg) ![](images/WirePathIssues5.jpg)


It can be seen that wire 1, 3 and 4 have defects.

Wire 3 and 4 have a last point which is not really the last point.
The solution is to go to the wirepath coordinate an delete the last point:
![](images/WirePathIssues6.jpg)

Wire 1 has a stranger issue: some points which should be in the middle of the path are at the back.
They can either be deleted or put back in the correct position.

In this example, I put them back at their position.

Then, the coil could be again displayed to check the design:
![](images/WirePathIssues7.jpg)


Comparing both design with and without correction is done in the next picture. The first line is the design without manual correction. The second line is with manual correction:
![](images/WirePathIssues8.jpg)