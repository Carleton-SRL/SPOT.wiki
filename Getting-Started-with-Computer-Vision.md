# Welcome to SPOT Computer Vision!

## SETUP Procedure
### Mac Users
*Must have OS version up to at least 10.15.7, otherwise cannot work on Mac.*

1. Install Python 3.8.10 
   - Go to: https://www.python.org/downloads/release/python-380/
   - Select and download "macOS 64-bit installer".

2. Install pip
   - Open terminal and run the following:
   ```python
   python3 -m pip install PACKAGE
   ```

3. Install Xcode

   - For old OS users, sign up as a developer in Apple and download the proper version/ sign up here: https://developer.apple.com/download/all/?q=xcode 
      - For 10.15.7 this is 12.4, otherwise, google your current OS and find the compatible version of Xcode.
   - Activate its licence by opening terminal from your mac applications and run the line: 

   ```python
   sudo xcodebuild -license
   ```

4. Install VSCode

   - A comprehensive guide to downloading/installing VSCode can be found at: https://code.visualstudio.com/docs/languages/python
   - Set up your working folder in VSCode to store your files and such.
   - To check which version of Python you are using, type the following within the terminal: 

   ```python
   python3 -v
   ```

   - Press **Command+Shift+P**, select "Python:select Interpreter", and select "Python Version 3.8".
   - Running the previous command in the terminal now should show python 3.8.10.

5. Ensure wheels are up to date

   - Within the terminal of VScode, run: 
   ```python
   python3 -m pip install --upgrade pip setuptools wheel
   ```

6. Download Numpy

   - Within the terminal of VScode, run: 
   ```python
   python3 -m pip install numpy
   ```
7. Download openCV

   - Within the terminal of VScode, run: 
   ```python
   python3 -m pip install opencv-contrib-python
   ```
   - This could take about 30 min to an hour.

8. Check proper installation

   - To ensure the package has installed correctly in a new python file within VScode, type:
   ```python
   import cv2
   cv2.aruco. 
   ```
   - While typing the second line and leaving the last period open, a large list of functions within the ArUco package should appear for use. Otherwise, try one of the Cvis files to see if it recognizes the functions.


### Windows Users

1. Clear Python
   - Delete all current versions of Python on your computer, otherwise VScode will get confused and try to run the latest version.

2. Install Python
   - Download and install python 3.8.10 from: https://www.python.org/downloads/release/python-380/
      - Select and download "Windows x86-64 executable installer".

3. Install pip

   - pip is automatically installed on Python version 3.8.10. Check if pip is already installed: 
   ```python
   pip help
   ```
   - If installed, you will receive a message explaining how to use the program. If not, it can be installed by running: 
   ```python
   python get-pip.py
   ```
   - If you encounter problems installing pip, you can access https://www.liquidweb.com/kb/install-pip-windows/ for support.
   - Check the pip version by running:
   ```python
   pip --version
   ```
   - Confirm that this is the newest version of pip or update to the newest version by running:
   ```python
   python -m pip install --upgrade pip
   ```
4. Install VSCode

   - A comprehensive guide to downloading/installing VSCode can be found at: https://code.visualstudio.com/docs/languages/python
   - Set up your working folder in VSCode to store your files and such.
   - To check which version of Python you are using, type the following within the terminal: 

   ```python
   python --version
   ```

   - Press **Ctrl+Shift+P**, select "Python: Select Interpreter", and select "Python Version 3.8".
   - Running the previous command in the terminal should now show Python 3.8.10.

5. Ensure wheels are up to date

   - Within the terminal of VScode, run: 
   ```python
   python -m pip install --upgrade pip setuptools wheel
   ```

6. Download Numpy

   - Within the terminal of VScode, run: 
   ```python
   python -m pip install numpy
   ```
7. Download openCV

   - Within the terminal of VScode, run: 
   ```python
   python -m pip install opencv-contrib-python
   ```
   - This could take about 30 min to an hour.

**You have now installed all required libraries!**

## Functions

### CalibrationProcedure.py

<details>
  <summary>Click here for raw code</summary>
  
  ```python
  """
  Used to calibrate the camera and eliminate lens distortion etc etc...

  Pattern used is an 8x13 (8 rows x 13 col) chess board

  Sudo:
  Use Calibration Image Splitter to split original images

  Run a test on the 'right' and 'left' eye on the camera for each package of split images

  Generate the 3x3 calibration matrix for each

  Compare to see if the same.

  Written by Hayden Arms Sep 2023

  """
  import numpy as np
  import cv2
  import os
  import argparse
  import glob

  def main():
      print("Camera calibration beginning")
      dirpathLeft = r'/Users/PathforLeftEye' # "Path to folder containing checkerboard images for calibration"
      dirpathRight = r'/Users/PathforRightEye'
      dirPaths = [dirpathLeft,dirpathRight]
      # 16.1 mm == 0.0121 m
      square_size = 1.61/1000 # m # physical size of squares (manually measured)
      visualize = False
      width = 14
      height = 9

      CamMatrices = []
      DistMatrices = []
      for rpath in dirPaths:
          ret, mtx, dist, rvecs, tvecs = calibrate(rpath, square_size, width, height, visualize)
          print("Completed Calibration")
          print("Path " + rpath + ".....\n")
          CamMatrices.append(mtx)
          DistMatrices.append(dist)

      print("Matrices: ")
      print(np.around(CamMatrices,3))
      print("Measured Distances: ")
      print(np.around(DistMatrices,3))

      # np.save("calibration_matrix", mtx)
      # np.save("distortion_coefficients", dist)

  def calibrate(dirpath, square_size, width, height, visualize=False):
      """ Apply camera calibration operation for images in the given directory path. """

      # termination criteria
      criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)

      # prepare object points, like (0,0,0), (1,0,0), (2,0,0) ....,(8,6,0)
      objp = np.zeros((height*width, 3), np.float32)
      objp[:, :2] = np.mgrid[0:width, 0:height].T.reshape(-1, 2)

      objp = objp * square_size

      # Arrays to store object points and image points from all the images.
      objpoints = []  # 3d point in real world space
      imgpoints = []  # 2d points in image plane.

      # images = os.listdir(dirpath)
      ii = 1
      iiT = len(glob.glob(os.path.join(dirpath,"*.jpg")))
      for image_name in glob.glob(os.path.join(dirpath,"*.jpg")):
          print("Reading Image {}".format(ii))
          img = cv2.imread(image_name)
          gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

          # Find the chess board corners
          ret, corners = cv2.findChessboardCorners(gray, (width, height), None)

          # If found, add object points, image points (after refining them)
          if ret:
              objpoints.append(objp)
              corners2 = cv2.cornerSubPix(gray, corners, (11, 11), (-1, -1), criteria)
              imgpoints.append(corners2)
              # Draw and display the corners
              img = cv2.drawChessboardCorners(img, (width, height), corners2, ret)
              print("\tCorners Detected...")

          if visualize:
              cv2.imshow('img',img)
              cv2.waitKey(0)

          print("Completed {} %, of path".format(100*np.round(ii/iiT,2)))
          ii = ii + 1


      ret, mtx, dist, rvecs, tvecs = cv2.calibrateCamera(objpoints, imgpoints, gray.shape[::-1], None, None)
      # returns camera matrix, distortion coefficients, rotation and translation vectors etc
      return [ret, mtx, dist, rvecs, tvecs]


  if __name__ == "__main__":
     main()
  ```
  </details>

 **Purpose** 
 - This function is used to calibrate and eliminate distortion of a single lens camera, required for ArUco marker detection and pose determination.

 **Input Variables**
 - _size_of_chessboard_squares_mm_
   - To calibrate a camera, a chessboard/checkerboard printout with known dimensions is required to measure lens distortion.
   - This variable represents the width in mm of a single square on the checker board.

<p align="center">
   <img src="https://github.com/Carleton-SRCL/SPOT/assets/150611284/3e965dcf-cfd2-432c-9347-1dc56eb0396e" width="500">
</p>
<p align="center">
   Figure 1: Chessboard image used in calibration.
</p>


- _chessboardsize_
  - The size of the chessboard is also required to determine number of squares on the printout. For example, a board with 13 columns and 8 rows of full squares would be input as (14,9) due to it having 13+1 columns and 8+1 rows.


**Output Variables**
- _calibration_matrix_
   - This output provides a camera calibration matrix that is used in [Live_Pose_Det.py](#Live_Pose_Detpy) for calibration.
- _distortion_coefficients_
   - This output provides a camera distortion matrix that is used in [Live_Pose_Det.py](#Live_Pose_Detpy) to accommodate lens distortion.

### MarkerGenerator.py

<details>
  <summary>Click here for raw code</summary>

  ```python
  import numpy as np
  import cv2 as cv
  from matplotlib import pyplot as plt
  import os

  """
  Auto generates markers to be printed based on a specified dictionary for tracking
  Written by Hayden Arms Sep 2023
  """

  # Source: https://www.makeuseof.com/python-aruco-marker-generator-how-create/
  # Dictionaries: https://docs.opencv.org/3.4/d9/d6a/group__aruco.html#ggac84398a9ed9dd01306592dd616c2c975a9f3ab829fb35fc9ff30e8f809d318e03

  # MAIN
  def main():
      print("OpenCV-Python Version:", cv.__version__)
      #  Marker Generation Param
      aruco_dict = cv.aruco.getPredefinedDictionary(cv.aruco.DICT_4X4_50)
      Method_Select = 2 # 1 == single, 2 == multiple
      Export = 1
      PltMarkers = 0
      ExportDir = r'/Users/finni/Documents/PycharmProjects/CapstoneTest/Photos/MarkerExports'
      preDir = os.getcwd()

      if Method_Select == 1:
          marker_size = 200
          marker_id =  23 # marker ID for dictionary cv::aruco::DICT_6X6_250
          marker_img = generate_single_marker(aruco_dict,marker_size,marker_id,PltMarkers)
          if Export == 1:
              os.chdir(ExportDir)
              cv.imwrite("marker_{}.png".format(marker_id), marker_img)
              os.chdir(preDir)
      elif Method_Select == 2:
          marker_size = 200 # 200 x 200 pixel image
          num_markers = 9 # gen 3 markers
          out_mrkers = generate_bulk_markers(aruco_dict,marker_size,num_markers,PltMarkers)
          if Export == 1:
              os.chdir(ExportDir)
              for ind, item in enumerate(out_mrkers):
                  cv.imwrite("marker_{}.png".format(ind), item)
              os.chdir(preDir)
      else:
          print("Invalid input. Please try again.")


  # FUNCTIONS

  def generate_single_marker(aruco_dict,marker_size,marker_id,pltTF):
      marker_img = cv.aruco.generateImageMarker(aruco_dict, marker_id, marker_size)
      # cv.imwrite("marker_{}.png".format(marker_id), marker_img)
      # marker_img = cv.imread("marker_{}.png".format(marker_id))
      print("Dimensions:", marker_img.shape)
      if pltTF == 1:
          plt
          plt.imshow(marker_img)
          plt.title('Generated Marker'), plt.xticks([]), plt.yticks([])
          plt.show()
      return marker_img

  def generate_bulk_markers(aruco_dict,marker_size,num_markers,pltTF):
      marker_imgs = []
      for marker_id in range(num_markers):
          marker_img = cv.aruco.generateImageMarker(aruco_dict, marker_id, marker_size)
          # cv.imwrite("marker_{}.png".format(marker_id), marker_img)
          marker_imgs.append(marker_img)
      if pltTF == 1:
          _, axs = plt.subplots(num_markers, 1)
          for ind, item in enumerate(marker_imgs):
              print("Dimensions:", item.shape)
              axs[ind].imshow(item)
          plt.show()

      return marker_imgs

  if __name__ == "__main__":
     main()


  # GRAVEYARD

  # testCanny = 0
  # pathtoIm = "/Users/EightApplesJohnson/Desktop/Things/446.JPEG"

  # # Canny Stuff
  # img = cv.imread(pathtoIm, cv.IMREAD_GRAYSCALE)
  # assert img is not None, "file could not be read, check with os.path.exists()"
  # edges = cv.Canny(img,40,100)
  # if testCanny == 1:
  #     plt.subplot(121),plt.imshow(img,cmap = 'gray')
  #     plt.title('Original Image'), plt.xticks([]), plt.yticks([])
  #     plt.subplot(122),plt.imshow(edges,cmap = 'gray')
  #     plt.title('Edge Image'), plt.xticks([]), plt.yticks([])
  #     plt.show()
  ```
</details>


**Purpose**
- This function generates usable ArUco markers that can be printed and therefore used by cameras for pose detection.

**Input Variables**
- _aruco_dict_
   - This is the dictionary that was selected for marker generation. The dictionary used in this project will be "cv.aruco.DICT_7X7_1000".
   - "DICT_7x7" refers to the size of the markers, in this case meaning that the ArUco marker will consist of a grid of 7x7 black and white squares. 
   - With this sized grid, there are 1000 unique markers, which is where "1000" comes from.

<p align="center">
   <img src="https://github.com/Carleton-SRCL/SPOT/assets/150611284/2dc52bdf-d6ac-4c41-95ea-7a2636389407" width="300">
</p>
<p align="center">
   Figure 2: 7x7 ArUco marker.
</p>

- _Method_Select_
   - There are two methods to generating markers:
     1. Method 1 will generate a single marker.
     2. Method 2 will generate the specified amount of markers.

- _num_markers_
   - This variable is only required if Method 2 of _Method_Select_ is used.
   - The specified number of markers to generate is provided using this variable.

<p align="center">
   <img src="https://github.com/Carleton-SRCL/SPOT/assets/150611284/295d2c5d-7e14-4980-a6d3-b493585a2e4f" width="500">
</p>
<p align="center">
   Figure 3: Generated ArUco output with a request of 9 markers.
</p>

- _Export_
   - This variable determines the export type (either 1 or 0).
   - Setting to 1 will export the generated markers, otherwise they are not exported (ie. set to 0).

- _PltMarkers_
   - This variable determines whether to plot the markers or not (either 1 or 0).
   - Setting to 1 will plot the generated markers, otherwise they are not plotted (ie. set to 0).

- _ExportDir_
   - A Directory is required for the exported markers to be saved in, which is specified here.

**Outputs**
- Depending on the specified values of _Export_ and _PltMarkers_ it will save the generated markers as .pngs to the specified directory and/or plot the markers.



### Live_Pose_Det.py
**Purpose** 
- This function superimposes the detected ArUco marker and marker pose on the input camera feed (single camera feed).

**Input Variables**
- _DICT_USED_ = "DICT_4X4_50"
   - The dictionary used for ArUco marker generation.

- _OUTPUT_IMAGE_WIDTH_ = 600
   - This is the width of the output video feed in pixels.

- _calibration_data_direc_
   - The directory of the saved camera calibration matrix generated in [CalibrationProcedure.py](#CalibrationProcedurepy).

- _distortion_data_direc_
   - The directory of the saved camera distortion matrix generated in [CalibrationProcedure.py](#CalibrationProcedurepy).

**Outputs**
- The superimposed detected pose and marker outline are output to and visible on a live camera feed.

<p align="center">
   <img src="https://github.com/Carleton-SRCL/SPOT/assets/150611284/47266382-6b44-425e-88f2-3c633bc54162" width="500">
</p>
<p align="center">
   Figure 4: Superimposed pose determination on live feed of ArUco marker.
</p>

### Stereovision_calibration.py
**Purpose**
- This function is used for stereo camera calibration, to aid ArUco marker detection and pose determination of a stereo (dual lens) camera.

**Inputs**
- _size_of_chessboard_squares_mm_
   - As in the previous [CalibrationProcedure.py](#CalibrationProcedurepy), the same calibration is required, but this time for a stereo camera.
   - This variable represents the width in mm of a single square on the checker board.

_Insert chessboard image_

- _chessboardsize_
  - This represents the size of the chessboard to determine number of squares on the printout, same as [CalibrationProcedure.py](#CalibrationProcedurepy).

**Outputs**
- _stereoMap.xml_
   -This XML file is a plain text file used to store the camera matrix calibration file for both the left and right feed.

- _L_calibration_matrix_
   - This is the stereo camera left input calibration matrix used in [stereovision.py](stereovisionpy).

- _L_distortion_coefficients_
   - This is the stereo camera left input lens distortion matrix used in [stereovision.py](stereovisionpy).

- _R_calibration_matrix_
   - This is the stereo camera right input calibration matrix used in [stereovision.py](stereovisionpy)

- _R_distortion_coefficients_
   - This is the stereo camera right input lens distortion matrix used in [stereovision.py](stereovisionpy).


### stereovision.py
**Purpose** 
- This functions superimposes the detected marker and marker pose on the input stereo camera feed.

**Inputs**
- _R_calibration_data_direc_ = "R_calibration_matrix.npy"
   - Directory of the saved camera calibration matrix for right feed from [Stereovision_calibration.py](Stereovision_calibrationpy).

- _L_calibration_data_direc_ = "L_calibration_matrix.npy"
   - Directory of the saved camera calibration matrix for left feed from [Stereovision_calibration.py](Stereovision_calibrationpy).

- _R_distortion_data_direc_  = "R_distortion_matrix.npy"
   - Directory of the saved camera distortion matrix for right feed from [Stereovision_calibration.py](Stereovision_calibrationpy).

- _L_distortion_data_direc_  = "L_distortion_matrix.npy"
   - Directory of the saved camera distortion matrix for left feed from [Stereovision_calibration.py](Stereovision_calibrationpy).

- _DICT_USED_ = "DICT_4X4_50"
   - The dictionary used for ArUco marker generation.

**Outputs**
- A live feed with the superimposed detected pose and marker outline for both the left and right cameras (stacked: right on top, left on bottom).

### Calibration_images.py
**Purpose**
- This function captures stereo camera images, splits them into the right and left feed, and saves them for future calibration usage.

**Inputs**
- _RightImageDirectory_ 
   - This is the directory where the split right calibration images will be saved.
- _LeftImageDirectory_ 
   - This is the directory where the split left calibration images will be saved.

**Outputs**
- A live feed where the left and right sides of the stereovision camera are split into 2 separate video feeds (stacked: right on top, left on bottom). If the **K** is pressed, the left and right images will be saved to the previously selected directories.


**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**
