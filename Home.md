# Chimango·AI Library Design

## TOC
* [Purpose](#purpose)
* [Description](#description)


## Purpose
Describe the design and functionality the iOS Chimango·AI Library provides.

## Description
The Chimango·AI Library provides search based on images services, using machine learning models and other AI technologies. The following diagram provides a vertical stack view of Chimango·AI as an interface between your application and the AI technologies it depends on:<br>
<br>
![](images/ChimangoAI-vertical-stack-view.png)

As can be seen Chimango·AI is built on top of other technologies. In the case of the iOS SDK side the main dependencies are: 
* [Vision](https://developer.apple.com/documentation/vision)
* [CoreML](https://developer.apple.com/documentation/coreml)

For 3rd party providers we are considering the use of:
* [TFLite](https://www.tensorflow.org/lite)

## High Level Design

![](images/ChimangoAI-hl-design.png)

### Description
#### ChimangoAI Manager
This is the main interface with the iOS Chimango·AI library, it provides access to most of its services. It has to be prepared for use by calling `setupWithMode(ObjectDetectionMode)` before consuming its services. Currently we support two modes:
* coco: Detects objects in the [COCO](https://cocodataset.org/#home) dataset. 
* flowers: Detects flowers based on the [Oxford 102](https://www.robots.ox.ac.uk/~vgg/data/flowers/102/index.html) dataset.

#### Resources
Chimango·AI will contain a set of models resources (for example .mlmodel files for CoreML) to provide its functionality out of the box. As an alternative a client application will be able to provide its own model if those provided by the library do not offer the required service.

#### ObjectDetection
A model object that contains information regarding the object detection and description results.