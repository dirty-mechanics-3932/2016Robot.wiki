# Importing The Project

* Launch Eclipse and enter the workbench.
* In the menubar, go to `File > Import`

![Import Menubar](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/import.png)

* Select `Gradle Project`

![Gradle Project Type](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/gradle_project.png)

* Click `Next`.
* Set the `Project root directory` to the root of the cloned repository.

![Project Root Directory](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/root_dir.png)

* Click `Finish`. The Gradle wrapper and project dependencies will be automatically downloaded.
The project will now appear in the `Project Explorer` with a G icon.

![Imported Project](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/imported_project.png)

# Using Gradle in Eclipse

Normally, the Gradle tasks are launched from the command line. To reduce context switching, a simple `Run Configuration` can be created for deploying robot code.

Click the arrow next to the Run button to open a menubar. Select `Run Configurations`.

![Run Button](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/run_button.png)

Right click `Gradle Project` and create a new Gradle configuration.

![New Gradle Run Configuration](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/gradle_run_config.png)

Name the configuration `Deploy`. Add the tasks `format` and `deploy` (separated by a single space). Set the `Working Directory` by clicking the `Workspace...` button and selecting the robot project.

![Complete Gradle Run Configuration](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/gradle_run_config_complete.png)

* The `format` task will format all the sourcecode. Incorrect formatting causes a build failure.
* The `deploy` task compiles all the source, runs all the tests, combines all the dependencies into a single jar, and then deploys and runs the jar to a roboRIO found on the network/USB. 

***

Click the `Common` tab and select the `Run` menu to display in as a favorite.

![Set Gradle Run Configuration as Favorite](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/set_favorite.png)

Click `Apply` and `Close`.

![Apply Gradle Run Configuration](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/apply.png)