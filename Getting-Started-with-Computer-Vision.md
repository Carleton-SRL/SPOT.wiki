# Welcome to SPOT Computer Vision!

Computer vision is a branch of artificial intelligence involving digital systems that can detect and process visual information. It is crucial for the detection and tracking of specific objects in digital images, videos, and other elements because it teaches computers how to identify and analyze images so that they can interpret them and perform actions or propose recommendations based on what they see. In this case, the platforms on the Spacecraft Proximity Operations Testbed detect "target" and "obstacle" platforms using the ZED Camera.


## SETUP Procedure
This guide will help install all required coding languages, IDEs, and libraries necessary for Computer Vision.
* [Computer Vision Setup Procedure (Windows Users)](https://github.com/Carleton-SRCL/SPOT/wiki/Computer-Vision-Setup-Procedure-(Windows))
* [Computer Vision Setup Procedure (MAC OS Users)](https://github.com/Carleton-SRCL/SPOT/wiki/Computer-Vision-Setup-Procedure-(MAC-OS))

## Developed Functions
These are the developed computer vision functions.
* [ArUco Marker Generation (MarkerGenerator.py)](https://github.com/Carleton-SRCL/SPOT/wiki/ArUco-Marker-Generation)
#### Single Camera
* [Single Camera Calibration (CalibrationProcedure.py)](https://github.com/Carleton-SRCL/SPOT/wiki/Single-Camera-Calibration)
* [Single Camera, Single ArUco Marker Pose Detection (Live_Pose_Det.py)](https://github.com/Carleton-SRCL/SPOT/wiki/Single-Camera-Single-ArUco-Marker-Pose-Detection)
#### Stereo Camera (Single ArUco Marker)
* [ZED Camera Calibration (stereovision_calibration.py)](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera-Calibration)
* [ZED Camera, Single ArUco Marker Pose Detection (stereovision.py)](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera,-Single-ArUco-Marker-Pose-Detection)
#### Stereo Camera (Multiple ArUco Markers)
* [Optimized ZED Camera Calibration (CCS.py)](https://github.com/Carleton-SRCL/SPOT/wiki/Optimized-ZED-Camera-Calibration)
* [ZED Camera, Multiple ArUco Marker Pose Detection (BFD_RPY_Stereo.py)](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera,-Multiple-ArUco-Marker-Pose-Detection)
* [ZED Camera, Multiple ArUco Marker Pose Detection with Varying ArUco Size (MultisizeAruco_CVIS_PPL_Integration_v6.py)](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera,-Multiple-ArUco-Marker-Pose-Detection-with-Varying-ArUco-Size)
* [ZED Camera Finalized ArUco Pose Estimation (MULTI_AR_VIS_BASE_WO.py)](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera-Finalized-ArUco-Pose-Estimation)

#### Object Detection
* [Adaptive Object Detection and Image Processing (ADPT_HA.py)](https://github.com/Carleton-SRCL/SPOT/wiki/Adaptive-Object-Detection-and-Image-Processing)
* [Obstacle Detection and Image Processing (ODC_SS.py)](https://github.com/Carleton-SRCL/SPOT/wiki/Obstacle-Detection-and-Image-Processing)
* [Obstacle Distance Determination through Depth Mapping (SDM_AC.py)](https://github.com/Carleton-SRCL/SPOT/wiki/Obstacle-Distance-Determination-through-Depth-Mapping)

### Final Code
Functions [_MULTI_AR_VIS_BASE_WO.PY_](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera-Finalized-ArUco-Pose-Estimation), [_ODC_SS.py_](https://github.com/Carleton-SRCL/SPOT/wiki/Obstacle-Detection-and-Image-Processing), [_SDM_AC.py_](https://github.com/Carleton-SRCL/SPOT/wiki/Obstacle-Distance-Determination-through-Depth-Mapping), [_ADPT_HA.py](https://github.com/Carleton-SRCL/SPOT/wiki/Adaptive-Object-Detection-and-Image-Processing)_ cooperatively generate the final Computer Vision output sent to the Path Planning subteam.

**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**
