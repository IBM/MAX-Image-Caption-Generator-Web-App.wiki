# Short Name

Use a deep learning model to filter images in a web application

# Short Description

Use the Image Caption Generator model from the IBM Code Model Asset Exchange in a web application.

# Offering Type

Artificial Intelligence

# Introduction

Interacting with the input and output of machine learning models is a key part of a Data Scientist's job. With the growing amount of open-source models available to them, Data Scientists need fast and easy way to interact with their data to test and use these models.

In this code pattern you set up a web app to visually interact with an open-source image caption generator model available on the IBM Model Asset Exchange (MAX). The web app provides an interactive ui backed by a lightweight python server using Tornado. The server takes in image files via the ui and sends them to a rest end point for the model, then displays the generated captions back to the ui. The model's rest endpoint is set up using the docker image provided on MAX. The web ui displays the generated captions for each image as well as an interactive word cloud to filter images based on their caption.

# Author

By Alex Bozarth and Daniel Jalova

# Code

* https://github.com/IBM/MAX-Image-Caption-Generator-Web-App

# Demo

N/A

# Video

* TBD

# Overview

Every day 2.5 quintillion bytes of data are created, based on an IBM study. A lot of that data is unstructured data, such as large texts, audio recordings, and images. In order to do something useful with the data, we must first convert it to structured data.

In this Code Pattern we will use one of the models from the Model Asset Exchange (MAX), an exchange where developers can find and experiment with open source deep learning models. Specifically we will be using the Image Caption Generator to create a web application that will caption images and allow the user to filter through images based image content. The web application provides an interactive user interface backed by a lightweight python server using Tornado. The server takes in images via the UI and sends them to a REST end point for the model and displays the generated captions on the UI. The model's REST endpoint is set up using the docker image provided on MAX. The Web UI displays the generated captions for each image as well as an interactive word cloud to filter images based on their caption.

When the reader has completed this Code Pattern, they will understand how to:

* Build a Docker image of the Image Caption Generator MAX Model
* Deploy a deep learning model with a REST endpoint
* Generate captions for an image using the MAX Model's REST API
* Run a web application that using the model's REST API

# Flow

![Architecture](https://github.com/IBM/MAX-Image-Caption-Generator-Web-App/doc/source/images/architecture.jpg)

## Flow

1. Server initializes by sending default images to Model API and receiving caption data.
2. Server starts Web UI with default images and caption data.
3. User interacts with Web UI containing default images and caption data.
4. User uploads image(s) to the Server via Web UI.
5. Server sends image(s) to Model API and receives caption data.
6. Server returns new caption data to Web UI.
7. Web UI displays the new image(s) and caption data.

## Included Components

* [IBM Model Asset Exchange](https://developer.ibm.com/code/exchanges/models/): A place for developers to find and use
free and open source deep learning models.
* [Docker](https://www.docker.com): Docker is a tool designed to make it easier to create, deploy, and run applications
by using containers.

## Featured Technologies

* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate
your systems more effectively.
* [Bootstrap 3](https://getbootstrap.com): Bootstrap is a free and open-source front-end library for designing websites
and web applications.
* [D3.js](https://d3js.org): D3.js is a JavaScript library for manipulating documents based on data.
* [d3-cloud](https://github.com/jasondavies/d3-cloud): A Wordle-inspired word cloud layout written in JavaScript.
* [Featherlight](https://noelboss.github.io/featherlight/): Featherlight is a very lightweight jQuery lightbox plugin.
* [Glyphicons](http://glyphicons.com): GLYPHICONS is a library of precisely prepared monochromatic icons and symbols,
created with an emphasis to simplicity and easy orientation.
* [Image Picker](http://rvera.github.io/image-picker/): Image Picker is a simple jQuery plugin that transforms a select
element into a more user friendly graphical interface.
* [JQuery](https://jquery.com): jQuery is a cross-platform JavaScript library designed to simplify the client-side
scripting of HTML.
* [Pexels](https://www.pexels.com): Pexels provides high quality and completely free stock photos licensed under the
Creative Commons Zero (CC0) license.

# Blog

* https://developer.ibm.com/code/?p=36454&preview=1&_ppp=120d5cfa04

# Links
* [Computer vision](https://en.wikipedia.org/wiki/Computer_vision): Read about computer vision on Wikipedia.