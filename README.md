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

## IMPORTANT CONFIGURATION NOTICE

You must verify and update the file paths before running the notebooks.
Your local machine directory will differ from the current code.

Weights Configuration
The model loads best.pt from the runs folder.
If you move this file, you must update the path in Demo.ipynb cell one.
Ensure the weight file path is correct to avoid a FileNotFoundError.

Output Path Configuration
Cells one and six in Demo.ipynb contain a project path.
This path controls where the system saves detection images and CSV logs.
You must change this path to a folder on your own computer.
Use a relative path like ./output to ensure it works in any directory.

Example change for cell six:
Change project_directory = r"D:\Documents..." to project_directory = "output".
