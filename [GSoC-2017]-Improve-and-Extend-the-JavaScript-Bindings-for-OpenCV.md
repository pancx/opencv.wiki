# [GSoC 2017] Improve and Extend the JavaScript Bindings for OpenCV
## Overview

* Proposal: <br>[Improve and Extend the JavaScript Bindings for OpenCV](https://summerofcode.withgoogle.com/projects/#5698079025004544)
* Organization: OpenCV
* Mentor: Sajjad Taheri
* Student: Congxiang Pan

## Progress
### The js module
([The proposal details](https://docs.google.com/document/d/1jO-Rk51AyIYmUAzYfWGDP-Yrr9Rrmx-paQ7OsltDLPU/edit?usp=sharing))

|Implementation Proposal| Status        |Details|
|:---------------------:|:-------------:|:-------------:|
|Restructure the OpenCV.js as a<br> new module of OpenCV project                 |Done|The module is named js.|
|Make JavaScript binding generator<br> similar to other OpenCV binding generators|Done|Improve the binding generator script|
|Improve and extend the <br>functions of OpenCV.js                               |Done|Implement function overloading by the number of parameters or different functions names. <br>Implement default parameters for the functions. <br>Implement enums with constants|
|Reduce the OpenCV.js build size<br> by eliminating the unused functions code    |Done|Add a white list of functions in the binding generator script to limit the number of exposed functions.|
|Extend the coverage of the tests                                                |Done|Extend the coverage of the tests. <br>Apply the tests to run on Node.js|
|Provide a replacement <br>for Highgui library                                   |Done|Use HTML canvas element to transfer cv.Mat to the web or in reverse. <br>Use WebRTC and HTML canvas and video element to implement video input.  <br>Use HTML Range object to implement the trackbar.|

### The web-based interactive tutorials for OpenCV.js
|Implementation Proposal    | Status        |Details        |
|:-------------------------:|:-------------:|:-------------:|
|OpenCV.js Demos            |Done           |Video processing(asm.js and wasm), <br>Face detection(asm.js and wasm)|
|Introduction to OpenCV.js  |Done           |Introduction to OpenCV.js and Tutorials, <br>Using OpenCV.js, <br>Build OpenCV.js|
|GUI Features               |Done           |Getting Started with Images, <br>Getting Started with Videos, <br>Add a Trackbar to Your Application|
|Core Operations            |Done           |Basic Operations on Images, <br>Arithmetic Operations on Images, <br>Some Data Structures|
|Image Processing           |Done           |Changing Colorspaces, <br>Geometric Transformations of Images, <br>Image Thresholding, <br>Smoothing Images, <br>Morphological Transformations, <br>Image Gradients, <br>Canny Edge Detection, <br>Image Pyramids, <br>Contours in OpenCV.js, <br>Histograms in OpenCV.js, <br>Image Transforms in OpenCV.js, <br>Template Matching, <br>Hough Line Transform, <br>Hough Circle Transform, <br>Image Segmentation with Watershed Algorithm, <br>Foreground Extraction using GrabCut Algorithm|
|Video Analysis             |Done           |Meanshift and Camshift, <br>Optical Flow, <br>Background Subtraction|
|Object Detection           |Done           |Face Detection(in images and in videos)|

## Future Work
* Implement more functions, like functions in modules of features2d, ml.

## OpenCV.js Demos
[OpenCV.js Demos](https://huningxin.github.io/opencv.js/samples/index.html)<br>
[OpenCV.js Tutorials Demos](https://huningxin.github.io/opencv_docs/tutorial_js_root.html)<br>
[Demo Video on Youtube]()

## Commits List
[The PR]()<br>
[The list of my commits](https://github.com/huningxin/opencv/commits/js?author=pancx): js module restructure, functions improvement, some tests, a replacement for Highgui library, tutorials of GUI Features and Video Analysis.<br>

As a collaborative work, there are contributors out of GSoC.<br>
Ningxin Hu(Intel Corporation): js module restructure, binding generator improvement, functions improvement, tests, OpenCV.js demos, tutorials of Introduction to OpenCV.js.<br>
Wenyao Gan(Intel intern, Shanghai Jiao Tong University): tutorials of Core Operations, Image Processing, Object Detection.