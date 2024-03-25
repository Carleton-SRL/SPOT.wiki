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

**[Click here to go BACK to "Getting Started with Computer Vision"](https://github.com/Carleton-SRCL/SPOT/wiki/Getting-Started-with-Computer-Vision)**