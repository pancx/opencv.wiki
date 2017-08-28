# [GSoC 2017] Improve and Extend the JavaScript Bindings for OpenCV
## Overview

* Proposal: <br>[Improve and Extend the JavaScript Bindings for OpenCV](https://summerofcode.withgoogle.com/projects/#5698079025004544)
* Organization: OpenCV
* Mentor: Sajjad Taheri
* Student: Congxiang Pan

## Introduction
[OpenCV.js](https://github.com/ucisysarch/opencvjs) is an open source project initiated in Parallel Architectures and Systems Group at UC Irvine. OpenCV.js extends the OpenCV language binding by providing a JavaScript interface. OpenCV.js leverages Emscripten and compiles OpenCV functions into asm.js. It allows emerging web applications with multimedia processing to benefit from the wide variety of vision functions available in OpenCV.

OpenCV.js is the first step to prove OpenCV can be exposed to web with high performance. However, to make OpenCV an attractive option for web developers, there are several shortcomings that need to be addressed and the code need to be optimized. Also, as we plan to ultimately merge OpenCV.js with official OpenCV repository, some change are needed to the existing code.

## The js module
([The proposal details](https://docs.google.com/document/d/1jO-Rk51AyIYmUAzYfWGDP-Yrr9Rrmx-paQ7OsltDLPU/edit?usp=sharing)).

### Restructure the OpenCV.js
I created a new folder named js in opencv/modules. Copy the source files and tests of OpenCV.js here.
Ningxin implemented the 

### binding generator
Add a white list of functions in the binding generator script to limit the number of exposed functions.

### Improve and extend the <br>functions of OpenCV.js
Implement function overloading by the number of parameters or different functions names. <br>Implement default parameters for the functions. <br>Implement enums with constants

### The GUI
Use HTML canvas element to transfer cv.Mat to the web or in reverse. <br>Use WebRTC and HTML canvas and video element to implement video input.  <br>Use HTML Range object to implement the trackbar.

### The tests
Extend the coverage of tests
Apply the tests to run on Node.js

## The web-based interactive tutorials for OpenCV.js

### Introduction to OpenCV.js
Introduction to OpenCV.js and Tutorials, <br>Using OpenCV.js, <br>Build OpenCV.js

### GUI Features
Getting Started with Images, <br>Getting Started with Videos, <br>Add a Trackbar to Your Application

### Core Operations
Basic Operations on Images, <br>Arithmetic Operations on Images, <br>Some Data Structures|

### Image Processing
Changing Colorspaces, <br>Geometric Transformations of Images, <br>Image Thresholding, <br>Smoothing Images, <br>Morphological Transformations, <br>Image Gradients, <br>Canny Edge Detection, <br>Image Pyramids, <br>Contours in OpenCV.js, <br>Histograms in OpenCV.js, <br>Image Transforms in OpenCV.js, <br>Template Matching, <br>Hough Line Transform, <br>Hough Circle Transform, <br>Image Segmentation with Watershed Algorithm, <br>Foreground Extraction using GrabCut Algorithm

### Video Analysis
Meanshift and Camshift, <br>Optical Flow, <br>Background Subtraction

### Object Detection
Face Detection(in images and in videos)

## Future Work
* Implement more functions, like functions in modules of features2d, ml.

## OpenCV.js Demos
[OpenCV.js Demos](https://huningxin.github.io/opencv.js/samples/index.html)<br>
[OpenCV.js Tutorials Demos](https://huningxin.github.io/opencv_docs/tutorial_js_root.html)<br>
[Demo Video on Youtube](https://youtu.be/lx5btJJcvek)

## Commits List
[The PR](https://github.com/opencv/opencv/pull/9466)<br>
[The list of my commits](https://github.com/huningxin/opencv/commits/js?author=pancx): js module restructure, functions improvement, some tests, a replacement for Highgui library, tutorials of GUI Features and Video Analysis.<br>

As a collaborative work, there are contributors out of GSoC.<br>
Ningxin Hu(Intel Corporation): js module restructure, binding generator improvement, functions improvement, tests, OpenCV.js demos, tutorials of Introduction to OpenCV.js.<br>
Wenyao Gan(Intel intern, Shanghai Jiao Tong University): tutorials of Core Operations, Image Processing, Object Detection.