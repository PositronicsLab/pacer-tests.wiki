Using pacer-tests to improve a robot model:
   0. In order to properly set up the directory variables for the application, the user must follow the instructions on the Pacer page to get Pacer setup and ready to run, then go to the Build directory within BotBuilder and run the following command: source setup.sh.

   1. The user edits the init.sh file in the FrontEnd directory to match the values of their initial robot model. The modifiable values including the lengths and radii of the limbs and feet, as well as the length, width, and height for the robot base, and a single density that is used for all parts of the robot.


   2. The user then goes to the FrontEnd directory from the parent directory of Build and runs the execute.sh bash file and input the size of the sliding window during testing, the maximum velocity that will be tested, and the change in velocity that will occur between each generation of poseSets.

   3. The simulation will generate the model with the initial parameters and run a kinematic simulation of the model in the Kinematic directory, creating a file to hold the position, velocity, and acceleration of all joints for each change in velocity, starting at a velocity of the input deltaV and ending at the maximum velocity.

   4. Then, those sets are used in the limit testing with Moby on to have the robot cycle through its gait through the sliding window(If the sliding window is size five the test will run from line 1-5, 2-6, 3-7, and so on) in the Testing directory checking to see if any of the joints hit a velocity or torque limit.

   5. If they don't, the simulation exits and tells the user that they have a working model, if it does then the parameters of the model and the limit values of each joint are recorded in a text file, and steps 3-4 continue for new models that have one parameter perturbed by 1 unit value(density, length, or height, all currently set to .001 of their SI units) that instead of starting new tests when they hit a limit, will instead record their limit values in variables to be used later.

   6. If there is more than one line in matlabData.txt(signifying that more than model has been created in this run) then instead of going to the model editer, the program is directed to the sample directory within the Brittleness directory where bifurcation tests are ran.

   7. Once all perturbed/brittleness tests are run, a new gui window pops up with sliders that can adjust the parameters y slider value*unit value, the absolute error from the first set of joint limits hit, and then relative errors produced by the qd and u values of all joints from that parameters perturbed tests minus the value of the absolute error.


     Jacobian gui window:

     ![](https://cloud.githubusercontent.com/assets/11771729/17669516/e9814f38-62db-11e6-8551-d5c4933cdb39.png)

   7. Once the user has made their modifications to the model, the process starts over at step 3 with the new parameters.