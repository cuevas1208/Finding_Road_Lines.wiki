<body>
  <h1> Welcome to the Finding Road Lines!
  </h1>
  <div class="entry">
<p></p>

<p>
This pipeline can successfully identify lane lines in a variety of conditions, including changing road surfaces, curved roads, and variable lighting from images or video of a first person car view.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/qK5IbYXf1VM/0.jpg)](https://www.youtube.com/watch?v=qK5IbYXf1VM)

The pipeline shows a series of computer vision techniques to identify and draw the road lane lines as follows.

The steps of this project are the following:

* Compute the camera calibration matrix and distortion coefficients given a set of chessboard images.
* Apply a distortion correction to raw images.
* Use color transforms, gradients, etc., to create a thresholded binary image.
* Apply a perspective transform to rectify binary image ("birds-eye view").
* Detect lane pixels and fit to find the lane boundary.
* Determine the curvature of the lane and vehicle position with respect to center.
* Warp the detected lane boundaries back onto the original image.
* Output visual display of the lane boundaries and numerical estimation of lane curvature and vehicle position.
</p>

<h2 id="Image Calibration">Image Calibration</h2>

</p>
Using the calibration chessboard images provided in the repository Code is under (camera_calibration.ipynb)
Step through the all the chest images and search for chessboard corners. I first set the image to black to grayscale, and then looked for the chessboard corners 

    # Find the chessboard corners
    ret, corners = cv2.findChessboardCorners(gray, (nx,ny), None)

And stored all the coordinates of the chessboard in to arrays objpoints and imgpoints.
        objpoints.append(objp)
        imgpoints.append(corners)
    
I used the cv2.calibrateCamera() to compute the camera calibration and distortion coefficients by using the objpoints and imgpoints arrays. I stored the correct camera matrix and distortion coefficients  at “calibration_wide/wide_dist_pickle.p”. I applied this distortion correction to the test image using the cv2.undistort() function and obtained this result:
</p>

<a href="https://ibb.co/c4hMkk"><img src="https://preview.ibb.co/buGgkk/image04.png" alt="image04" border="0"></a>
<p>
cv2.undistort(img, mtx, dist, None, mtx) was used to undistort the image 
</p>
<a href="https://ibb.co/epiGJ5"><img src="https://preview.ibb.co/fMKqd5/image00.png" alt="image00" border="0"></a>
<p>
I used color  HSV ‘V’ channel, HLS ‘S’ channel, x gradient threshold, and  x gradient threshold to generate a binary image (thresholding calls are in LaneCurvature.ipynb and functions are in gradient_threshold.py). Here's an example of my output for this step:
</p>
<h2 id=" Thresholded binary image">Thresholded binary image</h2>
<a href="https://ibb.co/hvkJWQ"><img src="https://preview.ibb.co/nfFwJ5/image05.png" alt="image05" border="0"></a>
<p>
The code for my perspective transform includes is in file drawLineFunctions_adv.py. The warper() function takes as inputs an image (img), as well as source (src) and destination (dst) points. I source points were hard coded and destination points in the following manner:

    # For source points I'm grabbing four stable detected points
    src = np.float32([[1115, 690], [845, 530], [280, 690], [500, 530]])
    dst = np.float32([[1115, 690], [1115, 530], [280, 690], [280, 530]])
 
The bottom picture, shows the perspective transform output matching the lanes of the original images. The perspective transform function did not change the image content but deform the pixel grid and map this deformed grid to the destination image.
</p>
<h2 id="Gaussian smoothing">Lane Detection</h2>
<a href="https://imgbb.com/"><img src="https://image.ibb.co/hCV7Qk/image03.png" alt="image03" border="0"></a>

<p>
Since the binary image at this point has the lane lines stand out clearly, I used histogram along all the columns to define which pixels are part of the lines and which belong to the left line and which belong to the right line. With this histogram I was able to define the peak of the left and right halves of the histogram. 

    # Take a histogram of the bottom half of the image
    histogram = np.sum(binary_warped[binary_warped.shape[0]/2:,:], axis=0)

Then I applied a technique call Sliding Windows, where I set a number of windows that will slide around the vertical to peaks of the halves, identify each pixel that is no zero and storing them in a array respectively for each side (left_lane_inds = [], right_lane_inds = []).

Last, I fit the section  to order polynomial to each by using np.polyfit(). With np.polyfit I get the coefficient of the curve. 

The code for my perspective transform includes appears in file drawLineFunctions_adv.py under the heading ”Lane-line pixels and fit their positions with a polynomial”.
</p>
<h2 id="Lane Detection">Curvature</h2>
<a href="https://imgbb.com/"><img src="https://image.ibb.co/h09Oy5/image02.png" alt="image02" border="0"></a>

<p>
To calculate the vehicle position with respect to the center, I had to calculate an offset from the center of the camera with respect to the side of the lines.  The side left or right is determined by the positive or negative difference. Last, the result is converted to meters. 

To calculate the radius of the curvature used np.polyfit() to obtain the coefficient of the curvature. The formula for the  radius of curvature can be found here.

The code for my perspective transform includes appears in file LaneCurvature.ipynb under the heading ”Measuring Curvature”.
</p>
<h2 id="Hough Transform">Output image</h2>
<a href="https://ibb.co/keB3y5"><img src="https://preview.ibb.co/c4wE5k/image01.png" alt="image01" border="0"></a>

<h2 id="References">References</h2>
<li>This project is part of the CarND program. Tools learned in class were used to identify lane lines on the road.</li>
<li>"Camera Calibration and 3D Reconstruction", <a href="http://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#cv2.findChessboardCorners">link</a></li>