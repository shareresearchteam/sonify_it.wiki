Welcome to the SonifyIt wiki!

Currently, SonifyIt is a working example of two sound designs for the TurtleBot 2, rather than a full package. The package has been released in this form to encourage other researchers to begin experimenting with the system, providing feedback for its eventual form. We plan on developing this package further, adding tools, architectural rules, and more examples.

In its current state, each implementation of SonifyIt will more like implementing a template than extending a package. We hope to implement several features to this repository that will make the process better, including:

- Pd subpatches and externals, which will provide templates for common sonification methods.
- ROS-to-Pd nodes for common message types and desired data features, such as the presence of a human face. 
- ROS services that help control the activity of SonifyIt. 
- Instructions on how to use SonifyIt with a headless robot for both the prototyping (e.g. externals that allow remote access to ROS) and deployment phases (e.g. reliable subprocess calls for starting Pd headlessly with desired audio settings). 

Because SonifyIt currently uses Pure Data as its sound generation engine and development environment, a desktop environment is required to develop the sound designs. If your robot does not have a desktop environment, it is still possible to develop the sounds on a separate computer while using live data streams from the robot. Please see the [Tutorials page](https://github.com/shareresearchteam/sonify_it/wiki/Tutorials) for more information.