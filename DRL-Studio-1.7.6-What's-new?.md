## New Features

### Save Sub Task Skill (UtilsLib PowerUp 1.2.4)
Latest release of UtilsLib PowerUp has a new function/skill to save Task Builder or Task Writer programs as Sub programs that can be called from other tasks. 

Just add at the begining of program the SaveTask skill e specify the name you want to give to the task.

![](https://github.com/robb19y/DRL-Studio/blob/main/repository/changelog/1.7.6/sav_sub_task.png?raw=true)

If you prefer also custom code can be used to save the task instead of the skill:

```python
import powerup.utils as utils
utils.task_to_sub("TASK01")
```

Then from any other program you can run the saved task with function:

```python
sub_program_run("TASK01")
```

You can also check the _checkapp_example21_hmi_sub_program.py_ working example to see how to execute sub task from a customized HMI:

![](https://github.com/robb19y/DRL-Studio/blob/main/repository/changelog/1.7.6/hmi_sub_task.png?raw=true)

### OPCUA Bridge (Background PowerUp 1.1.3)
With this new release of Background PowerUp you can launch an OPCUA server that will make robot data available to other OPCUA nodes.

Available data are: 
- Robot Modbus Holding Registers
- Robot Modbus Coils
- 100 General Purpose String Registers
- 100 General Purpose Integer Registers
- 100 General Purpose Float Registers
- CheckApp functions

To run the OPCUA brdige it takes just one line of code inside a background task:

```python
background.OPCUABridge(robot_ip="192.168.1.68", hub_ip="192.168.1.215")
```

Then if you connect from an OPCUA client you will see all available data nodes:

![](https://github.com/robb19y/DRL-Studio/blob/main/repository/changelog/1.7.6/opcua_client.png?raw=true)

### New Smart HMI Working Examples (CheckApp PowerUp 1.7.3)
New Working examples showing the usage of customized Smart HMI have been added.
Also source code of the **Path Recording** demo presented at Automatica 2022 is available.

See example: _checkapp_example22_hmi_path_recording.py_

![](https://github.com/robb19y/DRL-Studio/blob/main/repository/changelog/1.7.6/auto.png?raw=true)

### New Hub Firmware Release (1.7.0)
Finally new firmware release is available!
This new version is based on last Raspberry OS and support both raspberry 3 and raspberry 4.
Also more advanced network settings are available to configure the wired network and improve signal of WiFi. 

![](https://github.com/robb19y/DRL-Studio/blob/main/repository/changelog/1.7.6/firmware.png?raw=tru)

You can [Download](https://www.homberger-robotica.com/prodotti/homberger-hub/) the new firmware image from the Homberger Hub website.

### DRL Studio 1.7.6
- Added space bar to checkapp Smart HMI
- Improved network scan function
