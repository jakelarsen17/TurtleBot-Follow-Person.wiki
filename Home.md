## **Welcome to the TurtleBot-Follow-Person wiki!**

This wiki will mostly cover the image processing side of the TurtleBot-Follow-Person project.  For detailed information and instructions on getting started with the TurtleBot, please go check out this repo: [https://github.com/goromal/lab_turtlebot ](https://github.com/goromal/lab_turtlebot ).

To get started, we needed to use ROS to capture frames from the camera mounted to the TurtleBot as well as publish motion commands for the robot.  These motion commands were determined by image processing algorithms that are detailed in the following sections.

### **Code Walkthrough**

As is probably obvious, the goal of this project was to get the TurtleBot following a person by processing images from a single camera feed and determining appropriate motion commands for the TurtleBot based on the image.  The first thing we needed was a way to detect a person in frame.  We started out with a Histograms of Oriented Gradients (HOG) feature descriptor.  This worked well for the most part but had difficulty detecting a person if their clothes were similar colors to the background of the image or if part of the person was out of frame.  This was a big problem because it was very easy for the person to move partially out of frame as the TurtleBot got close to them.  We then moved to using a deep learning dnn module that was trained on thousands of images to detect a variety objects.  The machine learning model files that need to be loaded into the program are found in this repo.  We found that this method of detecting a person worked much better than the HOG approach.  The dnn module wasn't as affected by the background of the scene and could easily detect humans even if they were partially out of frame.  Figure 1 shows the misdetection of a person by the HOG tracker when the person was partially out of frame as well as the correct detection executed by the dnn tracker.






