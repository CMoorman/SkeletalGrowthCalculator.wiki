This application is build using Java in coherence with JavaFX and SceneBuilder. The GUIs for the project are included as FXML files which can be modified using the most recent version of SceneBuilder (1.1). 

The basic structure of the program is as follows -

once ran a start screen functions as a landing page with the options button leading to a table where the user can alter the healthy patient data set for comparing incoming patients. In this version of the application this data is stored in a .txt file - the scope of the project initially had to plans for a database of patients.
 
* note that patients who are added/removed/modified will also provoke modification of this file.

From that file a form from general practice was used to create the interface with hospital staff - the GIU has many build in error checkers for gender missing, missing values, max/min checks, and tool tips for explanations of a measurement on hover. On clicking calculate, these numbers are checked again for erroneous values before being computed.

* note that these numbers are being compared against the csv files in the project. Included in the indicator cvs, is a reference to a gender/age and what fields are required for a patient who fits those characteristics, along with the max and min values for those required fields.

The answer for the calculation is given in the disabled boxes in the top right of the input form GUI, that being said - In the current state of this project, the calculations in the box are using malformed logic and repeat input from the age box in the header as a base value. This bug is flagged in the 