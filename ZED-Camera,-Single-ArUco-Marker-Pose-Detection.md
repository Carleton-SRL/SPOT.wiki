### stereovision.py

<details>
  <summary>Click here for raw code</summary>

  ```python
    import numpy as np
    import cv2
    
    
    # Camera parameters to undistort and rectify images
    cv_file = cv2.FileStorage()
    cv_file.open('stereoMap.xml', cv2.FileStorage_READ)
    
    stereoMapL_x = cv_file.getNode('stereoMapL_x').mat()
    stereoMapL_y = cv_file.getNode('stereoMapL_y').mat()
    stereoMapR_x = cv_file.getNode('stereoMapR_x').mat()
    stereoMapR_y = cv_file.getNode('stereoMapR_y').mat()
    
    
    # Open both cameras
    cap_right = cv2.VideoCapture(2, cv2.CAP_DSHOW)
    cap_left = cv2.VideoCapture(0, cv2.CAP_DSHOW)
    
    
    while(cap_right.isOpened() and cap_left.isOpened()):
    
        succes_right, frame_right = cap_right.read()
        succes_left, frame_left = cap_left.read()
    
        # Undistort and rectify images
        frame_right = cv2.remap(frame_right, stereoMapR_x, stereoMapR_y, cv2.INTER_LANCZOS4, cv2.BORDER_CONSTANT, 0)
        frame_left = cv2.remap(frame_left, stereoMapL_x, stereoMapL_y, cv2.INTER_LANCZOS4, cv2.BORDER_CONSTANT, 0)
    
        # Show the frames
        cv2.imshow("frame right", frame_right)
        cv2.imshow("frame left", frame_left)
    
    
        # Hit "q" to close the window
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break
    
    
    # Release and destroy all windows before termination
    cap_right.release()
    cap_left.release()
    
    cv2.destroyAllWindows()
  ```
</details>

**Purpose** 
- This functions superimposes the detected marker and marker pose on the input stereo camera feed.

**Inputs**
- _R_calibration_data_direc_ = "R_calibration_matrix.npy"
   - Directory of the saved camera calibration matrix for right feed from [stereovision_calibration.py](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera-Calibration).

- _L_calibration_data_direc_ = "L_calibration_matrix.npy"
   - Directory of the saved camera calibration matrix for left feed from [stereovision_calibration.py](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera-Calibration).

- _R_distortion_data_direc_  = "R_distortion_matrix.npy"
   - Directory of the saved camera distortion matrix for right feed from [stereovision_calibration.py](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera-Calibration).

- _L_distortion_data_direc_  = "L_distortion_matrix.npy"
   - Directory of the saved camera distortion matrix for left feed from [stereovision_calibration.py](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera-Calibration).

- _DICT_USED_ = "DICT_4X4_50"
   - The dictionary used for ArUco marker generation.

**Outputs**
- A live feed with the superimposed detected pose and marker outline for both the left and right cameras (stacked: right on top, left on bottom).

**[Click here to go BACK](https://github.com/Carleton-SRCL/SPOT/wiki/Getting-Started-with-Computer-Vision)**