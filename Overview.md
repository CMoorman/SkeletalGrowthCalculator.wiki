This application is build using Java in coherence with JavaFX and SceneBuilder. The GUIs for the project are included as FXML files which can be modified using the most recent version of scenebuilder (1.1). 

The basic structure of the program is as follows -

once ran a start screen functions as a landing page with the options button leading to a table where the user can alter the healthy patient data set for comparing incoming patients. In this version of the application this data is stored in a .txt file - the scope of the project initially had to plans for a database of patients. 
* note that patients who are added/removed/modified will also provoke modification of this file.

From that file a form from general practice was used to create the interface with hospital staff - the GIU has many build in error checkers for gender missing, missing values, max/min checks, and tooltips for explanations of a measurement on hover. On clicking calculate, these numbers are checked again for 