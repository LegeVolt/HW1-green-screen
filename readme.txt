HW1 - Green screen background replacement
-------------------------------------------

Submitters:
    Bar Ifergan - 324010602
    Saar Danon - 318322716

Short description
-----------------
The program takes a picture that was taken with a green screen and
replaces the green background with another background picture.

How it works (short):
1. Load the picture with cv2.imread.
2. Convert it to HSV (cv2.cvtColor with COLOR_BGR2HSV).
3. Build a mask of the green area with cv2.inRange, using the range
   H=35..85, S=40..255, V=40..255 (we found this range around the HSV
   value of pure green which is [60, 255, 255]).
4. Resize the background image so it has the same size as the original.
5. With bitwise_and we remove the green from the original and keep only
   the green part from the background, and with bitwise_or we combine
   them.


How the images are loaded
-------------------------
All the pictures are in the "images" folder next to the notebook:

    images/green screen/   <- the pictures with the green background
    images/background/     <- the backgrounds

Each file is loaded with cv2.imread(path). OpenCV loads the image in
BGR order, so before showing it with matplotlib we convert it to RGB
with cv2.cvtColor (we wrote a small helper called show() for this).

The notebook also runs a loop on all the files in images/green screen/
and saves the results in the output/ folder.


Environment
-----------
- Python 3.10 or newer
- Packages:
    opencv-python
    numpy
    matplotlib
(See requirements.txt)

Tested on macOS, should also work on Windows and Linux.


How to run
----------
1. Install the packages:
       pip install -r requirements.txt

2. Place the exercise images in the following folders next to the
   notebook (the original images from the exercise were not included
   in the submission to keep its size small):
       images/green screen/*.jpg / *.png
       images/background/*.jpg / *.png

3. Open green_screen.ipynb in Jupyter / VS Code and press Run All.
   The intermediate steps (original, mask, background, result) are
   shown in the notebook, and the final results are saved to output/.


Assumptions on the input
------------------------
- JPG or PNG files that OpenCV can read.
- The background is more or less a uniform bright green. If the green
  is very different you can change the lowerb / upperb values at the
  top of the notebook.
- The background image can be any size, the code resizes it.
