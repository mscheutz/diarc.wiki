### OpenCV Tracking Module

OpenCV Trackers are not included in the pre-built binaries, at least not for Ubuntu 18.04.
To avoid having to install from source, use this PPA.

Ubuntu 18.04:
```
sudo add-apt-repository ppa:alfonsosanchezbeato/opencv-tracking
sudo apt-get install libopencv-contrib-dev
```
Ubuntu 20.04
TBD

### Agile Grasp


Based on AgileGrasp package (without the ROS dependencies)

Install dependency (Linear Algebra):

     $ sudo apt install liblapack-dev


Clone source:

     $ git clone https://github.com/evankrause/agile_grasp.git


Make and install:

cd into the directory that you just cloned and then:

     $ mkdir build && cd build && cmake .. && sudo make install


Remember to clean and (re)build vision.

### GStreamer

INSTALL

Install dependencies:

     $ sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev

Then configure vision to use GSteamer

    cd <ADE-VISION>/native/build
    ccmake ..
    set USE_GSTREAMER to ON

On some versions of Ubuntu some headers get installed in the wrong directory, so copying them to where they should be will get things working in the VisionComponent.

    sudo cp /usr/lib/x86_64-linux-gnu/gstreamer-1.0/include/gst/gstconfig.h /usr/include/gstreamer-1.0/gst/gstconfig.h
