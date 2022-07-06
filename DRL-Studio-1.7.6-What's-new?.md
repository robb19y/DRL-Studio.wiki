## New Features

### Save Sub Task Skill (UtilsLib PowerUp 1.2.4)
Latest release of UtilsLib PowerUp has a new function/skill to save Task Builder or Task Writer programs as Sub programs that can be called from other tasks. 

Just add at the begining of program the SaveTask skill e specify the name you want to give to the task.

![](https://github.com/robb19y/DRL-Studio/blob/main/repository/changelog/1.7.6/sav_sub_task.png?raw=true)

Then from any other program you can run the saved task with function:
`sub_program_run("TASK01")`

You can also check the _checkapp_example21_hmi_sub_program.py_ working example to see how to execute sub task from a customized HMI:

![](https://github.com/robb19y/DRL-Studio/blob/main/repository/changelog/1.7.6/hmi_sub_task.png?raw=true)
