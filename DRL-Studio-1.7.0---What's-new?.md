# New features

### Instant Sync
To speed up application development we have added the **Instant Sync** feature to let you synchronize and upload files on the robot without requesting robot control each time. In this way you can run and test programs from the robot teach pendnat and synchronize pyhton updates with just one click.

![](https://raw.githubusercontent.com/robb19y/DRL-Studio/main/repository/changelog/1.7.0/img_instant_sync.gif)

### Synchronize Report
To give a better feedback of what gets synchronized in your project the **Synchronize Report** has been added.

![](https://raw.githubusercontent.com/robb19y/DRL-Studio/main/repository/changelog/1.7.0/img_sync_report.gif)

### Improved Smart HMI integration with teach pendnat
Integration between Smart HMI and robot teach pendnat has been improved to be more user friendly.

![](https://raw.githubusercontent.com/robb19y/DRL-Studio/main/repository/changelog/1.7.0/img_hmi_improvement.png)

A new **Get Pose Component** has been added to the HMI editor, with this componet is possible to:
* teach and save positions
* move robot to saved positions
* vertically align robot tool
* go to jog screen (if robot program is not running)
* enable manual mode (if robot is inside collaborative zone)

Also a **Status Bar** has been added to let user know the status of the robot: Safe stop, Servo Of, Emergency, Recovery, Task Running.
Remeber to configure the _Task Operating_ signal both on robot and HMI to correctly show the status of the robot program.

### Improved Smart HMI Editor
HMI editor has been improved to let user have a better control on their UI.

