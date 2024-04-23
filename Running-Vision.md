Building Vision
---------------
    // set this gradle property
    diarc.enableVision=true

    $ ./gradlew assemble

    // or to build just vision
    $ ./gradlew :vision:compileJava

#### Tips

Vision can take a while to compile, so if you have multiple cores, you should take advantage of them. In your gradle.properties file, set the number of cores you'd like to use:

    diarc.make.j=12

CAUTION: make sure you actually have the number of cores you set, otherwise you risk bringing your machine to its knees.


Running Vision
--------------

Start a VisionComponent:

    $ ./gradlew launch -Pmain=edu.tufts.hrilab.vision.VisionComponent

Passing Additional Args
-----------------------

To pass run-time arguments to a VisionComponent (or any TRADE Component for that matter) start the component with --args=“<arguments>”. By default, a VisonComponent starts with “-capture default.xml” which is a USB camera using the v4l2 driver. To see the complete list of supported options, start the VisionComponent with “-help”:

    $ ./gradlew launch -Pmain=edu.tufts.hrilab.vision.VisionComponent --args="--help"