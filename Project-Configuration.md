# Importing The Project

1. Launch Eclipse and enter the workbench.
2. In the menubar, go to `File > Import`

    ![Import Menubar](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/import.png)

3. Select `Gradle Project`

    ![Gradle Project Type](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/gradle_project.png)

4. Click `Next`.
5. Set the `Project root directory` to the root of the cloned repository.

    ![Project Root Directory](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/root_dir.png)

6. Click `Finish`. The Gradle wrapper and project dependencies will be automatically downloaded. 
The project will now appear in the `Project Explorer` with a `G` icon.

    ![Imported Project](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/imported_project.png)

# Using Gradle in Eclipse

Normally, the Gradle tasks are launched from the command line. To reduce context switching, a simple `Run Configuration` can be created for deploying robot code.

1. Click the arrow next to the Run button to open a menubar. Select `Run Configurations`.

    ![Run Button](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/run_button.png)

2. Right click `Gradle Project` and create a new Gradle configuration.

    ![New Gradle Run Configuration](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/gradle_run_config.png)

3. Name the configuration `Deploy`. Add the tasks `format` and `deploy` (separated by a single space). Set the `Working Directory` by clicking the `Workspace...` button and selecting the robot project.

    ![Complete Gradle Run Configuration](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/gradle_run_config_complete.png)

    * The `format` task will format all the sourcecode. Incorrect formatting causes a build failure.
    * The `deploy` task compiles all the source, runs all the tests, combines all the dependencies into a single jar, and then deploys and runs the jar to a roboRIO found on the network/USB. 

4. Click the `Common` tab and select the `Run` menu to display in as a favorite.

    ![Set Gradle Run Configuration as Favorite](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/set_favorite.png)

5. Click `Apply` and `Close`.

    ![Apply Gradle Run Configuration](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/apply.png)

## More Information

For more information about Gradle tasks, look at the [Gradle Tasks](https://github.com/dirty-mechanics-3932/2016Robot/wiki/Gradle-Tasks) page.

At this point, you are ready to begin making changes. Make sure to checkout the [Git Overview](https://github.com/dirty-mechanics-3932/2016Robot/wiki/Git-Overview) to gain an understanding of how to effectively make changes.