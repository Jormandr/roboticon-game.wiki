* Install Eclipse - the recommended version is 'Neon'
* Clone the repository
* Choose 'File -> Import -> Grade -> Grade Project'
    * Select the root folder of the whole repository
    * Click 'Finish'
* Right click on 'roboticongame-desktop' in the package explorer and select 'Run As -> Run Configurations`
    * On the 'Arguments' tab, set the working directory to '${project-path}/../roboticongame-core/assets/'

The game can now be run by right-clicking on the desktop project and selecting 'Run As -> Java Applicaton -> DesktopLauncher'

Running tests can be done by right clicking on the 'tests' project and running as a JUnit test, or by using `./gardlew clean tests:test` from the repo root folder

See the deployment file for how to build a .jar file
