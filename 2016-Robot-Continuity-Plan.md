Tasks for the 2016 Robot  

Students and mentors need to provide Adam with their github accounts so that they can be added to the list of developers for the 2016 robot.  EVERYONE has READ access to this wiki and the 2016 robot code, it's just easier for everyone organizationally that way and our code isn't going to provide another team a competitive advantage since it's for our robot configuration.  If we do end up with something secret we can always create a repository for just that code.

Whenever a new mechanical component becomes available the programming team will drop everything to get it working.  

* LIDAR - Radu and Keith are doing R&D on the LIDAR sensor.  The understanding is that a working knowledge of the LIDAR sensor API will be delivered as soon as it is understood.  
** I2C bus to read distance accurately and display on java dashboard  
** 2 lidar sensors over I2C to square up  


* Cameras - Students and Adam are working with cameras  
** RESOLVED:  AXIS cameras are hands down preferred solution since Java APIs don't work.  Camera server WPI APIs in Java were worked by Zach and already show signs of crashing under even basic use.  
** WON'T FIX:  WPI Java camera APIs on RoboRealm are a non-starter.  Let's not waste any more time here.  
** DONE:  2 cameras displayed on smart dashboard via simple camera / http is working great  
** TODO:  Team needs to investigate the amount of bandwidth 2 cameras are using as well as whether or not they continuously broadcast to the driver station even if there is no listening client.  The total bandwidth used needs to be measured.  
** RoboRealm  
*** Process image of tower to identify the appropriate range to shoot  
*** Read from IP feeds on Arthur  
*** Read directly on rio in C++ robot, note that Java APIs don't work so not necessarily expecting great things from C++ either but other teams report success.  STUDENT TASK:  Find source code from SPAM or other team working in C++ to read the image from the camera.  Zach has some understanding on how to do this in Java, should be similar in C++   
*** Note that there ARE limitations on ports available so if we use X-Server for a remote desktop shell we need to make sure it listens on an available port.  See [this article](http://www.freesoft.org/CIE/Topics/113.htm) on x-windows.  


