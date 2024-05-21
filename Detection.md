# Object Detection

An object detection model has been embedded in this system which allows the vehicle to identify FSAE cones within the scene. 

![Detection](https://github.com/Gibson431/ai-in-robotics-41118/assets/69025240/7f9f63e8-7a9b-4b7e-86c1-8094ea59859c)

## Object Detection Approach

The system utilises a custom-trained [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5) network. The network was trained on the [FSOCO](https://universe.roboflow.com/fmdv/fsoco-kxq3s) dataset, a collection of over 7000 training images and over 2000 testing and validation images. 

This allowed the model to successfully be able to detect Formula Student style blue, yellow and orange cones from in-context images over a range of domains - enabling effective real2sim performance transfer. 

## Object Classes

The different objects that the system can detect are as follows: 

- Blue Cone
- Large Orange Cone
- Orange Cone
- Unknown Cone
- Yellow Cone

## Object Detection Pipeline

For this project, the object detector has been packaged into a standalone class. This detector has been built into the simulation environment and can be enabled by creating the simulation as follows: 

`env = RandomTrackEnv(render_mode='detections')`

Doing so will display a separate window showing the real-time detections rendered at every step of the simulation. 

Further, setting this mode will cause the system to reproject the cone bounding boxes into the car's local x,y coordinates. This is done using the pinhole projection model and the use of Pybullet's depth image. These X,Y coordinates serve as the input to the pre-trained model and accurately match the ground truth readings.  

## Performance and Evaluation

The transfer learning was successful as indicated by the promising results within the resultant confusion matrix as evaluated on the testing dataset. 

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/69025240/7431b42a-70bd-4366-ad81-8a815b00764c)

The high true positive rates for the blue and yellow cone classes are of most interest here, as those cones are the ones that will be placed in the world. It is also noted that for this case the false negatives are of less importance given that there will be no additional objects in the world for the detector to confuse. As such, this confusion matrix was deemed acceptable. In a more complex environment, further training would likely yield a better model, this is indicated by the loss curves shown below. 

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/69025240/f3becf7a-a7ee-44cc-bab9-50e29e85b72f)

Whilst the curves have begun to level out, they all still have room for improvement. 