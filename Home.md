## **Welcome to the TurtleBot-Follow-Person wiki!**

This wiki will mostly cover the image processing side of the TurtleBot-Follow-Person project.  For detailed information and instructions on getting started with the TurtleBot, please go check out this repo: [https://github.com/goromal/lab_turtlebot ](https://github.com/goromal/lab_turtlebot ).

To get started, we needed to use ROS to capture frames from the camera mounted to the TurtleBot as well as publish motion commands for the robot.  These motion commands were determined by image processing algorithms that are detailed in the following sections.

### **Code Walkthrough**

**Two Approaches**

As is probably obvious, the goal of this project was to get the TurtleBot following a person by processing images from a single camera feed and determining appropriate motion commands for the TurtleBot based on the image.  The first thing we needed was a way to detect a person in frame.  We started out with a Histograms of Oriented Gradients (HOG) feature descriptor.  This worked well for the most part but had difficulty detecting a person if their clothes were similar colors to the background of the image or if part of the person was out of frame.  This was a big problem because it was very easy for the person to move partially out of frame as the TurtleBot got close to them.  We then moved to using a deep learning dnn module that was trained on thousands of images to detect a variety objects.  The machine learning model files that need to be loaded into the program are found in this repo.  We found that this method of detecting a person worked much better than the HOG approach.  The dnn module wasn't as affected by the background of the scene and could easily detect humans even if they were partially out of frame. The example images for the HOG misdetection and the DNN detection in this repo compare the two approaches.

**Initialize Tracker**

From here on out, all references to lines of code refer to the 'cv_command.py' script.  We'll start with lines 55-77.  These lines initialize the dnn tracker, convert the frame to a blob for object detection, then perform the detection.  OpenCV does all the heavy lifting.  You just need to know which functions to call.  The cool thing about the dnn tracker is that you can classify different objects extremely accurately because of the different images the model has been trained on.  For this project, we only use object 15 (person) in the list of valid objects seen on lines 57-60.  This list of valid objects for tracking is also given here for reference:
		CLASSES = ["background", "aeroplane", "bicycle", "bird", "boat",
			"bottle", "bus", "car", "cat", "chair", "cow", "diningtable",
			"dog", "horse", "motorbike", "person", "pottedplant", "sheep",
			"sofa", "train", "tvmonitor"]

**Locate Detected Object**

Lines 79-106 are focused on finding the tracked person in the camera frame.  The dnn tracker automatically returns a list of objects it found in the frame and classifies each of them as one of the valid objects from the list above.  This is where we get rid of all the detected objects that do not have the 15th classifier (person).  As long as the confidence in the person detection is greater than 0.2, we proceed.  With each detected person, we're given the corners in pixel coordinates of the bounding box that defines the person's location.  The corners of the bounding box are used to find the center and area of the bounding box.  The box (or person) that has the greatest area is stored and later used for commanding the TurtleBot.  This makes it so that the TurtleBot chooses to follow the person that is closest to the camera because the person that is closest will have the bounding box with the greatest area.

**Commanding the TurtleBot**

Lines 108-125 finish off the image processing as well as formulate the commands for the TurtleBot's motion.  Once we've stored the detected person with the biggest bounding box (closest person), we make sure that the person is within a reasonable range for approach (bounding box area of at least 10000 square pixels).  We want the TurtleBot to approach the person until the bounding box has a target area of 150000 square pixels (these square pixel values were determined from trial and error).  We use a proportional controller to turn and move the TurtleBot according to the current distance from the detected person and how far away the person is from being in the center of the frame.  As the calculated bounding box area approaches the target area of 150000 and the box center approaches the center of the frame, the velocity commands for the TurtleBot decrease and are slowly tuned until the target values are achieved.  As the person moves, the TurtleBot is continually commanded to move in an attempt to maintain the person in the center of the frame and at a target distance away.  The 150000 square pixel target area for the bounding box equates to the TurtleBot being about 1-2 feet away from the person.  If the TurtleBot gets too close to the person (bounding box area > 150000) then the TurtleBot backs up so that it doesn't make contact with the person.

### **Conclusion**

And that's about it!  There's more code in the 'cv_command.py' script, but most of it just deals with recording the video or exchanging information with the TurtleBot.  The 'webcam_tracker.py' script has all of the image processing and object tracking code without any commanding of a robot.  You can use this if you're just concerned about the object tracking.  A YouTube video of the final result is found here: [Robot Stalker](https://www.youtube.com/watch?v=_zm6L04LJxY).  If anything, this demonstrates how easy it is to track and detect objects in a camera feed using OpenCV and some pretrained machine learning models.  This can be used in a variety of applications, including robotics, security, or simple hobby projects.









