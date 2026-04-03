# Nail Health Classification
This system detects five nail conditions using the YOLOv8 architecture. The model processes 6,816 images for health screening.

# Setup
Clone this repository to your machine.

Install required libraries: pip install ultralytics roboflow opencv-python pandas.

Ensure you have a webcam for the live demo.

# Step 1: Data and Training (Test.ipynb)
Execute Test.ipynb first. This file prepares your model weights.

Cell 0: Data Download
Run this cell to download the yolo26 dataset version 4 from Roboflow. This requires your API key.

Cell 1: Training
Run this cell to train the YOLOv8s model for 100 epochs.

Weight Location
The training process saves your best performance weights as best.pt in the runs directory. Move best.pt to the weights folder for the next step.

# Step 2: Inference and Demo (Demo.ipynb)
Execute Demo.ipynb to see the model in action.

Cell 1: Image Prediction
Run this cell to process images from the Clip Demo directory. The system displays bounding boxes for detected conditions.

Cell 3: Video Prediction
Run this cell to process video files.

Cell 4: Live Webcam
Run this cell to activate your webcam for real time detection. Press q on your keyboard to stop the camera and save the output video.

Cell 6: Metrics Logging
Run this cell to generate batch_inference_metrics.csv. This file logs confidence scores and inference speed for each nail.
