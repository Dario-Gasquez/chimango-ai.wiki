# Chimango·AI Library Design

## TOC
* [Purpose](#purpose)
* [Description](#description)
* [High Level Design](#high-level-design)
    * [Description](#description)
        * [Chimango AI Manager](#chimango-ai-manager)
        * [Resources](#resources)
        * [ObjectDetection](#objectdetection)
        * [Image Cutter](#image-cutter)
    * [Services](#services)
        * [Objects Detection](#objects-detection)
    * [Appendix A: Troubleshooting](#appendix-a-troubleshooting)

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

#### Chimango AI Manager
This is the main interface with the iOS Chimango·AI library, it provides access to most of its services. It has to be prepared for use by calling `setupWithMode(ObjectDetectionMode)` before consuming its services. Currently we support two modes:
* coco: Detects objects in the [COCO](https://cocodataset.org/#home) dataset. 
* flowers: Detects flowers based on the [Oxford 102](https://www.robots.ox.ac.uk/~vgg/data/flowers/102/index.html) dataset.

#### Resources
Chimango·AI will contain a set of models resources (for example .mlmodel files for CoreML) to provide its functionality out of the box. As an alternative a client application will be able to provide its own model if those provided by the library do not offer the required service.


#### ObjectDetection

A model object that contains information regarding the object detection and description results.<br>
![](images/ObjectDetection.png)

> **NOTES**
> 1. Although we only have a category label at the moment (matching the category with the highest confidence), an object detector model usually provides a list of <category, confidence> pairs, where confidence is in the range 0..1.
> 2. The object detector model’s bounding box usually is in the format: (xMin, yMin, xMax, yMax), where each value is in the range 0.. 1 (0: left-most and top-most position, 1: right-most and bottom-most position). We need to consider this and perform the needed calculations when generating the BoundingBox object.


#### Image Cutter

A class that receives an original image (containing several objects) plus an array of bounding boxes around those objects and cuts the original image in several smaller images, each one containing an object.

### Services

#### Objects Detection

The Chimango·AI Library allows a client application to detect objects in an image using machine learning techniques. The following simplified diagram illustrate this use case:<br>
[TODO: Add sequence diagram]<br>
The `ChimangoAIManager` returns an array of `ObjectDetection` objects, that contains the bounding boxes and category(or name) for the detected object.<br>

> The simplest form of the ChimangoAI Library setup `ChimangoAIManager.setup()` does not require any argument. An alternative form: `ChimangoAIManager.setupWithModel(_ model: MLModel)` is been considered as declared in the **High Level Design Diagram** to cover the case where the client application wants to provide its own CoreML model. A tflite counterpart might be provided in the future as well, as Chimango AI evolves to support 3rd party AI solutions.

## Appendix A: Troubleshooting

### Add a Core ML .mlmodel file to a Swift Package
**Reference article:**<br>
https://levelup.gitconnected.com/how-to-include-a-core-ml-model-in-a-swift-package-88c44c1e1403 <br>

**Problem:** <br>
It is not posible to simple add a .mlmodel file to a Swift Package the same way we do with a Xcode project for an app, as it is not compiled automatically to the corresponding .mlmodelc directory

**Solution:** <br>
1. Compile the .mlmodel to .mlmodelc using:
```bash
xcrun coremlcompiler compile ModelName.mlmodel ./
```
2. Add .mlodelc directory and files to the Package.swift file as a resource<br>
[TODO: Add screen shot]<br>
> Note: In this example we included the Resources/Models directory as resources, so all the files and directories under that one will be part of the package.
