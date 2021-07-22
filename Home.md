# Chimango·AI Library Design

## TOC
* [Purpose](#purpose)
* [Description](#description)


## Purpose
Describe the design and functionality the iOS Chimango·AI Library provides.

## Description
The Chimango·AI Library provides search based on images services, using machine learning models and other AI technologies. The following diagram provides a vertical stack view of Chimango·AI as an interface between your application and the AI technologies it depends on:<br>
![](images/ChimangoAI-vertical-stack-view.png)

As can be seen Chimango·AI is built on top of other technologies. In the case of the iOS SDK side the main dependencies are: 
* [Vision](https://developer.apple.com/documentation/vision)
* [CoreML](https://developer.apple.com/documentation/coreml)

For 3rd party providers we are considering the use of:
* [TFLite](https://www.tensorflow.org/lite)