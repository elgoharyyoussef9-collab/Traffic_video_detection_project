Traffic Video Object Detection Dataset – Roboflow Project
Overview

This project focuses on object detection in traffic video footage using frame-based
annotations. Two traffic videos were annotated to identify and localize road-related
objects across video frames. The dataset was prepared using Roboflow and exported
with a structured split for training, validation, and testing.

The project demonstrates video-to-frame object detection workflows commonly used
in traffic analysis and autonomous driving research.

Task Type

Video-based object detection
Frame-level annotation
Multi-class traffic object recognition

Dataset Structure

The dataset is organized into two main folders.

The videos/ folder contains two traffic video recordings.

The annotations/ folder contains annotation files divided into:
train
valid
test

Each split includes annotation files corresponding to extracted video frames.

Annotated Objects

Traffic-related objects were annotated using bounding boxes across video frames.
Annotations were applied consistently to enable object detection model training.

Annotated object categories may include:
vehicles
traffic signs
pedestrians
other road-related objects

Annotation Methodology

Video frames extracted and annotated via Roboflow
Bounding box annotation per object instance
Dataset split into training, validation, and testing sets
Consistent class definitions across all splits

Annotation Tool

Roboflow

Annotation Format

Roboflow object detection format
Structured train, validation, and test splits

Annotation Output

Annotation files stored in the annotations/ directory
Separate files for train, validation, and test

Potential Applications

Traffic object detection models
Autonomous driving research
Smart transportation systems
Video-based computer vision projects

Notes

This dataset was created for portfolio and educational purposes to demonstrate
video object detection workflows using Roboflow. Due to repository size limitations,
only a subset of video frames or videos may be included.