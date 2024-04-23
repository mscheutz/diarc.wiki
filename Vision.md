
-   The Vision Component is a package responsible for running all image processing and computer vision related tasks. Vision is capable of operating on live camera feeds (e.g., mono RGB, stereo RGB, Kinect, Asus Xtion, etc.), images from file (e.g., jpg, .pcd, etc.), and video (.avi, .oni, etc.).
-   Vision's front end and control structures are implemented in Java while the bulk of the code is implemented in native code and makes extensive use of native third party libraries (e.g., OpenCV, PCL, etc.). Please see the Vision Architecture diagram in the pdf linked below for a high level overview.
-   The native side of vision is highly parallelized and runs on Java threads started and controlled from Camera.java, Detector.java, Tracker.java, and ImageProcessor.java.
-   **More documentation can be found here:** <http://hrilab.tufts.edu/vision/VisionDoc.pdf>

Table of Contents
================================
[Required Dependencies](Required Dependencies)

[Optional Dependencies](Optional Dependencies)

[Running Vision](Running Vision)

[Debugging Vision (c/c++)](Debugging Vision)

[Adding Vision Capabilities](Adding Vision Capabilities)

[Known Bugs](Known Bugs)