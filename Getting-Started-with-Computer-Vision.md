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

1. CalibrationProcedure.py
Purpose: Single camera calibration, to be used in aruco marker detection and pose determination

Inputs:
chessboardsize
Size of the chessboard image in use for calibration For example a board with 13 columns and 8 rows of full squares would be input as (14,9) due to it having 13 + 1 columns and 8+1 rows
size_of_chessboard_squares_mm 
Size in mm of the width of a single square on the checker board.

Outputs:
calibration_matrix
Camera calibration matrix
distortion_coefficients
Camera distortion matrix




MarkerGenerator.py

Purpose: Generate usable aruco markers to be printed for detection

Inputs:
aruco_dict
Selected dictionary to use for marker generation
Ie. cv.aruco.DICT_7X7_1000

Method_Select
1: Method 1 will generate a single marker
2: Method 2 will generate the specified amount of markers

num_markers
Number of markers to generate if Method 2 was selected.

Export
Setting to 1 will export the generated markers, otherwise they are not exported (ie. set to 0)

PltMarkers
Setting to 1 will plot the generated markers, otherwise they are not plotted (ie. set to 0)

ExportDir
Directory the exported markers will be saved to.

Outputs: Depending on the specified values of Export and PltMarkers it will save the generated markers as pngs to the specified directory and/or plot the markers.



Live_Pose_Det.py
Purpose: Superimpose the detected marker and marker pose on the input camera feed (single camera feed)

Inputs: 
DICT_USED = "DICT_7X7_50"
Used dictionary for aruco marker generation

OUTPUT_IMAGE_WIDTH = 600
Width of the output image in pixels

calibration_data_direc
Directory of the saved camera calibration matrix

distortion_data_direc 
Directory of the saved camera distortion matrix

Outputs:
Plot of live feed with superimposed detected pose and marker outline.




Stereovision.py
Purpose: Superimpose the detected marker and marker pose on the input camera feed (stereo camera feed)

Inputs:
R_calibration_data_direc = "R_calibration_matrix.npy"
Directory of the saved camera calibration matrix for right feed

L_calibration_data_direc = "L_calibration_matrix.npy"
Directory of the saved camera calibration matrix for left feed

R_distortion_data_direc  = "R_distortion_matrix.npy"
Directory of the saved camera distortion matrix for right feed

L_distortion_data_direc  = "L_distortion_matrix.npy"
Directory of the saved camera distortion matrix for left feed

DICT_USED = "DICT_7X7_50"
Used dictionary for aruco marker generation

Outputs:
Plot of live feed with superimposed detected pose and marker outline for both the left and right cameras (stacked:  right on top, left on bottom)





Stereovision_calibration.py
Purpose: Stereo camera calibration, to be used in aruco marker detection and pose determination

Inputs:
chessboardsize
Size of the chessboard image in use for calibration For example a board with 13 columns and 8 rows of full squares would be input as (14,9) due to it having 13 + 1 columns and 8+1 rows

size_of_chessboard_squares_mm 
Size in mm of the width of a single square on the checker board.

Outputs:
stereoMap.xml
Camera matrix calibration file for both the left and right feed

L_calibration_matrix
Camera calibration matrix for the left input of the stereo camera

L_distortion_coefficients
Camera distortion matrix for the left input of the stereo camera

R_calibration_matrix
Camera calibration matrix for the right input of the stereo camera

R_distortion_coefficients
Camera distortion matrix for the right input of the stereo camera




Calibration_images.py
Purpose: Capture stereo camera images, split them and save them for calibration usage

Inputs: Camera feed, leftimages and rightimages folders set up within current directory

Outputs: Left and right camera image captures into sub folders of leftimages and right images


**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**
