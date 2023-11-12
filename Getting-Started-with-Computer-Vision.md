# Welcome to SPOT Computer Vision!

## SETUP Procedure
### Mac Users
*Must have OS version up to at least 10.15.7, otherwise cannot work on Mac*

1. Install Python 3.8.10 
   - Go to: https://www.python.org/downloads/release/python-380/
   - Select and download "macOS 64-bit installer"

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
   - While typing the second line and leaving the last period open, a large list of functions within the aruco package should appear to use. Otherwise try out one of the Cvis files to see if it recognizes the functions.


### Windows Users

1. Clear Python
   - Delete all current versions of Python on your computer, otherwise VScode will get confused and try to run the latest version

2. Install Python
   - Download and install python 3.8.10 from: https://www.python.org/downloads/release/python-380/
      - Select and download "Windows x86-64 executable installer"

3. Install pip

   - pip is automatically installed on Python version 3.8.10. Check if pip is already installed: 
   ```python
   pip help
   ```
   - If installed, you will receive a message explaining how to use the program. If not, it can be installed by running: 
   ```python
   python get-pip.py
   ```
   - If you encounter problems installing pip, you can access: https://www.liquidweb.com/kb/install-pip-windows/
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

   - Press **Ctrl+Shift+P**, select "Python:select Interpreter", and select "Python Version 3.8".
   - Running the previous command in the terminal now should show python 3.8.10.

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

**Purpose** 
- This function is used to calibrate and eliminate distortion of a single lens camera, required for ArUco marker detection and pose determination.

**Input Variables**
- _size_of_chessboard_squares_mm_
   - To calibrate a camera, a chessboard/checkerboard printout with known dimensions is required to measure lens distortion.
   - This variable represents the width in mm of a single square on the checker board.

_Insert chessboard image_

- _chessboardsize_
  - The size of the chessboard is also required to determine number of squares on the printout. For example, a board with 13 columns and 8 rows of full squares would be input as (14,9) due to it having 13+1 columns and 8+1 rows


**Output Variables**
- _calibration_matrix_
   - This output provides a camera calibration matrix that is used in following functions for calibration.
- _distortion_coefficients_
   - This output provides a camera distortion matrix that is used in following functions for lens distortion.

### MarkerGenerator.py

**Purpose**
- This function generates usable ArUco markers that can be printed and therefore used by cameras for pose detection.

**Input Variables**
- _aruco_dict_
   - This is the dictionary that was selected for marker generation. The dictionary used in this project will be "cv.aruco.DICT_7X7_1000".
   - "DICT_7x7" refers to the size of the markers, in this case meaning that the ArUco marker will consist of a grid of 7x7 black and white squares. 
   - With this sized grid, there are 1000 unique markers, which is where "1000" comes from.

- _Method_Select_
   - There are two methods to generating markers:
     1. Method 1 will generate a single marker.
     2. Method 2 will generate the specified amount of markers.

- _num_markers_
   - This variable is only required if Method 2 of _Method_Select_ is used.
   - The specified number of markers to generate is provided using this variable.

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
- _DICT_USED_ = "DICT_7X7_50"
   - The dictionary used for ArUco marker generation.

- _OUTPUT_IMAGE_WIDTH_ = 600
   - This is the width of the output video feed in pixels.

- _calibration_data_direc_
   - The directory of the saved camera calibration matrix (generated in [CalibrationProdecure.py](#CalibrationProdecure.py)).

- _distortion_data_direc_
   - The directory of the saved camera distortion matrix (generated in [CalibrationProdecure.py](#CalibrationProdecure.py)).


**Outputs**
- The superimposed detected pose and marker outline are output to and visible on a live camera feed.


### Stereovision_calibration.py
**Purpose**
- This function is used for stereo camera calibration, to aid ArUco marker detection and pose determination of a stereo (dual lens) camera.

**Inputs**
- _size_of_chessboard_squares_mm_
   - As in the previous [CalibrationProdecure.py](#CalibrationProdecure.py), the same calibration is required, but this time for a stereo camera.
   - This variable represents the width in mm of a single square on the checker board.

_Insert chessboard image_

- _chessboardsize_
  - This represents the size of the chessboard to determine number of squares on the printout, same as [CalibrationProdecure.py](#CalibrationProdecure.py).

**Outputs**
- _stereoMap.xml_
   -This XML file is a plain text file used to store the camera matrix calibration file for both the left and right feed.

- _L_calibration_matrix_
   - This is the stereo camera left input calibration matrix used in [StereoVision.py](StereoVision.py).

- _L_distortion_coefficients_
   - This is the stereo camera left input lens distortion matrix used in [StereoVision.py](StereoVision.py).

- _R_calibration_matrix_
   - This is the stereo camera right input calibration matrix used in [StereoVision.py](StereoVision.py).

- _R_distortion_coefficients_
   - This is the stereo camera right input lens distortion matrix used in [StereoVision.py](StereoVision.py).


### Stereovision.py
**Purpose** 
- This functions superimposes the detected marker and marker pose on the input camera feed (stereo camera feed).

**Inputs**
- _R_calibration_data_direc_ = "R_calibration_matrix.npy"
   - Directory of the saved camera calibration matrix for right feed from [Stereovision_calibration.py](Stereovision_calibration.py).

- _L_calibration_data_direc_ = "L_calibration_matrix.npy"
   - Directory of the saved camera calibration matrix for left feed from [Stereovision_calibration.py](Stereovision_calibration.py).

- _R_distortion_data_direc_  = "R_distortion_matrix.npy"
   - Directory of the saved camera distortion matrix for right feed from [Stereovision_calibration.py](Stereovision_calibration.py).

- _L_distortion_data_direc_  = "L_distortion_matrix.npy"
   - Directory of the saved camera distortion matrix for left feed from [Stereovision_calibration.py](Stereovision_calibration.py).

- _DICT_USED_ = "DICT_7X7_50"
   - The dictionary used for ArUco marker generation.

**Outputs**
- A live feed with the superimposed detected pose and marker outline for both the left and right cameras (stacked: right on top, left on bottom).

### Calibration_images.py
**Purpose**
- This function captures stereo camera images, splits them, and saves them for future calibration usage.

**Inputs**
- _RightImageDirectory_ 
   - This is the directory where the split right calibration images will be saved.
- _LeftImageDirectory_ 
   - This is the directory where the split left calibration images will be saved.

**Outputs**
- A live feed where the left and right sides of the stereovision camera are split into 2 separate video feeds (stacked: right on top, left on bottom). If the **K** is pressed, the left and right images will be saved to the previously selected directories.


**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**
