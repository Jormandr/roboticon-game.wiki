# Set up

* Install Eclipse - the recommended version is 'Neon'
* Clone the repository
* Choose 'File -> Import -> Grade -> Grade Project'
    * Select the root folder of the whole repository
    * Click 'Finish'
* Right click on 'roboticongame-desktop' in the package explorer (close the welcome screen) and select 'Run As -> Java Application -> DesktopLauncher'
    * If this fails, open 'Run As -> Run Configurations'. On the 'Arguments' tab, set the working directory to '${project-path}/../roboticongame-core/assets/'
    * Otherwise, you should see a mostly black window with some colours in the top left

# Deployment

From the root directory, run `./gradlew desktop:dist`. This will create a jar at `desktop/build/libs`

# Coding Policies

* All commits to master branch should pass tests (this is now automated with Travis)
* Automerges must also be checked and tested before pushing
* Force push only as a last-resort when it's clear that it won't break anything
* Allow Eclipse to auto-format all files (Press CTRL-Shift-F before saving)