# [GSoC 2017] Improve and Extend the JavaScript Bindings for OpenCV
## Overview

* Proposal: <br>[Improve and Extend the JavaScript Bindings for OpenCV](https://summerofcode.withgoogle.com/projects/#5698079025004544), <br>[Create Web-based Interactive Tutorials and Examples for OpenCV](https://summerofcode.withgoogle.com/projects/#5645636400578560)
* Organization: OpenCV
* Mentor: Sajjad Taheri
* Student: Congxiang Pan, Gang Song

## Progress
### The js module
|Implementation Proposal| Status        |Details|
|:---------------------:|:-------------:|:-------------:|
|Restructure the OpenCV.js as a<br> new module of OpenCV project                 |Done| <br>The module is named js.|
|Make JavaScript binding generator<br> similar to other OpenCV binding generators|Done|Improve the binding generator script|
|Improve and extend the <br>functions of OpenCV.js                               |Done|Implement function overloading by the number of parameters or different functions names. <br>Implement default parameters for the functions. <br>Implement enums with constants|
|Reduce the OpenCV.js build size<br> by eliminating the unused functions code    |Done|Add a white list of functions in the binding generator script to limit the number of exposed functions.|
|Extend the coverage of the tests                                                |Done|Extend the coverage of the tests. <br>Apply the tests to run on Node.js|
|Provide a replacement <br>for Highgui library                                   |Done|Use HTML canvas element to transfer cv.Mat to the web or in reverse. <br>Use WebRTC and HTML canvas and video element to implement video input.  <br>Use HTML Range object to implement the trackbar.|

([The proposal details](https://docs.google.com/document/d/1jO-Rk51AyIYmUAzYfWGDP-Yrr9Rrmx-paQ7OsltDLPU/edit?usp=sharing))

### The web-based interactive tutorials
|Implementation Proposal    | Status        |Details        |
|:-------------------------:|:-------------:|:-------------:|
|OpenCV.js Demos            |Done           |Video processing(asm.js and wasm), <br>Face detection(asm.js and wasm)|
|Introduction to OpenCV.js  |Done           |Introduction to OpenCV.js and Tutorials, <br>Using OpenCV.js, <br>Build OpenCV.js|
|GUI Features               |Done           |Getting Started with Images, <br>Getting Started with Videos, <br>Add a Trackbar to Your Application|
|Core Operations            |Done           |Basic Operations on Images, <br>Arithmetic Operations on Images, <br>Some Data Structures|
|Image Processing           |Done           |Changing Colorspaces, <br>Geometric Transformations of Images, <br>Image Thresholding, <br>Smoothing Images, <br>Morphological Transformations, <br>Image Gradients, <br>Canny Edge Detection, <br>Image Pyramids, <br>Contours in OpenCV.js, <br>Histograms in OpenCV.js, <br>Image Transforms in OpenCV.js, <br>Template Matching, <br>Hough Line Transform, <br>Hough Circle Transform, <br>Image Segmentation with Watershed Algorithm, <br>Foreground Extraction using GrabCut Algorithm|
|Video Analysis             |Done           |Meanshift and Camshift, <br>Optical Flow, <br>Background Subtraction|
|Object Detection           |Done           |Face Detection(in images and in videos)|

([The proposal details](https://docs.google.com/document/d/1FLF-fZrySqsfYVpUjKyBEFKNkOmjnKhd1ZHzSxoMGPI/edit?usp=sharing))

## OpenCV.js Demos
[OpenCV.js Demos](https://huningxin.github.io/opencv.js/samples/index.html)<br>
[OpenCV.js Tutorials Demos](https://huningxin.github.io/opencv_docs/tutorial_js_root.html)

## Commits List
[The PR]()<br>
[The commits of GSoC student](https://github.com/pancx/opencv/commits/js?author=pancx)<br>
Ningxin Hu(Intel Corporation): js module restructure, binding generator, functions improvement, tests, OpenCV.js demos, tutorials of Introduction to OpenCV.js.<br>
Wenyao Gan(Intel intern, Shanghai Jiao Tong University): tutorials of Core Operations, Image Processing, Object Detection.