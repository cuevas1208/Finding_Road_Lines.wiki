<body>
  <h1>Using OpenCV to Find Lane Lines on the Road 
  </h1>
  <div class="entry">
<p></p>

<h2><a href="https://github.com/cuevas1208/Finding_Road_Lines/wiki/Basic-Pipeline">Basic Pipeline</a></h2>
<p></p>

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/dwBB7Lm8X_0/0.jpg)](https://www.youtube.com/watch?v=dwBB7Lm8X_0)

<p></p>
<p>
Basic pipeline works OK on straight roads like highways but performs very poorly on curves or shades roads.
It detects the road line segments, then extrapolate them and draw them onto the image for display. Within the pipeline some of the tools used are: color selection, region of interest selection, grayscaling, Gaussian smoothing, Canny Edge Detection and Hough Transform line detection.
</p>

<h2><a href="https://github.com/cuevas1208/Finding_Road_Lines/wiki/Advance-Pipeline">Advance Pipeline</a></h2>
<p></p>

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/qK5IbYXf1VM/0.jpg)](https://www.youtube.com/watch?v=qK5IbYXf1VM)

<p></p>
<p> This pipeline detects lane lines in a variety of conditions, including changing road surfaces, curved roads, and variable lighting. It contains a series of functions using polynomial fits, and splines that can help identify, draw and Measure Curvature of the road lane lines from images and video. It successfully identify road lines by using a histogram that was generated along all the columns in the lower half Lane-line pixels sliding windows and fit a polynomial.
</p>