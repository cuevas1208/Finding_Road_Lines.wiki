<body>
  <h1> Welcome to the Finding Road Lines!
  </h1>
  <div class="entry">
<p></p>

<p>
This project can successfully identify and draw the road lane lines from a images or video of a first person car view. The pipeline shows a series of computer vision techniques to identify and draw the road lane lines as follows.
</p>

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/dwBB7Lm8X_0/0.jpg)](https://www.youtube.com/watch?v=dwBB7Lm8X_0)

<h2 id="White color selection">White color selection</h2>
<a href="https://ibb.co/dectvk"><img src="https://preview.ibb.co/bUADvk/00white_Mask.png" alt="00white_Mask" border="0"></a>
<h2 id="Yellow color selection">Yellow color selection</h2>
<a href="https://ibb.co/iqev85"><img src="https://preview.ibb.co/gQmLak/01yellow_Mask.png" alt="01yellow_Mask" border="0"></a>
<h2 id="Region of interest selection">Region of interest selection</h2>
<a href="https://ibb.co/iOqfak"><img src="https://preview.ibb.co/ibXtvk/03mask_filter.png" alt="03mask_filter" border="0"></a>
<h2 id="Gaussian smoothing">Gaussian smoothing</h2>
<a href="https://ibb.co/gzJYvk"><img src="https://preview.ibb.co/msW8T5/04_Gaussian_Blur.png" alt="04_Gaussian_Blur" border="0"></a>
<h2 id="Canny Edge Detection">Canny Edge Detection</h2>
<a href="https://ibb.co/nnJBgQ"><img src="https://preview.ibb.co/iBFDvk/05Edges.png" alt="05Edges" border="0"></a>
<h2 id="Hough Transform">Hough Transform</h2>
<a href="https://ibb.co/hSafak"><img src="https://preview.ibb.co/kkT0ak/06Hough.png" alt="06Hough" border="0"></a>
<h2 id="Final output">Final output</h2>
<a href="https://ibb.co/dO9dT5"><img src="https://preview.ibb.co/hV3SMQ/07solid_Yellow_Curve2_jpg.png" alt="07solid_Yellow_Curve2_jpg" border="0"></a>


<h2 id="References">References</h2>
This project is part of the CarND program. Tools learned in class were used to identify lane lines on the road.