### stereovision_calibration.py

<details>
  <summary>Click here for raw code</summary>

  ```python
    import numpy as np
    import cv2 as cv
    import glob
    
    ################ FIND CHESSBOARD CORNERS - OBJECT POINTS AND IMAGE POINTS #############################
    
    chessboardSize = (14,9)
    frameSize = (640,480)
    
    # termination criteria
    criteria = (cv.TERM_CRITERIA_EPS + cv.TERM_CRITERIA_MAX_ITER, 30, 0.001)
    
    
    # prepare object points, like (0,0,0), (1,0,0), (2,0,0) ....,(6,5,0)
    objp = np.zeros((chessboardSize[0] * chessboardSize[1], 3), np.float32)
    objp[:,:2] = np.mgrid[0:chessboardSize[0],0:chessboardSize[1]].T.reshape(-1,2)
    
    size_of_chessboard_squares_mm = 16.1
    objp = objp * size_of_chessboard_squares_mm
    
    # Arrays to store object points and image points from all the images.
    objpoints = [] # 3d point in real world space
    imgpointsL = [] # 2d points in image plane.
    imgpointsR = [] # 2d points in image plane.
    
    
    imagesLeft = sorted(glob.glob('images/stereoLeft/*.png'))
    imagesRight = sorted(glob.glob('images/stereoRight/*.png'))
    
    for imgLeft, imgRight in zip(imagesLeft, imagesRight):
    
        imgL = cv.imread(imgLeft)
        imgR = cv.imread(imgRight)
        grayL = cv.cvtColor(imgL, cv.COLOR_BGR2GRAY)
        grayR = cv.cvtColor(imgR, cv.COLOR_BGR2GRAY)
    
        # Find the chess board corners
        retL, cornersL = cv.findChessboardCorners(grayL, chessboardSize, None)
        retR, cornersR = cv.findChessboardCorners(grayR, chessboardSize, None)
    
        # If found, add object points, image points (after refining them)
        if retL and retR == True:
    
            objpoints.append(objp)
    
            cornersL = cv.cornerSubPix(grayL, cornersL, (11,11), (-1,-1), criteria)
            imgpointsL.append(cornersL)
    
            cornersR = cv.cornerSubPix(grayR, cornersR, (11,11), (-1,-1), criteria)
            imgpointsR.append(cornersR)
    
            # Draw and display the corners
            cv.drawChessboardCorners(imgL, chessboardSize, cornersL, retL)
            cv.imshow('img left', imgL)
            cv.drawChessboardCorners(imgR, chessboardSize, cornersR, retR)
            cv.imshow('img right', imgR)
            cv.waitKey(1000)
    
    
    cv.destroyAllWindows()
    
    
    
    ############## CALIBRATION #######################################################
    
    retL, cameraMatrixL, distL, rvecsL, tvecsL = cv.calibrateCamera(objpoints, imgpointsL, frameSize, None, None)
    heightL, widthL, channelsL = imgL.shape
    newCameraMatrixL, roi_L = cv.getOptimalNewCameraMatrix(cameraMatrixL, distL, (widthL, heightL), 1, (widthL, heightL))
    
    retR, cameraMatrixR, distR, rvecsR, tvecsR = cv.calibrateCamera(objpoints, imgpointsR, frameSize, None, None)
    heightR, widthR, channelsR = imgR.shape
    newCameraMatrixR, roi_R = cv.getOptimalNewCameraMatrix(cameraMatrixR, distR, (widthR, heightR), 1, (widthR, heightR))
    
    
    
    ########## Stereo Vision Calibration #############################################
    
    flags = 0
    flags |= cv.CALIB_FIX_INTRINSIC
    # Here we fix the intrinsic camara matrixes so that only Rot, Trns, Emat and Fmat are calculated.
    # Hence intrinsic parameters are the same
    
    criteria_stereo= (cv.TERM_CRITERIA_EPS + cv.TERM_CRITERIA_MAX_ITER, 30, 0.001)
    
    # This step is performed to transformation between the two cameras and calculate Essential and Fundamenatl matrix
    retStereo, newCameraMatrixL, distL, newCameraMatrixR, distR, rot, trans, essentialMatrix, fundamentalMatrix = cv.stereoCalibrate(objpoints, imgpointsL, imgpointsR, newCameraMatrixL, distL, newCameraMatrixR, distR, grayL.shape[::-1], criteria_stereo, flags)
    
    
    
    
    ########## Stereo Rectification #################################################
    
    rectifyScale= 1
    rectL, rectR, projMatrixL, projMatrixR, Q, roi_L, roi_R= cv.stereoRectify(newCameraMatrixL, distL, newCameraMatrixR, distR, grayL.shape[::-1], rot, trans, rectifyScale,(0,0))
    
    stereoMapL = cv.initUndistortRectifyMap(newCameraMatrixL, distL, rectL, projMatrixL, grayL.shape[::-1], cv.CV_16SC2)
    stereoMapR = cv.initUndistortRectifyMap(newCameraMatrixR, distR, rectR, projMatrixR, grayR.shape[::-1], cv.CV_16SC2)
    
    print("Saving parameters!")
    cv_file = cv.FileStorage('stereoMap.xml', cv.FILE_STORAGE_WRITE)
    
    cv_file.write('stereoMapL_x',stereoMapL[0])
    cv_file.write('stereoMapL_y',stereoMapL[1])
    cv_file.write('stereoMapR_x',stereoMapR[0])
    cv_file.write('stereoMapR_y',stereoMapR[1])
    
    cv_file.release()
  ```
</details>

**Purpose**
- This function is used for stereo camera calibration, to aid ArUco marker detection and pose determination of a stereo (dual lens) camera.

**Inputs**
- _size_of_chessboard_squares_mm_
   - Similar to the previous [CalibrationProcedure.py](https://github.com/Carleton-SRCL/SPOT/wiki/Single-Camera-Calibration), the same calibration is required, but this time for a stereo camera.
   - This variable represents the width in mm of a single square on the checker board.

<p align="center">
   <img src="https://github.com/Carleton-SRCL/SPOT/assets/150611284/3e965dcf-cfd2-432c-9347-1dc56eb0396e" width="300">
</p>
<p align="center">
   Figure 5: Chessboard image used in stereo calibration.
</p>

- _chessboardsize_
  - This represents the size of the chessboard to determine number of squares on the printout, same as [CalibrationProcedure.py](https://github.com/Carleton-SRCL/SPOT/wiki/Single-Camera-Calibration).

**Outputs**
- _stereoMap.xml_
   - This XML file is a plain text file used to store the camera matrix calibration file for both the left and right feed.

- _L_calibration_matrix_
   - This is the stereo camera left input calibration matrix used in [stereovision.py](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera,-Single-ArUco-Marker-Pose-Detection).

- _L_distortion_coefficients_
   - This is the stereo camera left input lens distortion matrix used in [stereovision.py](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera,-Single-ArUco-Marker-Pose-Detection).

- _R_calibration_matrix_
   - This is the stereo camera right input calibration matrix used in [stereovision.py](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera,-Single-ArUco-Marker-Pose-Detection)

- _R_distortion_coefficients_
   - This is the stereo camera right input lens distortion matrix used in [stereovision.py](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera,-Single-ArUco-Marker-Pose-Detection).

**[Click here to go BACK](https://github.com/Carleton-SRCL/SPOT/wiki/Getting-Started-with-Computer-Vision)**