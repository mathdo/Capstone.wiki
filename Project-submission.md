# Guidelines for project submission (from Udacity's project description)

## Project submission

This project is unlike other projects you have experienced so far in the Nanodegree: although there is no formal code review for this project, your team’s code will be run on Carla (once it has passed simulator testing at Udacity), and you will receive complete ROS bag data and log files in return! You can use this data to view video from the onboard camera or to debug and make changes to your code.

Team member submissions will be reviewed automatically, and we will send feedback to the team lead. As a team lead, when your team is satisfied with the results, you will be able to close your submission. See the Project concept for details about the submission process.

## Submission checklist and requirements

Once your team's project is able to drive the vehicle successfully in the simulator, you may be ready to submit the project for testing on the Udacity vehicle. At this point, your project should:

* Smoothly follow waypoints in the simulator.
* Respect the target top speed set for the waypoints' twist.twist.linear.x in waypoint_loader.py. Be sure to check that this is working by testing with different values for kph velocity parameter in /ros/src/waypoint_loader/launch/waypoint_loader.launch. If your vehicle adheres to the kph target top speed set here, then you have satisfied this requirement.
* Stop at traffic lights when needed.
* Stop and restart PID controllers depending on the state of /vehicle/dbw_enabled.
* Publish throttle, steering, and brake commands at 50hz.
* Launch correctly using the launch files provided in the capstone repo. Please note that we will not be able to accomodate special launch instructions or run additional scripts from your submission to download files. The launch/styx.launch and launch/site.launch files will be used to test code in the simulator and on the vehicle respectively. The submission size limit for this project has been increased to 2GB.

Udacity engineers will be evaluating your project on Carla, an autonomous Lincoln MKZ, at their test site in Palo Alto, California. The project that is evaluated on the vehicle should not have any external libraries that aren't included in the starter repo. Your team should be aware of the hardware specifications of the Udacity vehicle when designing your solution.

Udacity Self-Driving Car Harware Specs
* 31.4 GiB Memory
* Intel Core i7-6700K CPU @ 4 GHz x 8
* TITAN X Graphics
* 64-bit OS

After your team has confirmed that traffic light detection is working in the simulator, you should test it out using ROS bags that were recorded at the test site: Traffic Light Detection Test Video.

## Project submission instructions

Once your project satisfies the conditions above, please follow these instructions to submit the project. Note that we will require a submission from each student in order to graduate. To prevent identical team member code from being run on Carla, there are different submission instructions for Team Leads and Team Members. We will run code and provide feedback for Team Lead submissions.

### Team Member or Individual submission instructions (non Team Lead submissions)

The submission should include:

* All code for your project, submitted via a zipped file or through Github. **Please use the same directory structure as the project repo, ensuring that all files are included.**
* A README file in .txt, .md, or .pdf format. This README should contain the names and Udacity account emails of your team members.  
**Important: Please leave the Notes to reviewer blank when uploading your submission.**

### Team Lead submission instructions

Submissions or resubmissions intended for review should include:

* All code for your project, submitted via a zipped file or through Github. **Please use the same directory structure as the project repo, ensuring that all files are included.**
* A README file in .txt, .md, or .pdf format. This README should contain the names and Udacity account emails of your team members.  
**Important: Please also include the names and Udacity account emails of you and your team members in the Notes to reviewer when uploading your submission. Without these, we will not be able to run the code on Carla.**

When your team is satisfied with the results of your project, please resubmit with Notes to reviewer blank.