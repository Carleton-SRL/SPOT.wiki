# Welcome to SPOT Computer Vision!

Computer vision is a branch of artificial intelligence involving digital systems that can detect and process visual information. It is crucial for the detection and tracking of specific objects in digital images, videos, and other elements because it teaches computers how to identify and analyze images so that they can interpret them and perform actions or propose recommendations based on what they see. In this case, the platforms on the Spacecraft Proximity Operations Testbed detect "target" and "obstacle" platforms using the ZED Camera.


## SETUP Procedure
* [Computer Vision Setup Procedure (Windows Users)](https://github.com/Carleton-SRCL/SPOT/wiki/Computer-Vision-Setup-Procedure-(Windows))
* [Computer Vision Setup Procedure (MAC OS Users)](https://github.com/Carleton-SRCL/SPOT/wiki/Computer-Vision-Setup-Procedure-(MAC-OS))

## Developed Functions

* [Single Camera Calibration (CalibrationProcedure.py)](https://github.com/Carleton-SRCL/SPOT/wiki/Single-Camera-Calibration)
* [ArUco Marker Generation (MarkerGenerator.py)](https://github.com/Carleton-SRCL/SPOT/wiki/ArUco-Marker-Generation)
* [Single Camera, Single ArUco Marker Pose Detection (Live_Pose_Det.py)](https://github.com/Carleton-SRCL/SPOT/wiki/Single-Camera-Single-ArUco-Marker-Pose-Detection)
* [ZED Camera Calibration (stereovision_calibration.py)](https://github.com/Carleton-SRCL/SPOT/wiki/Computer-Vision-Setup-Procedure-(MAC-OS))
* [ZED Camera, Single ArUco Marker Pose Detection (stereovision.py)](https://github.com/Carleton-SRCL/SPOT/wiki/ZED-Camera,-Single-ArUco-Marker-Pose-Detection)



### Calibration_images.py

<details>
  <summary>Click here for raw code</summary>

  ```python
    """
    Allows user to split stereo feed into 2, and capture images for calibration
    
    Written by Ryan McPherson, Oct 2023
    
    Modified from Nicolai Nielsen's YouTube Tutorial
    
    Some code modified from Hayden Arms' CalibrationImageSplitter.py
    
    Use 's' to save photos, take 5-6 photos, and press 'esc' to quit
    
    """
    
    import cv2
    
    cap = cv2.VideoCapture(0)
    
    num = 0
    
    while cap.isOpened():
    
        succes1, img = cap.read()
        height, width, _ = img.shape
        width_cutoff = width // 2
        LeftImage = img[:, :width_cutoff]
        RightImage = img[:, width_cutoff:]
    
        k = cv2.waitKey(5)
    
        if k == 27:
            break
        elif k == ord('s'): # wait for 's' key to save and exit
            cv2.imwrite('images/stereoLeft/imageL' + str(num) + '.png', LeftImage)
            cv2.imwrite('images/stereoRight/imageR' + str(num) + '.png', RightImage)
            print("images saved!")
            num += 1
    
        cv2.imshow('Img 1',LeftImage)
        cv2.imshow('Img 2', RightImage)
    
    # Release and destroy all windows before termination
    cap.release()
    
    cv2.destroyAllWindows()
  ```
</details>

**Purpose**
- This function captures stereo camera images, splits them into the right and left feed, and saves them for future calibration usage.

**Inputs**
- _RightImageDirectory_ 
   - This is the directory where the split right calibration images will be saved.
- _LeftImageDirectory_ 
   - This is the directory where the split left calibration images will be saved.

**Outputs**
- A live feed where the left and right sides of the stereovision camera are split into 2 separate video feeds (stacked: right on top, left on bottom). If the **K** is pressed, the left and right images will be saved to the previously selected directories.


### CCS.py

<details>
  <summary>Click here for raw code</summary>

  ```python
    """
    This is technically version three of stero calibration for the computer vision team, dubbed Clear Cut Stereo (CCS)
    
    This version is a synopsis of CalibrationProcedure,py, stereovision_calibration.py and finally StereoVision_cal_2.py
    
    It is meant to be simple, clear and effective for the production of the needed calibration files.
    Then have supplementary error analysis for calculations for a full diagnostic.
    
    Written by Hayden Arms, November 8th, 2023.
    
    """
    
    # Import needed toolboxes
    import numpy as np
    import cv2 as cv
    import glob
    import matplotlib.pyplot as plt
    import os
    
    
    def main():
        # Calibration Settings
        squareSize = 18  # measured square size in world units (mm)
        chessboardSize = (14, 9)  # size of checker board used (number of squares in col and rows +1)
        Export = True
        ExportDirectory = r'/Users/EightApplesJohnson/Desktop/Uni/Fourth Year/Fall/MAAE 4907/On table Cal'
        ImageDirectoryR = r'/Users/EightApplesJohnson/Desktop/Uni/Fourth Year/Fall/MAAE 4907/On table Cal/ImagesRef/stereoright/*.png'  # directory to cal images
        ImageDirectoryL = r'/Users/EightApplesJohnson/Desktop/Uni/Fourth Year/Fall/MAAE 4907/On table Cal/ImagesRef/stereoleft/*.png'
        FullDiagnostic = True  # Config T/F to run full error diagnositc, set to false to simply output the stereo calibration files
    
        # Full diagnostic Settings
        isVerticalStereo = False  # left-right or up-down stereo camera arrangement
        useCalibrated = True  # calibrated or uncalibrated stereo rectification
    
        # CCS Main Body, Stereo Calibration File Generation and Export.
        imgesL, imgesR, LimgNames, RimgNames = ImageRead(chessboardSize, ImageDirectoryR, ImageDirectoryL)  # Read in Images
    
        # First analyize the checkerboard images for corner positions
        frameSize, objpoints, cornersL, imgpointsL, cornersR, imgpointsR = \
            FindChessCorners(imgesL, imgesR, FullDiagnostic, squareSize, chessboardSize)  # Find corners of checkerboard 
    
        # calibrate each camera individually for initial guess`
        ML_i, DL_i, MR_i, DR_i = InitialSingleCamCal(objpoints, imgpointsL, imgpointsR, frameSize, FullDiagnostic)
    
        # Complete Stereo Calibration using initial camera guesses
        retRMS, CamMatL, DistMatL, CamMatR, DistMatR, RotMat, TranslVec, EssenM, FundM = StereoCal(objpoints, \
                                                                                                   imgpointsL, imgpointsR,
                                                                                                   ML_i, DL_i, MR_i, DR_i,
                                                                                                   frameSize,
                                                                                                   FullDiagnostic)
    
        print("Returned RMS Error for Stero Cal: {}".format(retRMS))
    
        # Export Files
        if Export == True:
            np.save(os.path.join(ExportDirectory, "Left_calibration_matrix"), CamMatL)
            np.save(os.path.join(ExportDirectory, "Left_distortion_coefficients"), DistMatL)
            np.save(os.path.join(ExportDirectory, "Right_calibration_matrix"), CamMatR)
            np.save(os.path.join(ExportDirectory, "Right_distortion_coefficients"), DistMatR)
            np.save(os.path.join(ExportDirectory, "TranslationVector"), TranslVec)
            np.save(os.path.join(ExportDirectory, "RotationVector"), RotMat)
            # camera_model = dict([('ML', CamMatL), ('MR', CamMatR), ('distL', DistMatL),
            #                     ('distR', DistMatR), ('R', RotMat), ('T', TranslVec)])
            # np.save(os.path.join(ExportDirectory,"Camera_model"),camera_model)
    
        # Now enter full diagnostic section
        if FullDiagnostic == True:
            N = len(imgesL)
            mean_error_alt = calc_rms_stereo(objpoints, imgpointsL, imgpointsR, CamMatL, DistMatL, \
                                             CamMatR, DistMatR, RotMat, TranslVec, LimgNames, RimgNames)
            print("Alternative Error Calculation: {}".format(mean_error_alt))
            # DisplayRectifiedImage(CamMatL, DistMatL, CamMatR, DistMatR, frameSize,RotMat, TranslVec)
            # DisparityMap()
    
    
    def DisparityMap():
        pass
    
    
    def DisplayRectifiedImage(Cam_L, Dist_L, Cam_R, Dist_R, frmSz, RotVec, TranslVec):
        RCT = cv.stereoRectify(Cam_L, Dist_L, Cam_R, Dist_R, frmSz, RotVec, TranslVec, 'ZeroDisparity', True, 'Alpha',
                               -1)  # 'Alpha',1
    
        # OpenCV can handle left-right or up-down camera arrangements
        isVerticalStereo = abs(2) > abs(1)
    
    
    def calc_rms_stereo(objectpoints, imgpoints_l, imgpoints_r, A1, D1, A2, D2, R, T, LframeName, RframeName):
        tot_error = 0
        total_points = 0
        frame_error_L = np.ones(len(imgpoints_l))
        frame_error_R = np.ones(len(imgpoints_r))
    
        for i, objpoints in enumerate(objectpoints):
            # calculate world <-> cam1 transformation
            _, rvec_l, tvec_l, _ = cv.solvePnPRansac(objpoints, imgpoints_l[i], A1, D1)
    
            # compute reprojection error for cam1
            rp_l, _ = cv.projectPoints(objpoints, rvec_l, tvec_l, A1, D1)
            l_er = np.sum(np.square(np.float64(imgpoints_l[i] - rp_l)))
            tot_error += l_er
            total_points += len(objpoints)
            frame_error_L[i] = np.sqrt(l_er / len(objpoints))
    
            # calculate world <-> cam2 transformation
            rvec_r, tvec_r = cv.composeRT(rvec_l, tvec_l, cv.Rodrigues(R)[0], T)[:2]
    
            # compute reprojection error for cam2
            rp_r, _ = cv.projectPoints(objpoints, rvec_r, tvec_r, A2, D2)
            r_er = np.sum(np.square(imgpoints_r[i] - rp_r))
            tot_error += r_er
            total_points += len(objpoints)
            frame_error_R[i] = np.sqrt(r_er / len(objpoints))
    
        mean_error = np.sqrt(tot_error / total_points)
    
        Nrng = np.arange(len(frame_error_L))
        f, ax = plt.subplots(1, sharex=True)
        ax.bar(Nrng - 0.2, frame_error_L, width=0.3, color='#F5E338', edgecolor='k', label="Left Feed")
        ax.bar(Nrng + 0.2, frame_error_R, width=0.3, color='#4916F5', edgecolor='k', label="Right Feed")
        ax.axhline(y=mean_error, color='r', linewidth=2, linestyle='--', label="Mean error")
        ax.legend(loc="upper right")
        ax.set_title('Individual Frame Error')
        plt.xlabel('Image Pairs')
        plt.ylabel('RMS Error (Pixel Units)')
    
        print("Image  - Error Correlations")
        frame_error_R = np.transpose([frame_error_R])
        frame_error_L = np.transpose([frame_error_L])
        RframeName = np.transpose([RframeName])
        LframeName = np.transpose([LframeName])
        fullList_R = np.hstack((np.array(frame_error_R, dtype=object), np.array(RframeName, dtype=object)))
        fullList_L = np.hstack((np.array(frame_error_L, dtype=object), np.array(LframeName, dtype=object)))
        print("Left Feed")
        print(fullList_L)
        print("Right Feed")
        print(fullList_R)
    
        return mean_error
    
    
    def ImageRead(chessSz, ImageDirR, ImageDirL):
        # Import Images
        imgesL = sorted(glob.glob(ImageDirL))  # import each image set for each camera lens
        imgesR = sorted(glob.glob(ImageDirR))
        assert len(imgesL) != 0 and len(imgesL) == len(imgesR), "Not an equal amount of left and right images."
    
        N = len(imgesL)  # number of calibration images
        h_img, w_img, _ = cv.imread(imgesL[0]).shape  # image size
    
        # sorted names
        leftImgNames = []
        rightImgNames = []
        for id in range(N):
            leftImgNames.append(imgesL[id].rsplit('/', 1)[1])
            rightImgNames.append(imgesR[id].rsplit('/', 1)[1])
    
        print('{} pairs of stereo images\n'.format(N))
        print('Full Feed Frame Size = {}x{}\n'.format(h_img, w_img))
        print('Chessboard Pattern size (nx,ny) = {}x{}\n'.format(chessSz[0], chessSz[1]))
        return imgesL, imgesR, leftImgNames, rightImgNames
    
    
    def FindChessCorners(imgesL, imgesR, FD, sqSz, chessSz):
        criteria = (cv.TERM_CRITERIA_EPS + cv.TERM_CRITERIA_MAX_ITER, 1000, 1e-5)  # termination criteria for subpix
        # prepare object points, like (0,0,0), (1,0,0), (2,0,0) ....,(6,5,0)
        objp = np.zeros((chessSz[0] * chessSz[1], 3), np.float32)
        objp[:, :2] = np.mgrid[0:chessSz[0], 0:chessSz[1]].T.reshape(-1, 2)
        objp = objp * sqSz  # in mm
        # Arrays to store object points and image points from all the images.
        objpoints = []  # 3d point in real world space
        imgpointsL = []  # 2d points in image plane.
        imgpointsR = []  # 2d points in image plane.
        print("Determining Chessboard Corners for Left and Right feed inputs \n")
        for imgLeft, imgRight in zip(imgesL, imgesR):  # for each image (back and forth in left and right)
            imgL = cv.imread(imgLeft)
            imgR = cv.imread(imgRight)
            gray_img_L = cv.cvtColor(imgL, cv.COLOR_BGR2GRAY)
            gray_img_R = cv.cvtColor(imgR, cv.COLOR_BGR2GRAY)
    
            # Find the chess board corners
            retL, cornersL = cv.findChessboardCorners(gray_img_L, (chessSz[0], chessSz[1]), None)
            retR, cornersR = cv.findChessboardCorners(gray_img_R, (chessSz[0], chessSz[1]), None)
    
            # If found, add object points, image points (after refining them)
            if retL and retR:  # if both detected
                objpoints.append(objp)
                corners2L = cv.cornerSubPix(gray_img_L, cornersL, (11, 11), (-1, -1), criteria)
                corners2R = cv.cornerSubPix(gray_img_R, cornersR, (11, 11), (-1, -1), criteria)
                imgpointsL.append(corners2L)
                imgpointsR.append(corners2R)
                if FD == True:
                    # Draw and display the corners
                    cv.drawChessboardCorners(imgL, chessSz, cornersL, retL)  # draw em on
                    cv.drawChessboardCorners(imgR, chessSz, cornersR, retR)
                    Hori = np.concatenate((imgL, imgR), axis=1)
                    cv.imshow('HORIZONTAL', Hori)
                    cv.waitKey(300)  # manual wait
            else:
                print("Failed Detection")
    
        print("Determination Completed.\n Right Camera Points Found: {} \n Left Camera Points Found: {} \n" \
              .format(len(imgpointsR), len(imgpointsL)))
        cv.destroyAllWindows()
        frameSize = gray_img_L.shape[::-1]
        print("Single Feed Frame Size: {}".format(frameSize))
        return frameSize, objpoints, cornersL, imgpointsL, cornersR, imgpointsR
    
    
    def InitialSingleCamCal(opnts, pntsL, pntsR, frmSz, FD):
        print("Calibrating individual cameras... \n")
        # Calibrate each frame
        ret_L, mtx_L, dist_L, rvecs_L, tvecs_L = cv.calibrateCamera(opnts, pntsL, frmSz, None, None)
        newCameraMatrixL, roi_L = cv.getOptimalNewCameraMatrix(mtx_L, dist_L, frmSz, 1, frmSz)
        ret_R, mtx_R, dist_R, rvecs_R, tvecs_R = cv.calibrateCamera(opnts, pntsR, frmSz, None, None)
        newCameraMatrixR, roi_L = cv.getOptimalNewCameraMatrix(mtx_R, dist_R, frmSz, 1, frmSz)
        if FD == True:
            print("Reprojection error LEFT opencv:{} ".format(ret_L))
            print("Reprojection error RIGHT opencv:{} ".format(ret_R))
            # These are effecttively our initial guesses for each input frame
        print("Initial Guess Completed.\n")
        return newCameraMatrixL, dist_L, newCameraMatrixR, dist_R
    
    
    def StereoCal(objpoints, imgPL, imgPR, CamMatL, distL, CamMatR, distR, frmSz, FD):
        print("Beginning Stereo Calibration")
        criteria_stereo = (cv.TERM_CRITERIA_EPS + cv.TERM_CRITERIA_MAX_ITER, 1000, 1e-5)
        ster_flags = 0
        ster_flags |= cv.CALIB_SAME_FOCAL_LENGTH  # to true
        ster_flags |= cv.CALIB_FIX_ASPECT_RATIO  # to true
        ster_flags |= cv.CALIB_RATIONAL_MODEL
        ster_flags |= cv.CALIB_FIX_K3
        ster_flags |= cv.CALIB_FIX_K4
        ster_flags |= cv.CALIB_FIX_K5
    
        if FD == True:
            print("Flags Total:")
            print(ster_flags)
            print("Criteria:")
            print(criteria_stereo)
        # objectPoints, imagePoints1, imagePoints2, cameraMatrix1, distCoeffs1, cameraMatrix2, distCoeffs2, imageSize
        retRMS, ML_s, dL_s, MR_s, dR_s, RotMat, TranslVec, EssenM, FundM = cv.stereoCalibrate(objpoints, \
                                                                                              imgPL, imgPR, CamMatL, distL,
                                                                                              CamMatR, distR, frmSz, \
                                                                                              criteria=criteria_stereo,
                                                                                              flags=ster_flags)
    
        return retRMS, ML_s, dL_s, MR_s, dR_s, RotMat, TranslVec, EssenM, FundM
    
    
    if __name__ == "__main__":
        main()
        plt.show()
  ```
</details>

**Purpose**
- This function is the improved calibration file, intended to be more clear and effective in producing the needed calibration files. Additionally, supplementary error analysis calculations are carried out for a full diagnostic of the calibration.

**Inputs**
- _squareSize_
   - This is the real world measured size of the squares on the checkerboard in mm.
- _chessboardSize_
   - Like in [CalibrationProcedure.py](#CalibrationProcedurepy), the size of the chessboard is required to determine number of squares on the printout. This is determined by counting the number of columns and rows of full squares (+1). A board with 13 columns and 8 rows of full squares would be input as (14,9) due to it having 13+1 columns and 8+1 rows.

<p align="center">
   <img src="https://github.com/Carleton-SRCL/SPOT/assets/150611284/3e965dcf-cfd2-432c-9347-1dc56eb0396e" width="300">
</p>
<p align="center">
   Figure 6: Chessboard image used in stereo calibration.
</p>

- _ExportDirectory_
   - This is the directory where the right/left calibration matrices, distortion coefficients, and translation/rotation vectors will be stored.
- _ImageDirectoryR_
   - All the captured images from the right camera are stored in this directory.
- _ImageDirectoryL_
   - All the captured images from the left camera are stored in this directory.
- _FullDiagnostic_
   - This variable determines whether the to run the error analysis diagnostic (True) or not (False).

**Outputs**
- _Left_calibration_matrix.npy_
   - This is the calibration matrix of the stereo camera left input calibration matrix.
- _Left_distortion_coefficients.npy_
   - These are the determined distortion coefficients for the stereo camera left lens.
- _Right_calibration_matrix.npy_
   - This is the calibration matrix of the stereo camera right input calibration matrix.
- _Right_distortion_coefficients.npy_
   - These are the determined distortion coefficients for the stereo camera right lens.
- _mean_error_alt_
   - This function takes calibration-related parameters and calculates the mean error using an alternative method involving computing the reprojection errors for both left and right cameras and then calculating the mean error. This provides an additional diagnostic measure for assessing the quality of the stereo calibration. The mean error is a measure of how well the stereo calibration model fits the observed data.

### BFD_RPY_Stereo.py

<details>
  <summary>Click here for raw code</summary>

  ```python
    """
    BFD_RPY_Stereo.py is the live pose detection and conversion into roll, pitch, yaw frame from captured video 
    from a stereo camera. The code from the live stereo feed is able to detect aruco markers, determine their pose 
    convert this data into yaw pitch roll and finally export it into a test file.
    
    This code was written by Austin Dahlseide and further developed by Hayden Arms to work for a stereo feed
    
    November 2023
    
    """
    
    import cv2 as cv
    from cv2 import aruco
    import numpy as np
    import math
    import time
    
    calib_data_path = r"/Users/EightApplesJohnson/Desktop/Uni/Fourth Year/Fall/MAAE 4907/On table Cal"
    L_cam_mat = np.load(calib_data_path + '/Left_calibration_matrix.npy')
    R_cam_mat = np.load(calib_data_path + '/Right_calibration_matrix.npy')
    L_dist_coef = np.load(calib_data_path + '/Left_distortion_coefficients.npy')
    R_dist_coef = np.load(calib_data_path + '/Right_distortion_coefficients.npy')
    r_vectors = np.load(calib_data_path + '/RotationVector.npy')
    t_vectors = np.load(calib_data_path + '/TranslationVector.npy')
    
    # calib_data_path = r"/Users/EightApplesJohnson/Desktop/SterCal_CCS_files/Camera_model.npy"
    # camera_model = np.load(calib_data_path)
    # L_cam_mat = camera_model["ML"]
    # R_cam_mat = camera_model["MR"]
    # L_dist_coef = camera_model["distL"]
    # R_dist_coef = camera_model["distR"]
    # r_vectors = camera_model["R"]
    # t_vectors = camera_model["T"]
    
    
    MARKER_SIZE = 3.33  # centimeters
    marker_dict = aruco.getPredefinedDictionary(aruco.DICT_7X7_1000)
    param_markers = aruco.EstimateParameters()
    
    
    def isRotationMatrix(R):
        Rt = np.transpose(R)
        shouldBeIdentity = np.dot(Rt, R)
        I = np.identity(3, dtype=R.dtype)
        n = np.linalg.norm(I - shouldBeIdentity)
        return n < 1e-6
    
    
    # Calculates rotation matrix to euler angles
    # The result is the same as MATLAB except the order
    # of the euler angles ( x and z are swapped ).
    def rotationMatrixToEulerAngles(R):
        assert (isRotationMatrix(R))
    
        sy = math.sqrt(R[0, 0] * R[0, 0] + R[1, 0] * R[1, 0])
    
        singular = sy < 1e-6
    
        if not singular:
            x = math.atan2(R[2, 1], R[2, 2])
            y = math.atan2(-R[2, 0], sy)
            z = math.atan2(R[1, 0], R[0, 0])
        else:
            x = math.atan2(-R[1, 2], R[1, 1])
            y = math.atan2(-R[2, 0], sy)
            z = 0
    
        return np.array([x, y, z])
    
    
    def DnD(MARKER_SIZE, marker_corners, marker_IDs, frame, cam_mat, dist_coef, rVec, tVec, roll_dict, pitch_dict, yaw_dict,
            timestamp, data_combined):
        # Detect and Draw
        rVec, tVec, _ = aruco.estimatePoseSingleMarkers(marker_corners, MARKER_SIZE, cam_mat, dist_coef)
        total_markers = range(0, marker_IDs.size)
    
        # Append the rotation vector of each marker to the list
        rvecs_list.extend(rVec)
        # Calculate the timestamp as the time elapsed since the start
        timestamp = time.time() - start_time
        for ids, corners, i in zip(marker_IDs, marker_corners, total_markers):
            cv.polylines(frame, [corners.astype(np.int32)], True, (0, 255, 255), 4, cv.LINE_AA)
    
            corners = corners.reshape(4, 2)
            corners = corners.astype(int)
            top_right = corners[0].ravel()
            top_left = corners[1].ravel()
            bottom_right = corners[2].ravel()
            bottom_left = corners[3].ravel()
    
            # -- Obtain the rotation matrix tag->camera
            R_ct = np.matrix(cv.Rodrigues(rVec[i])[0])
            R_tc = R_ct.T
    
            # -- Get the attitude in terms of euler 321 (Needs to be flipped first)
            roll_marker, pitch_marker, yaw_marker = rotationMatrixToEulerAngles(R_flip * R_tc)
    
            # Store Euler angles in dictionaries based on marker ID
            roll_dict[ids[0]] = math.degrees(roll_marker)
            pitch_dict[ids[0]] = math.degrees(pitch_marker)
            yaw_dict[ids[0]] = math.degrees(yaw_marker)
    
            data_combined.append(
                [ids[0], roll_dict[ids[0]], pitch_dict[ids[0]], yaw_dict[ids[0]], tVec[i][0][0], tVec[i][0][1],
                 tVec[i][0][2], timestamp])
    
            # Calculating the distance
            distance = np.linalg.norm(tVec[i])
    
            # Draw the pose of the marker
            point = cv.drawFrameAxes(frame, cam_mat, dist_coef, rVec[i], tVec[i], 4, 4)
            cv.putText(
                frame,
                f"id: {ids[0]} Dist ('z'): {round(distance, 2)}",
                top_right,
                cv.FONT_HERSHEY_PLAIN,
                1.0,
                (0, 0, 255),
                2,
                cv.LINE_AA,
            )
            cv.putText(
                frame,
                f"x:{round(tVec[i][0][0], 1)} y: {round(tVec[i][0][1], 1)} ",
                bottom_right,
                cv.FONT_HERSHEY_PLAIN,
                1.0,
                (0, 0, 255),
                2,
                cv.LINE_AA,
            )
            cv.putText(
                frame,
                "RPY: R=%4.0f  P=%4.0f  Y=%4.0f" % (math.degrees(roll_marker), math.degrees(pitch_marker),
                                                    math.degrees(yaw_marker)),
                top_left,
                cv.FONT_HERSHEY_PLAIN,
                1.0,
                (0, 125, 0),
                2,
                cv.LINE_AA,
            )
            # print(ids, "  ", corners)
        return frame, roll_dict, pitch_dict, yaw_dict, data_combined
    
    
    # --- 180 deg rotation matrix around the x axis
    R_flip = np.zeros((3, 3), dtype=np.float32)
    R_flip[0, 0] = 1.0
    R_flip[1, 1] = -1.0
    R_flip[2, 2] = -1.0
    
    # Record the start time
    start_time = time.time()
    # Initialize
    data_combined_L = []  # List to store combined data
    data_combined_R = []  # List to store combined data
    # Initialize empty dictionaries for Roll, Pitch, and Yaw Angles
    roll_dict_R = {}
    pitch_dict_R = {}
    yaw_dict_R = {}
    roll_dict_L = {}
    pitch_dict_L = {}
    yaw_dict_L = {}
    
    # Initialize an empty list to store the rotation vectors 
    rvecs_list = []
    
    cap = cv.VideoCapture(0)
    cap.set(cv.CAP_PROP_FRAME_WIDTH, 1920)
    cap.set(cv.CAP_PROP_FRAME_HEIGHT, 1080)
    
    while True:
        ret, Fullframe = cap.read()
        if not ret:
            break  # check if imported correctly
    
        h, w, _ = Fullframe.shape  # Split inputs into left and right
        w_c = w // 2
        frame_left = Fullframe[0:h, 0:w_c]
        frame_right = Fullframe[0:h, w_c:w]
        R_gray_frame = cv.cvtColor(frame_right, cv.COLOR_BGR2GRAY)
        L_gray_frame = cv.cvtColor(frame_left, cv.COLOR_BGR2GRAY)
        L_marker_corners, L_marker_IDs, reject = aruco.detectMarkers(L_gray_frame, marker_dict,
                                                                     parameters=aruco.DetectorParameters())
        R_marker_corners, R_marker_IDs, reject = aruco.detectMarkers(R_gray_frame, marker_dict,
                                                                     parameters=aruco.DetectorParameters())
    
        time_stamp = time.time() - start_time
    
        for marker_id in roll_dict_L.keys():
            roll_dict_L[marker_id] = None
            pitch_dict_L[marker_id] = None
            yaw_dict_L[marker_id] = None
        for marker_id in roll_dict_R.keys():
            roll_dict_R[marker_id] = None
            pitch_dict_R[marker_id] = None
            yaw_dict_R[marker_id] = None
    
        # Split into left and right frames and process. Detecting markers in each frame then combining them into a single
        # Reset Euler angles for all marker IDs to None at the beginning of each iteration
    
        # frame for display
        if L_marker_corners:
            L_img, roll_dict_L, pitch_dict_L, yaw_dict_L, combined_data_L = DnD(MARKER_SIZE, L_marker_corners, L_marker_IDs,
                                                                                frame_left, \
                                                                                L_cam_mat, L_dist_coef, r_vectors,
                                                                                t_vectors, \
                                                                                roll_dict_L, pitch_dict_L, yaw_dict_L,
                                                                                time_stamp, data_combined_L)
        else:
            L_img = frame_left
    
        if R_marker_corners:
            R_img, roll_dict_R, pitch_dict_R, yaw_dict_R, combined_data_R = DnD(MARKER_SIZE, R_marker_corners, R_marker_IDs,
                                                                                frame_right \
                                                                                , R_cam_mat, R_dist_coef, r_vectors,
                                                                                t_vectors, \
                                                                                roll_dict_R, pitch_dict_R, yaw_dict_R,
                                                                                time_stamp, data_combined_R)
        else:
            R_img = frame_right
    
        # stack side by side
        Hori = np.concatenate((L_img, R_img), axis=1)
        cv.imshow('HORIZONTAL', Hori)
        key = cv.waitKey(1)
        if key == ord("q"):
            break
    cap.release()
    
    np.savetxt('combined_data_L.csv', data_combined_L, delimiter=',', fmt='%d,%f,%f,%f,%f,%f,%f,%f',
               header="ID,Roll,Pitch,Yaw,tVec_x,tVec_y,tVec_z,time")
    np.savetxt('combined_data_R.csv', data_combined_R, delimiter=',', fmt='%d,%f,%f,%f,%f,%f,%f,%f',
               header="ID,Roll,Pitch,Yaw,tVec_x,tVec_y,tVec_z,time")
    # data_combined.append([ids[0], roll_dict[ids[0]], pitch_dict[ids[0]], yaw_dict[ids[0]], tVec[i][0][0], tVec[i][0][1], tVec[i][0][2], timestamp])
    cv.destroyAllWindows()
  ```
</details>

**Purpose**
-  This function converts live feed from a stereo camera into roll, pitch, and yaw measurements of the detected ArUco markers and exports the data into a test file. 

**Inputs**
- _Left_calibration_matrix.npy_
   - The calibration procedure estimates the intrinsic parameters such as focal lengths and optical centers of the left camera. The resulting camera matrix is then used for undistorting images and mapping 3D points to 2D image coordinates.
- _Right_calibration_matrix.npy_
   - The calibration procedure estimates the intrinsic parameters such as focal lengths and optical centers of the right camera. The resulting camera matrix is then used for undistorting images and mapping 3D points to 2D image coordinates.
- _Left_distortion_coefficients.npy_
   - These are the distortion coefficients and used in the camera calibration functions to correct for distortion effects in the left camera's images.
- _Right_distortion_coefficients.npy_
   - These are the distortion coefficients and used in the camera calibration functions to correct for distortion effects in the right camera's images.
- _RotationVector.npy_
   - In camera calibration and pose estimation, rotation vectors are often obtained as part of the calibration process. They represent the rotation of the camera from its initial position. These rotation vectors are crucial for determining the pose of the camera relative to a known coordinate system.
- _TranslationVector.npy_
   - In stereo vision, the translation vector is crucial for determining the baseline between the left and right cameras. The baseline, along with the focal lengths, is used to compute depth information for 3D reconstruction.

**Outputs**
- _combined_data_L.csv_
   - This file is generated during the execution of the script and contains information about the detected ArUco markers in the left camera's view, along with their corresponding pose and additional details such as ID, Roll/Pitch/Yaw angles, X/Y/Z vectors, and time.
- _combined_data_R.csv_
   - This file is generated during the execution of the script and contains information about the detected ArUco markers in the right camera's view, along with their corresponding pose and additional details such as ID, Roll/Pitch/Yaw angles, X/Y/Z vectors, and time.
- The script displays a horizontal view of the live stereo frames with ArUco markers and pose information. Pressing the 'q' key terminates the script and closes the visualization window. Additionally, various informative messages and details are printed to the console during the calibration and live pose detection processes.

### MultisizeAruco_CVIS_PPL_Integration_v6.py

<details>
  <summary>Click here for raw code</summary>

  ```python
    import cv2 as cv
    from cv2 import aruco
    import numpy as np
    import math
    
    """
    This version (Version 6) showcases the OPTIMIZED complete detection and pose determination of aruco markers of different sizes
    
        - Austin Dahlseide
    """
    
    calib_data_path = r"C:\Users\shiny\OneDrive\Desktop\MAAE4907\ComputerVision\Calibdata\On_Table_Cal"
    L_cam_mat = np.load(calib_data_path + '/Left_calibration_matrix.npy')
    R_cam_mat = np.load(calib_data_path + '/Right_calibration_matrix.npy')
    L_dist_coef = np.load(calib_data_path + '/Left_distortion_coefficients.npy')
    R_dist_coef = np.load(calib_data_path + '/Right_distortion_coefficients.npy')
    r_vectors = np.load(calib_data_path +'/RotationVector.npy')
    t_vectors = np.load(calib_data_path +'/TranslationVector.npy')
    
    marker_dict = aruco.getPredefinedDictionary(aruco.DICT_4X4_50)
    
    param_markers = aruco.EstimateParameters()
    
    # Dictionary to Store Local Position Vectors For Each Chosen Marker ID
    Local_marker_positions = {
        1: {"R_local": np.array([-9.0125, -7.25, -15.0], dtype=np.float32), "Y_4": 7.9, "Face": 4},
        2: {"R_local": np.array([-9.1625, 7.55, -15.0], dtype=np.float32), "Y_4": 22.7, "Face": 4},
        3: {"R_local": np.array([9.1375, -7.20, -15.0], dtype=np.float32), "Y_4": 7.95, "Face": 4},
        4: {"R_local": np.array([8.5875, 7.45, -15.0], dtype=np.float32), "Y_4": 22.6, "Face": 4},
        5: {"R_local": np.array([8.4375, -2.95, -15.0], dtype=np.float32), "Y_4": 4.2, "Face": 1},
        6: {"R_local": np.array([-1.6625, 11.35, -15.0], dtype=np.float32), "Y_4": 26.5, "Face": 1},
        7: {"R_local": np.array([8.1375, -10.55, -15.0], dtype=np.float32), "Y_4": 4.6, "Face": 1},
        8: {"R_local": np.array([-8.9125, -10.35, -15.0], dtype=np.float32), "Y_4": 4.8, "Face": 2},
        9: {"R_local": np.array([-8.8125, 7.95, -15.0], dtype=np.float32), "Y_4": 23.1, "Face": 2},
        10: {"R_local": np.array([7.7275, -10.45, -15.0], dtype=np.float32), "Y_4": 4.7, "Face": 2},
        11: {"R_local": np.array([9.2275, 7.45, -15.0], dtype=np.float32), "Y_4": 22.6, "Face": 2},
        13: {"R_local": np.array([6.0375, -7.5, -15.0], dtype=np.float32), "Y_4": 7.65, "Face": 3},
        14: {"R_local": np.array([-9.1025, 7.45, -15.0], dtype=np.float32), "Y_4": 22.6, "Face": 3},
        15: {"R_local": np.array([-7.5125, -7.45, -15.0], dtype=np.float32), "Y_4": 7.7, "Face": 3},
        21: {"R_local": np.array([-9.8625, 12.8, -15.0], dtype=np.float32), "Y_4": 2.35, "Face": 1},
        22: {"R_local": np.array([-5.9625, 12.75, -15.0], dtype=np.float32), "Y_4": 2.4, "Face": 1},
        23: {"R_local": np.array([-2.0625, 12.75, -15.0], dtype=np.float32), "Y_4": 2.4, "Face": 1},
        24: {"R_local": np.array([0.7375, 4.75, -15.0], dtype=np.float32), "Y_4": 10.4, "Face": 1},
        25: {"R_local": np.array([0.7875, 0.9, -15.0], dtype=np.float32), "Y_4": 14.25, "Face": 1},}  # Format for variables ----> ID#: {"R_local": np.array([rLx, rLy, rLz], dtype=np.float32), "Y_4": 5.0},
    
    # ID 12 is NOT used.
    
    # Define a Dictionary With Marker Sizes Corresponding to Marker IDs
    marker_sizes = {
        1: {"Marker_Size": 6.8},
        2: {"Marker_Size": 6.8},
        3: {"Marker_Size": 6.8},
        4: {"Marker_Size": 6.8},
        5: {"Marker_Size": 6.8},
        6: {"Marker_Size": 6.8},
        7: {"Marker_Size": 6.8},
        8: {"Marker_Size": 6.8},
        9: {"Marker_Size": 6.8},
        10: {"Marker_Size": 6.8},
        11: {"Marker_Size": 6.8},
        13: {"Marker_Size": 6.8},
        14: {"Marker_Size": 6.8},
        15: {"Marker_Size": 6.8},
        21: {"Marker_Size": 3.5},
        22: {"Marker_Size": 3.5},
        23: {"Marker_Size": 3.5},
        24: {"Marker_Size": 3.5},
        25: {"Marker_Size": 3.5},}
    
    """
    # ***IMPORTANT*** Confirm position of ZED camera RELATIVE to Centre of Mass of Chaser Platform
    """
    Z_1 = 14.6   # Translation Distance in the Z-direction From Centre of Chaser Platform to Centre of ZED Camera (in [cm])
    Y_0 = 3.5    # Distance From Top Surface of Chaser Platform to Centre of ZED Camera (in [cm])
    
    """
    THE DISTANCE THESE ARE APART ARE CORRECT. THEIR POSITION IS ****NOT****
    """
    X_1_R = 9.2125  # Translation Distance in the X-direction From Centre of Chaser Platform to Right Lens of ZED Camera (in [cm])
    X_1_L = -2.7375 # Translation Distance in the X-direction From Centre of Chaser Platform to Left Lens of ZED Camera (in [cm])
    
    def calculate_rotation_matrix(pitch_marker):
        C_2_theta = np.array([
            [math.cos(pitch_marker), 0, -1 * math.sin(pitch_marker)],
            [0, 1, 0],
            [math.sin(pitch_marker), 0, math.cos(pitch_marker)]
        ], dtype=np.float32)
        return C_2_theta
    
    def calculate_marker_position(marker_id, R_flip, rVec, tVec, i, is_left_frame):
        if marker_id not in Local_marker_positions: # Skip processing for markers not in the Local_marker_positions dictionary
            return np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan  
        
        R_ct = np.matrix(cv.Rodrigues(rVec[0])[0])
        R_tc = R_ct.T
    
        roll_marker, pitch_marker, yaw_marker = rotationMatrixToEulerAngles(R_flip * R_tc)
    
        roll_deg = math.degrees(roll_marker)
        pitch_deg = math.degrees(pitch_marker)
        yaw_deg = math.degrees(yaw_marker)
    
        # Calculating the distance
        distance = np.linalg.norm(tVec[0])
    
        # Retrieve the data dictionary from the main dictionary
        marker_data = Local_marker_positions.get(marker_id, {"R_local": np.zeros(3), "Y_4": 0.0, "Face": 0})  # Calls Marker Position Vector from Dictionary
        R_local = marker_data["R_local"]                            # Position of the Marker in the Local Coordinate System (Origin at the center of the target platform)
        Y_4 = marker_data["Y_4"]                                    # Distance From Top Surface of the Target Platform to Centre of the ArUco Marker (in [cm])
        Face = marker_data["Face"]
    
        # Calculate rotation matrix based on the pitch angle
        C_2_theta = calculate_rotation_matrix(pitch_marker)         # Euler angle (in this case Pitch) is given in [rad]
    
        # Additional calculations
        Y_2 = Y_4 - Y_0                                             # Distance From the Centre of the ZED Camera to the Centre of the ArUco Marker (in [cm])
        Z_y = math.sqrt((distance * distance) - (Y_2 * Y_2))        # Projection of Marker Distance to ZED Camera From the Side View (y-z) to the Top View (x-z)
    
        X_2 = tVec[0][0][0]                                         # Translation Distance in the X-direction of the Marker Relative to the Centre of the ZED Camera (in [cm])
        Z_2 = math.sqrt((Z_y * Z_y) - (X_2 * X_2))                  # Projection of Marker Distance to ZED Camera From the Side View (y-z) to the Top View (x-z)
    
        if is_left_frame:
            X_1 = X_1_L
        else:
            X_1 = X_1_R
    
        R_global = np.dot(C_2_theta, R_local)                       # Converts From Local Reference Frame to Global Reference Frame
        X_3 = -R_global[0]                                          # Translation Distance in X-direction of the Marker Relative to the Centre of the Target Platform in the Global Frame (in [cm])
        Z_3 = -R_global[2]                                          # Translation Distance in Z-direction of the Marker Relative to the Centre of the Target Platform in the Global Frame (in [cm])
    
        Z_abs = (Z_1 + Z_2 + Z_3)                                   # Displacement in the Z-direction of the Centre of the Target Platform Relative to the Centre of the Chaser Platform (in [cm])
        X_abs = (X_1 + X_2 + X_3)                                   # Displacement in the X-direction of the Centre of the Target Platform Relative to the Centre of the Chaser Platform (in [cm])
    
        R_abs = math.sqrt((Z_abs * Z_abs) + (X_abs * X_abs))        # Distance Between the Centre of the Target Platform and the Centre of the Chaser Platform (in [cm])
    
        # Get the Global Orientation of the Target Platform
        Yaw = pitch_deg
        if Face == 1:
            Yaw += Face_1
        elif Face == 2:
            Yaw += Face_2
        elif Face == 3:
            Yaw += Face_3
        elif Face == 4:
            Yaw += Face_4
    
        # Ignore data from 4.0 cm markers when R_abs is greater than or equal to 70 cm
        if marker_sizes.get(marker_id, {"Marker_Size": 0.0})["Marker_Size"] == 4.0 and R_abs >= 70.0:
            return np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan, np.nan
    
        return roll_deg, pitch_deg, yaw_deg, distance, R_local, C_2_theta, Z_y, X_2, Z_2, R_global, X_3, Z_3, Z_abs, X_abs, R_abs, Yaw
    
    def isRotationMatrix(R):
        Rt = np.transpose(R)
        shouldBeIdentity = np.dot(Rt, R)
        I = np.identity(3, dtype=R.dtype)
        n = np.linalg.norm(I - shouldBeIdentity)
        return n < 1e-6
    
    # Calculates rotation matrix to euler angles (x and z are swapped).
    def rotationMatrixToEulerAngles(R):
        assert (isRotationMatrix(R))
    
        sy = math.sqrt(R[0, 0] * R[0, 0] + R[1, 0] * R[1, 0])
    
        singular = sy < 1e-6
    
        if not singular:
            x = math.atan2(R[2, 1], R[2, 2])
            y = math.atan2(-R[2, 0], sy)
            z = math.atan2(R[1, 0], R[0, 0])
        else:
            x = math.atan2(-R[1, 2], R[1, 1])
            y = math.atan2(-R[2, 0], sy)
            z = 0
    
        return np.array([x, y, z])
    
    def DnD(marker_sizes, marker_corners, marker_IDs, frame, cam_mat, dist_coef, rVec, tVec, roll_dict, pitch_dict, yaw_dict):
        
        for i, ids in enumerate(marker_IDs):
            # Detect and Draw
            marker_size_data = marker_sizes.get(ids[0], {"Marker_Size": 0.0})
            MARKER_SIZE = marker_size_data["Marker_Size"]
    
            if MARKER_SIZE <= 0.0:
                continue  # Skips this iteration
    
            rVec, tVec, _ = aruco.estimatePoseSingleMarkers(marker_corners[i], MARKER_SIZE, cam_mat, dist_coef)
    
            # Append the rotation vector of each marker to the list
            rvecs_list.extend(rVec)      
    
            #-- Obtain the rotation matrix tag->camera
            R_ct = np.matrix(cv.Rodrigues(rVec[0])[0])
            R_tc = R_ct.T
    
            #-- Get the attitude in terms of euler 321 (Needs to be flipped first)
            roll_marker, pitch_marker, yaw_marker = rotationMatrixToEulerAngles(R_flip * R_tc)
    
            # Call the function for each marker in the right frame
            _, _, _, _, _, _, _, _, _, _, _, _, Z_abs, X_abs, R_abs, Yaw = calculate_marker_position(
                ids[0], R_flip, rVec, tVec, i, is_left_frame=False)
            
            # Call the function for each marker in the left frame
            _, _, _, _, _, _, _, _, _, _, _, _, Z_abs, X_abs, R_abs, Yaw = calculate_marker_position(
                ids[0], R_flip, rVec, tVec, i, is_left_frame=True)
    
            # Store Euler angles in dictionaries based on marker ID
            roll_dict[ids[0]] = math.degrees(roll_marker)
            pitch_dict[ids[0]] = math.degrees(pitch_marker)
            yaw_dict[ids[0]] = math.degrees(yaw_marker)
    
            print("Marker ID:",MARKER_SIZE ,"C-C: ", R_abs, "Yaw: ", Yaw)
    
        return frame, roll_dict, pitch_dict, yaw_dict, rVec, tVec
    
    #--- 180 deg rotation matrix around the x axis
    R_flip  = np.zeros((3,3), dtype=np.float32)
    R_flip[0,0] = 1.0
    R_flip[1,1] =-1.0
    R_flip[2,2] =-1.0
    
    # Initialize an Empty List to Store the Path Planning Required Data
    PPL_list = []
    
    # Initialize empty dictionaries for Euler Angles & Centre-to-Centre Distance
    roll_dict_R = {}
    pitch_dict_R = {}
    yaw_dict_R = {}
    R_abs_dict_R = {}
    
    roll_dict_L = {}
    pitch_dict_L = {}
    yaw_dict_L = {}
    R_abs_dict_L = {}
    
    # Initialize an empty list to store the rotation vectors 
    rvecs_list =[]
    
    # Angles to Add to Each Face
    Face_1 = 180
    Face_2 = 90
    Face_3 = 0
    Face_4 = 270
    
    cap = cv.VideoCapture(0)
    cap.set(cv.CAP_PROP_FRAME_WIDTH, 2560)
    cap.set(cv.CAP_PROP_FRAME_HEIGHT, 720)
    cap.set(cv.CAP_PROP_FPS, 30)           # Set FPS Rate
    
    while True:
        ret, Fullframe = cap.read()
        if not ret:
            break # check if imported correctly
    
        # Initialize Empty Lists for Distances in the Left and Right Frames
        distances_left = []
        distances_right = []
        
        # Initialize Empty Lists to Store Global Yaw Values for Both Left and Right Frames
        yaw_values_left = []
        yaw_values_right = []
    
        # Initialize Empty Lists to Store Global X-Y Values for Both Left and Right Frames
        X_left = []
        X_right = []
        Y_left = []
        Y_right = []
    
        h,w,_ = Fullframe.shape # Split inputs into left and right
        w_c = w // 2
        frame_left = Fullframe[0:h, 0:w_c]
        frame_right = Fullframe[0:h, w_c:w]
        R_gray_frame = cv.cvtColor(frame_right, cv.COLOR_BGR2GRAY)
        L_gray_frame = cv.cvtColor(frame_left, cv.COLOR_BGR2GRAY)
        L_marker_corners, L_marker_IDs, reject = aruco.detectMarkers(L_gray_frame, marker_dict, parameters=aruco.DetectorParameters())
        R_marker_corners, R_marker_IDs, reject = aruco.detectMarkers(R_gray_frame, marker_dict, parameters=aruco.DetectorParameters())
    
        # Ensures that rVec and tVec are Defined Outside the Loop
        rVec_L = None
        tVec_L = None
        rVec_R = None
        tVec_R = None
    
        for marker_id in roll_dict_L.keys():
            roll_dict_L[marker_id] = None
            pitch_dict_L[marker_id] = None
            yaw_dict_L[marker_id] = None
            R_abs_dict_L[marker_id] = None
        for marker_id in roll_dict_R.keys():
            roll_dict_R[marker_id] = None
            pitch_dict_R[marker_id] = None
            yaw_dict_R[marker_id] = None
            R_abs_dict_R[marker_id] = None
    
        # Split into left and right frames and process. Detecting markers in each frame then combining them into a single
        # Reset Euler angles for all marker IDs to None at the beginning of each iteration
    
        # frame for display
        if L_marker_corners:
            L_img, roll_dict_L, pitch_dict_L, yaw_dict_L, rVec_L, tVec_L = DnD(marker_sizes, L_marker_corners, L_marker_IDs, frame_left, \
                                                                                               L_cam_mat, L_dist_coef, r_vectors, t_vectors, \
                                                                                               roll_dict_L, pitch_dict_L, yaw_dict_L)
    
            # Calculate and Append the Calculated Centre to Centre Distance and Global Yaw Angle to the List for Left Frame
            for i, ids in enumerate(L_marker_IDs):
                roll_deg, pitch_deg, yaw_deg, distance, _, _, _, _, _, _, _, _, Z_abs, X_abs, R_abs, Yaw = calculate_marker_position(
                    ids[0], R_flip, rVec_L, tVec_L, i, is_left_frame=True)
                distances_left.append(R_abs)
                yaw_values_left.append(Yaw)
                X_left.append(X_abs)
                Y_left.append(Z_abs) # Actually "Z," but for purposes of path planning data labelling it has been changed to Y
                
        else:
            L_img = frame_left
    
        if R_marker_corners:
            R_img, roll_dict_R, pitch_dict_R, yaw_dict_R, rVec_R, tVec_R = DnD(marker_sizes, R_marker_corners, R_marker_IDs, frame_right, \
                                                                                               R_cam_mat, R_dist_coef, r_vectors, t_vectors, \
                                                                                               roll_dict_R, pitch_dict_R, yaw_dict_R)
    
            # Calculate and Append the Calculated Centre to Centre Distance and Global Yaw Angle to the List for Right Frame
            for i, ids in enumerate(R_marker_IDs):
                roll_deg, pitch_deg, yaw_deg, distance, _, _, _, _, _, _, _, _, Z_abs, X_abs, R_abs, Yaw = calculate_marker_position(
                    ids[0], R_flip, rVec_R, tVec_R, i, is_left_frame=False)
                distances_right.append(R_abs)
                yaw_values_right.append(Yaw)
                X_right.append(X_abs)
                Y_right.append(Z_abs) # Actually "Z," but for purposes of path planning data labelling it has been changed to Y
                
        else:
            R_img = frame_right
    
        # Average the Yaw Values of All Detected Markers For Each ZED Camera Frame    
        average_yaw_left = np.nanmean(yaw_values_left)
        average_yaw_right = np.nanmean(yaw_values_right)
    
        # Average the X and Z Distance Values of All Detected Markers For Each ZED Camera Frame
        avg_X_left = np.nanmean(X_left)
        avg_X_right = np.nanmean(X_right)
        avg_Y_left = np.nanmean(Y_left)
        avg_Y_right = np.nanmean(Y_right)
    
        # Average the Centre to Centre Distance and Global Yaw Angle Between the Two Frames
        Yaw_Global = np.nanmean([average_yaw_left, average_yaw_right])
        x = np.nanmean([avg_X_left, avg_X_right])
        y = np.nanmean([avg_Y_left, avg_Y_right])
    
        print("X: ", x, "Y: ", y, "Yaw: ", Yaw_Global)
    
        # Append data to the list
        PPL_list.append([x, y, Yaw_Global])
    
        # stack side by side
        Hori = np.concatenate((L_img, R_img), axis=1) 
        cv.imshow('HORIZONTAL', Hori) 
        key = cv.waitKey(1)
        if key == ord("q") or key == ord('Q'):
            break
    cap.release()
    cv.destroyAllWindows()
  ```
</details>

**Inputs**
- _Left_calibration_matrix.npy_
   - The calibration procedure estimates the intrinsic parameters such as focal lengths and optical centers of the left camera. The resulting camera matrix is then used for undistorting images and mapping 3D points to 2D image coordinates.
- _Right_calibration_matrix.npy_
   - The calibration procedure estimates the intrinsic parameters such as focal lengths and optical centers of the right camera. The resulting camera matrix is then used for undistorting images and mapping 3D points to 2D image coordinates.
- _Left_distortion_coefficients.npy_
   - These are the distortion coefficients and used in the camera calibration functions to correct for distortion effects in the left camera's images.
- _Right_distortion_coefficients.npy_
   - These are the distortion coefficients and used in the camera calibration functions to correct for distortion effects in the right camera's images.
- _RotationVector.npy_
   - In camera calibration and pose estimation, rotation vectors are often obtained as part of the calibration process. They represent the rotation of the camera from its initial position. These rotation vectors are crucial for determining the pose of the camera relative to a known coordinate system.
- _TranslationVector.npy_
   - In stereo vision, the translation vector is crucial for determining the baseline between the left and right cameras. The baseline, along with the focal lengths, is used to compute depth information for 3D reconstruction.
- Aruco Marker Dictionary and Parameters
   - This function uses 4x4 sized Aruco Markers (aruco.DICT_4X4_50), as well as the measured size of the printed Aruco markers. 

**Outputs**
- The primary purpose of the script is to visualize and analyze the detected ArUco markers, calculate their poses, and collect relevant data for further processing by the Path Planning sub-team.
- The console prints information about each detected ArUco marker, including:
   - Marker ID (MARKER_SIZE)
   - Centre-to-centre distance (R_abs)
   - Yaw angle (Yaw)
   - Global X, Y, and Z positions
- This script appends data to a list to be used by Path Planning called PPL_list, which contains information about the global X, Y, and Yaw values.
- The Euler angles for roll, pitch, and yaw are stored in dictionaries (roll_dict_R, pitch_dict_R, yaw_dict_R, roll_dict_L, pitch_dict_L, yaw_dict_L) for each detected marker ID.
- The script displays live stereo feed of adjacent left and right frames with ArUco markers, pose and distance information annotated directly on the feed.


**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**
