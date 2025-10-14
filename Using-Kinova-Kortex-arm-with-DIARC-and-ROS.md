This page will walk through a simple DIARC configuration for using a Kinova Kortex arm. The DIARC configuration
is located in at `config/src/main/java/edu/tufts/hrilab/config/kinova/KinovaDemo.java`

### ROS setup

First, you'll need to install ROS, and the kortex ros packages on your machine.

https://github.com/Kinovarobotics/ros_kortex

Then, you'll need to follow the steps [here](https://github.com/mscheutz/diarc/wiki/DIARC-ROS) to configure
DIARC for use with ROS.

The specific diarc.rosPackages settings needed for this configuration are `diarc.rosPackages=kortex`.

### DIARC KinovaDemo.java

The KinovaDemo.java is a standard DIARC configuration that consists of two DIARC components:
1. MoveItComponent that is configured for the kinova kortex gen3 arm
```
createInstance(MoveItComponent.class, "-config kortex.json");
```

2. GoalManager that is configured with a simple action script (ASL) for executing an simple action on the kinova arm. Note also that this component is configured to execute this action on startup with the `-goal startKinova(self)` argument 
```
    createInstance(edu.tufts.hrilab.action.GoalManagerComponent.class,
                    "-goal startKinova(self)" +
                    "-beliefinitfile agents/agents.pl " +
                    "-asl kinova/kinova_examples.asl ");
```

### Running Things

1. roslaunch the kortex drive. For example, 
```
roslaunch kortex_driver kortex_driver.launch ip_address:=10.0.100.239 start_rviz:=false gripper:=robotiq_2f_85
```
More detailed options can be found [here](https://github.com/Kinovarobotics/ros_kortex/blob/melodic-devel/kortex_driver/readme.md)

2. launch the DIARC configuration
```
./gradlew launch -Pmain=edu.tufts.hrilab.config.kinova.KinovaDemo
```

If everything is set up correctly, you should see the gripper on the arm go through a series of open and close motions.