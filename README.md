# YOLO Computer Vision Tasks

**Student:** Habiba Elgamal

Four practical computer vision tasks built with Ultralytics YOLO, OpenCV and Roboflow. Each folder contains the notebook, the output files, and the trained weights where training was required.

## Repository structure

| Subtask | Topic | Folder |
|---|---|---|
| 1 | Fire and smoke detection (custom training) | `subtask1_fire_smoke` |
| 2 | Object counting in video | `subtask2_object_counting` |
| 3 | VisionEye object mapping | `subtask3_visioneye` |
| 4 | Custom detection on the Neural Ocean dataset | `subtask4_neural_ocean` |

## Subtask 1: Fire and smoke detection
- Dataset: Roboflow `gfo-fc1de/fire-and-smoke-detector-yykya`, version 14 (YOLO format)
- Model: YOLO11n, 50 epochs, image size 640
- Test results (best.pt): precision 0.66, recall 0.57, mAP@50 0.61 mAP@50-95 0.29
- Output: predictions on 4 test videos (fire, smoke, night wildfire, and a sunrise video used as a false-alarm test), plus `best` and `last` weights (zipped)

## Subtask 2: Object counting in video
- Model: pretrained YOLO11n with the Ultralytics `ObjectCounter`
- Classes: person, bicycle, car, motorcycle, bus, truck
- Counting line: `[[142, 449], [1057, 439]]` (drawn with the Roboflow Workflows line tool, the replacement of PolygonZone)
- Final count: IN 19, OUT 124
- Output: processed video with tracks and counts

## Subtask 3: VisionEye object mapping
- Model: pretrained YOLO11n with the Ultralytics `VisionEye` solution
- Selected classes: person
- Output: processed video with objects mapped to the vision point

## Subtask 4: Custom detection on Neural Ocean
- Dataset: Roboflow `neural-ocean/neural_ocean`, version 3 (YOLO format)
- Training: YOLO11n, 60 epochs, image size 832, SGD, lr0 0.001, patience 10
- Test results (best.pt): precision 0.77, recall 0.76, mAP@50 0.79, mAP@50-95 0.48
- Output: trained weights and predictions on new test images

## Tools
Python, Ultralytics YOLO, OpenCV, Roboflow, Matplotlib, Pandas.

- The Roboflow API key is stored as a Kaggle Secret and is not included in this repository.
- The `.avi` videos have to be downloaded to be played.
- Test videos are free stock footage used for educational purposes only.
