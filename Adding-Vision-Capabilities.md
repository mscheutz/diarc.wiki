This is a rough sketch for adding a new ImageProcessor to the VisionComponent. There is a similar process for adding a new Detector or Tracker. This will be expanded in a future release.

Adding an ImageProcessor
------------------------

To add a new image processing capability to the DIARC Vision framework, you will need to follow these steps:

-   Create a new ImageProcessor class in <ADE-Vision>/native/imgproc
    -   Follow the naming convention by appending “Processor” to the class and file names (eg, FancyFeatureProcessor.hpp/.cpp).
-   Ensure that FancyFeatureProcessor inherits from ImageProcessor.
-   Implement the required method:
    -   handleNotification -- This is where the core of image processing work is performed.
-   Optionally, override any additional methods (marked as virtual in ImageProcessor.hpp):
    -   init, cleanup, etc...
-   Add a unique FancyFeatureProcessor enum to the enum in ImageProcessor.hpp
-   Add the appropriate initialization code to the getInstance factory method in ImageProcessor.cpp
-   Add FancyFeatureProcessor.cpp to the SOURCES list in the <ADE-Vision>/native/imgproc/CMakeLists.txt file so that things get compiled.
-   Add the FancyFeatureProcessor to the configuration file located in <ADE-Vision>/native/data/imgProcs/imgProcs.xml. The processor must be in the config file in order to be available to the system.
-   Finally, clean everything with “./ant clean”, and then rebuild vision with “./ant vision”. You need to clean first because CMake doesn't do a good job of detecting that SWIG related things need to be rebuilt.

Adding Other VisionProcessors
-----------------------------

Adding an ObjectDetector, ObjectTracker, SaliencyProcessor, or ValidationProcessor is a very similar procedure so I won't bother with the step-by-step instructions for each kind of processor. The obvious differences being that SaliencyProcessors will inherit from the SaliencyProcessor and similarly for the others. Additionally, the required and optional methods to be implemented will be slightly different for each processor. This should be obvious by looking at the headers of the base classes and looking for the pure virtual methods (= 0, those are the required methods), and virtual methods (those are the optional methods).
