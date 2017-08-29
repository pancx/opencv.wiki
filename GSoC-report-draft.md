# [GSoC 2017] Improve and Extend the JavaScript Bindings for OpenCV
## Overview

* Proposal: <br>[Improve and Extend the JavaScript Bindings for OpenCV](https://summerofcode.withgoogle.com/projects/#5698079025004544)
* Organization: OpenCV
* Mentor: Sajjad Taheri
* Student: Congxiang Pan

## Introduction
[OpenCV.js](https://github.com/ucisysarch/opencvjs) is an open source project initiated in Parallel Architectures and Systems Group at UC Irvine. OpenCV.js extends the OpenCV language binding by providing a JavaScript interface. OpenCV.js leverages Emscripten and compiles OpenCV functions into asm.js. It allows emerging web applications with multimedia processing to benefit from the wide variety of vision functions available in OpenCV.

OpenCV.js is the first step to prove OpenCV can be exposed to web with high performance. However, to make OpenCV an attractive option for web developers, there are several shortcomings that need to be addressed and the code need to be optimized. Also, as we plan to ultimately merge OpenCV.js with official OpenCV repository, some change are needed to the existing code. What need to do are listed in [my proposal](https://docs.google.com/document/d/1jO-Rk51AyIYmUAzYfWGDP-Yrr9Rrmx-paQ7OsltDLPU/edit?usp=sharing), and what I have done are listed below.

As a collaborative work, this project has contributors out of GSoC:
- Ningxin Hu(Intel Corporation),
- Wenyao Gan(Intel intern, Shanghai Jiao Tong University). 

## Progress
### Restructure the OpenCV.js
OpenCV.js project was hosted in a separated repository from official OpenCV repo. I created [a new folder](https://github.com/pancx/opencv/tree/js/modules/js) named js in opencv/modules. Copy the source files and tests of OpenCV.js here. Ningxin adjusted the CMakeLists.txt to build OpenCV.js using `cmake` and `make` command.

### Improve and extend binding generator and OpenCV.js APIs
Ningxin improved the binding generator [embindgen.py](https://github.com/pancx/opencv/blob/js/modules/js/src/embindgen.py) to control which functions will be exposed(now functions in core, imgproc, objdetect and video are exposed).
And we improved the OpenCV.js API in some aspects:
* Implement function overloading by the number of parameters or different functions names. 
* Implement default parameters for the functions. 
* Implement enums with constants.

Also, we add a [helpers.js](https://github.com/pancx/opencv/blob/js/modules/js/src/helpers.js) in opencv/modules/js/src. We defined the basic data types as js object here, which makes the basic data types more easy-to-use and avoid to be deleted manually.

### The GUI
I found a replacement for HighGUI library, and the details were in the tutorials of [GUI Features](https://huningxin.github.io/opencv_docs/tutorial_js_table_of_contents_gui.html).
* Use HTML canvas element to transfer cv.Mat to the web or in reverse. 
* Use WebRTC and HTML canvas and video element to implement video input. 
* Use HTML Range object to implement the trackbar.

Also, I implemented some helper functions in [helpers.js](https://github.com/pancx/opencv/blob/js/modules/js/src/helpers.js), like imread, imshow, VideoCaptue.
They make the code of image i/o and video capture more similar to OpenCV, just like below.
```
// image i/o
//imageSource is the canvas/img element or id you want to input.
let img = cv.imread(imageSource); 
//canvasOutput is the canvas element or id where you want to display the image.
cv.imshow(canvasOutput, img);  
img.delete();

// video capture
// the video id or element you want to capture.
let cap = new cv.VideoCapture(videoSource);
let src = new cv.Mat(height, width, cv.CV_8UC4);
cap.read(src);
```

### The tests
Because the bindings are improved and extended, Ningxin and I adjusted the tests to fit the new APIs and extended the coverage of tests.
To make tests able to run on Node.js, I add tests.js to require [qunit](https://www.npmjs.com/package/qunit) to excute tests. And add some code in every test file to detect whether the envrionment is Node.js.
```
if (typeof module !== 'undefined' && module.exports) {
    // The envrionment is Node.js
    var cv = require('./opencv.js');
}
```
And I added [package.json](https://github.com/pancx/opencv/blob/js/modules/js/test/package.json) to install dependencies(e.g. qunit) automatically. 

### The web-based interactive tutorials for OpenCV.js
OpenCV.js is fresh for web developers, so it need comprehensive tutorials, just like OpenCV-Python. As a cv library for web, if the sample code could run in the tutorial webpages directly, it will be pretty good. I found a method to implement the interactive tutorials: insert a webpage in markdown-tutorial using `htmlonly` and `endhtmlonly` command.
```
\htmlonly
<!-- the html elements are embedded here -->
\endhtmlonly
```
In the embedded html, I put some html elements, like button, canvas for image i/o, and a textarea. Some sample code of the tutorial is in the textarea. The reader could change the code or put his code in the textarea and click the button to see the result immediately, just like the pic below.
![tutorial demo](https://github.com/pancx/data/blob/master/WX20170829-201235%402x.png)

With this method, I implemented tutorials of [GUI Features](https://huningxin.github.io/opencv_docs/tutorial_js_table_of_contents_gui.html) and [Video Analysis](https://huningxin.github.io/opencv_docs/tutorial_js_table_of_contents_video.html).
Well, the sections of OpenCV.js tutorials are imitative of existing OpenCV and OpenCV-Python tutorials.

Thank Ningxin for implementing [Introduction to OpenCV.js](https://huningxin.github.io/opencv_docs/tutorial_js_table_of_contents_setup.html). 
Thank Wenyao for implementing [Core Operations](https://huningxin.github.io/opencv_docs/tutorial_js_table_of_contents_core.html), [Image Processing](https://huningxin.github.io/opencv_docs/tutorial_js_table_of_contents_imgproc.html) and [Object Detection](https://huningxin.github.io/opencv_docs/tutorial_js_table_of_contents_objdetect.html). 

I created a folder named js_tutorials in opencv/doc to add the tutorials. And created a folder named js_assets in opencv/doc/js_tutorials to add some images, videos and some js functions for the tutorials. The files in js_assets will be copied to the target path while `make doxygen`.

## Future Work
* Implement more functions, like functions in modules of features2d, ml.

## OpenCV.js Demos
[OpenCV.js Demos](https://huningxin.github.io/opencv.js/samples/index.html)<br>
[OpenCV.js Tutorials Demos](https://huningxin.github.io/opencv_docs/tutorial_js_root.html)<br>
[My report for GSoC on Youtube](https://youtu.be/lx5btJJcvek)

## Commits List
[The PR](https://github.com/opencv/opencv/pull/9466)<br>
[The list of my commits](https://github.com/huningxin/opencv/commits/js?author=pancx)