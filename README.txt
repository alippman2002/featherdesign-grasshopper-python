Software Required: Rhino 8 (Units- Inches), Grasshopper 1.0.0008

Reference Render.png to see an application of the design tool. More instructions included in the grasshopper file.

This tool allows for computational design of a 3D printed feather. The tool initially uses parameterized 
curve-based geometry to allow the user to create a feather from an input base curve. From this feather spine, 
the design tool allows for the angle, quantity, frequency, and amplitude of subsequent geometries of the feather 
to be designed. The created feather has 6 geometries that are controllable:
1. Feather Spine - The main spine of the feather is input directly from the user in the Top Viewport 
2. Main Barbs - The main barbs of the feather protrude laterally from the feather spine
3. Scaffold Branches - These branches include fractalized geometry which can be rotated from the Feather Spine/Barb plane
4. Scaffold Barbs - The barbs of the Scaffold Branches which protrude laterally
5. Scaffold Subbranches - The fractalized branches which protrude from the Scaffold Branches
6. Scaffold Subbranches Barbs - The barbs of the Scaffold Subbranches that protrude laterally 

Once the user is satisfied with the curve-based feather geometry, the tool allows for individual configuration 
of the 3D geometry for each part of the feather with each start and end profiles.

Color Code Grouping for FeatherDesignTool.gh:
Red - Feather Spine Input and Parameter Controls of Curve-Based Geometry
White - Logic for Curve-Based Geometry Controls (python script objects grouped in Purple)
Purple - 3D Geometry Parameter Controls for each geometry type
Green - Logic for 3D Geometry Controls (python script objects grouped in Purple)
Blue - Output and Visualization of watertight-feather, which can be baked into Rhino

FeatherDesignTool.gh references the curves in FeatherDesignTool.3dm. These files should be opened in the same 
screen so the user can adjust parameters in Grasshopper while viewing the results in Rhino. 

The user should design curve-based feather geometry with the controls in each Red Group until 
satisfied with the gesture of the feather’s curves, then move into working on the 3D controls 
(with selective enabling for runtime optimization) in the Purple Group.

While designing the 3D geometry, it is essential to check the Blue Group to ensure the output geometry 
is a valid closed Brep. If the Brep becomes invalid, the 3D configuration parameters may need to be tweaked, 
and revisiting the curve controls in the Red group can also adjust these issues. The subsequent geometry needs 
to be generally smaller or the same size than the smallest values used to configure the geometry it stems from 
to create a valid closed Brep. It is recommended to begin with the feather spine and work downwards to configure 
each 3D geometry while examining the smoothness of each geometry intersection.