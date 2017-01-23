# Set up

* Install Eclipse - the recommended version is 'Neon'
* Clone the repository
* Choose 'File -> Import -> Grade -> Grade Project'
    * Select the root folder of the whole repository
    * Click 'Finish'
* Right click on 'roboticongame-desktop' in the package explorer (close the welcome screen) and select 'Run As -> Java Application -> DesktopLauncher'
    * If this fails, open 'Run As -> Run Configurations'. On the 'Arguments' tab, set the working directory to '${project-path}/../roboticongame-core/assets/'
    * Otherwise, you should see a mostly black window with some colours in the top left

Running tests can be done by right clicking on the 'tests' project and running as a JUnit test, or by using `./gardlew clean tests:test` from the repo root folder
