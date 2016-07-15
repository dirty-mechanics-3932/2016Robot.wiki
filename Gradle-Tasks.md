# Tasks

There are many tasks configured for this project. See them all in the `Gradle Tasks` window.

![Gradle Tasks](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/gradle_tasks.png)

## Some Notable Tasks

* Build
    * Build - Valides, tests, and compiles all the sourcecode of the project. 
    * Classes - Compiles main classes. 
    * Clean - Deletes all directories and files associated with the building of the project.
* Deploy
    * Deploy - Deploys and runs the project on a roboRIO via the network or USB.
* Verification
    * Test - Runs all the jUnit tests declared in the `src/test/java` source directory. This tasks is run by the `build` task. 