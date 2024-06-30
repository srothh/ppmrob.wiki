# CV Node

The CV Node consists of two different parts: Victim Detection and Line Detection.

### Victim Detection

Victim detection is handled using a custom trained YOLOv5 model from torchhub. The necessary YOLO repository is included (from https://github.com/ultralytics/yolov5) in src/cv/yolo_train/yolov5-master. The yolo_train.ipynb shows the training process (with outputs) for the model. The trained model weigths are stored in src/cv/cv_node/src/image_processing/model/best.pt . During the Docker build they are loaded into the downloaded Yolo model. The data can be downloaded at: https://drive.google.com/drive/folders/1gZeGWTvB6qWu0PojPCCO6DaHiPtNHTTV?usp=sharing (Too large for GitHub).

Detected Victims are published on the /cv/victims topic as PolygonStamped messages with the timestamp of the camera frame.

### Line Detection

Relevant code is in src/cv/cv_node/src/detect_line.py . Line Detection uses Canny with Hough Transform.

Detected Lines are published on the /cv/lines topic as PolygonStamped messages with the timestamp of the camera frame.
