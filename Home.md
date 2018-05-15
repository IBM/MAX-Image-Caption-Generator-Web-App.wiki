# Short Name

Detect, track, and count cars in a video

# Short Description

Use auto-labeling to create a model from a video, then use the model to annotate a video

# Offering Type

Artificial Intelligence

# Introduction

Whether you are counting cars on a road or products on a conveyer belt, there are many use cases for computer vision with video. With video as input, auto-labeling can be used to create a better classifier with less manual effort. This Code Pattern shows you how to create and use a classifier to identify objects in motion and then track the objects and count them as they enter designated regions of interest. 

# Author

By Alex and ...

# Code

* https://github.com/IBM/MAX-Image-Caption-Generator-Web-App

# Demo

N/A

# Video

* TBD

# Overview

In this Code Pattern, we will create a video car counter using PowerAI Vision Video Data Platform, OpenCV and a Jupyter Notebook. We'll use a little manual labeling and a lot of auto-labeling to train an object classifier to recognize cars on a highway. We'll load another car video into a Jupyter Notebook where we'll process the individual frames and annotate the video.

We'll use our deployed model for inference to detect cars on a sample of the frames at a regular interval. We'll use OpenCV to track the cars from frame to frame in between inference. In addition to counting the cars as they are detected, we'll also count them as they cross a "finish line" for each lane and show cars per second.

When the reader has completed this Code Pattern, they will understand how to:

* Goal 1
* Goal 2
* Goal 3

# Flow

![architecture](https://raw.githubusercontent.com/IBM/powerai-counting-cars/master/doc/source/images/architecture.png)

1. User interaction 1.
2. User interaction 2.
3. User interaction 3.

# Included components
* [Jupyter Notebook](http://jupyter.org/): An open source web application that allows you to create and share documents that contain live code, equations, visualizations, and explanatory text.
* [OpenCV](https://opencv.org): Open source computer vision library.
* [Nimbix Cloud Computing Platform](https://www.nimbix.net/): An HPC & Cloud Supercomputing platform enabling engineers, scientists & developers, to build, compute, analyze, and scale simulations in the cloud.

# Featured technologies
* [Artificial Intelligence](https://medium.com/ibm-data-science-experience): Artificial intelligence can be applied to disparate solution spaces to deliver disruptive technologies.
* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.

# Blog

* https://developer.ibm.com/code/?p=36454&preview=1&_ppp=120d5cfa04

# Links
* [Computer vision](https://en.wikipedia.org/wiki/Computer_vision): Read about computer vision on Wikipedia.
