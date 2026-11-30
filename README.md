# AI-Powered Smart Surveillance System

**Computer Vision-Based Intelligent Image and Video Analysis**

An AI-powered smart surveillance project developed in Python using OpenCV and YOLOv8. The notebook combines traditional computer vision techniques with deep-learning-based object detection and tracking to analyze uploaded images and videos. It also includes OCR-based text extraction and an interactive Gradio dashboard.

---

## Project Overview

The **AI-Powered Smart Surveillance System** demonstrates how image processing, object detection, motion analysis, object tracking, and text recognition can be brought together in one computer vision workflow.

The project accepts:
- An image for image enhancement, segmentation, feature extraction, face detection, object detection, and OCR.
- A video for motion detection, optical-flow visualization, object tracking, and OCR on sampled frames.

A Gradio dashboard is included to make image and video analysis accessible through a simple interface.

## Project Modules

### 1. Image Processing
- Loads the input image.
- Resizes the image to **640 × 480**.
- Converts the image to grayscale.
- Applies **CLAHE (Contrast Limited Adaptive Histogram Equalization)** for image enhancement.

### 2. Image Segmentation
- Applies **Canny Edge Detection** to identify image edges.
- Uses binary thresholding to separate foreground and background intensity regions.
- Detects and visualizes contours.

### 3. Feature Extraction
- Extracts image features using **Histogram of Oriented Gradients (HOG)**.
- Displays a HOG feature visualization.
- Saves the extracted feature array.

### 4. Face Detection
- Uses OpenCV's pre-trained **Haar Cascade Frontal Face** classifier.
- Detects and marks face regions in the input image.

### 5. Object Detection
- Uses the pre-trained **YOLOv8n** model from Ultralytics.
- Detects objects in the input image.
- Displays class labels and confidence scores with bounding boxes.

### 6. Motion Detection
- Uses OpenCV's **MOG2 background subtractor**.
- Applies morphological opening to reduce noise in the motion mask.
- Displays sample video frames alongside their motion masks.

### 7. Optical Flow
- Uses the **Farneback optical flow** method.
- Visualizes movement between two consecutive video frames using motion vectors.

### 8. Object Tracking
- Combines YOLOv8 object detection with the **ByteTrack** tracker.
- Assigns tracking IDs to detected objects across video frames.
- Generates an annotated tracking video.
- Saves a JSON summary containing processed-frame information and tracking IDs.

### 9. OCR Integration
- Uses **Tesseract OCR** through `pytesseract`.
- Extracts text from an uploaded image after grayscale conversion and Otsu thresholding.
- Checks every 30th video frame for readable text.
- Saves extracted image and video text in a text file.

### 10. Gradio Dashboard
The notebook creates an interactive dashboard with two tabs:

**Image Surveillance**
- Upload an image.
- View the resized and enhanced image.
- View Canny edges and contour segmentation.
- View HOG visualization, face detection, and YOLO detection.
- Read an image analysis report with detection counts and OCR text.

**Video Surveillance**
- Upload a video.
- View the annotated object-tracking video.
- View a motion-detection output.
- Read a video analysis report with processed-frame count, unique tracking IDs, and extracted text.

---

## Technologies and Libraries

| Technology | Usage in this project |
|---|---|
| Python | Main programming language |
| OpenCV | Image processing, face detection, motion detection, optical flow, and video handling |
| NumPy | Numerical operations and arrays |
| Matplotlib | Displaying image and video-analysis results |
| Pandas | Data handling library imported in the notebook |
| scikit-learn | Machine-learning library imported in the notebook |
| scikit-image | HOG feature extraction and visualization |
| Ultralytics YOLOv8 | Pre-trained object detection and tracking model |
| ByteTrack | Multi-object tracking |
| Tesseract OCR | Text recognition |
| pytesseract | Python interface for Tesseract OCR |
| Gradio | Interactive web-based dashboard |
| Google Colab | Notebook execution environment |

## Project Workflow

```text
Input Image / Input Video
          |
          v
   Image or Video Loading
          |
          +-------------------------------+
          |                               |
          v                               v
     IMAGE ANALYSIS                 VIDEO ANALYSIS
          |                               |
   Image Processing                Motion Detection
          |                               |
   Image Segmentation               Optical Flow
          |                               |
   HOG Feature Extraction            YOLOv8 + ByteTrack
          |                               |
   Haar Cascade Face Detection       Video OCR
          |                               |
   YOLOv8 Object Detection            Tracking Output
          |                               |
   Image OCR                           |
          |                               |
          +---------------+---------------+
                          |
                          v
                  Gradio Dashboard
                          |
                          v
                 Analysis and Outputs
```

## Repository Structure

```text
AI-Powered-Smart-Surveillance/
│
├── AI_Powered_Smart_Surveillance_GitHub.ipynb
├── README.md
│
└── AI_Smart_Surveillance/
    ├── images/
    ├── videos/
    ├── outputs/
    └── models/
```

The notebook creates the `AI_Smart_Surveillance` folders when its setup cell is executed. The `images`, `videos`, and `models` folders are created for project organization; the notebook's current workflow uses Colab upload prompts for input media.

## Installation and Requirements

### Recommended environment

- Google Colab (recommended because the notebook uses Google Colab file-upload functions).
- Internet connection to install packages and load the YOLOv8n model.
- Python environment compatible with the listed libraries.
- Tesseract OCR system application.

### Install Python libraries

Run the following in a notebook cell or terminal:

```bash
pip install opencv-python-headless numpy matplotlib pandas scikit-learn scikit-image ultralytics pytesseract gradio
```

### Install Tesseract OCR

For Google Colab or Debian/Ubuntu:

```bash
apt-get update
apt-get install -y tesseract-ocr
```

Tesseract is a separate system application; installing `pytesseract` alone does not install the OCR engine.

## How to Run the Project

### Option 1: Google Colab (Recommended)

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook**.
3. Upload `AI_Powered_Smart_Surveillance_GitHub.ipynb`.
4. Run the notebook cells in order, from top to bottom.
5. When prompted, upload an image for image analysis.
6. Upload a video when the video-analysis section requests it.
7. Continue running the cells to execute the image and video modules.
8. Run the final dashboard cells.
9. Open the Gradio link shown in the output to use the dashboard.

### Option 2: Local Jupyter Notebook

The notebook currently uses `google.colab.files.upload()` for image and video uploads and uses a Colab-style Tesseract installation command. To run it locally, first install the dependencies and Tesseract OCR, then replace the Colab upload cells with local file paths or a Jupyter-compatible upload method. Run the remaining cells in order.

---

## Generated Output Files

The notebook saves its analysis outputs in:

```text
AI_Smart_Surveillance/outputs/
```

| File | Description |
|---|---|
| `resized.jpg` | Resized input image |
| `grayscale.jpg` | Grayscale image |
| `enhanced.jpg` | CLAHE-enhanced image |
| `canny_edges.jpg` | Canny edge-detection result |
| `threshold.jpg` | Binary thresholding result |
| `segmentation.jpg` | Contour visualization |
| `hog_features.npy` | Extracted HOG feature array |
| `hog_visualization.jpg` | HOG feature visualization |
| `face_detection.jpg` | Image with detected face regions |
| `yolo_detection.jpg` | YOLOv8 object-detection result |
| `motion_detection.jpg` | Sample motion mask |
| `motion_original.jpg` | Original frame corresponding to the sample motion mask |
| `optical_flow.jpg` | Farneback optical-flow visualization |
| `object_tracking.mp4` | Annotated object-tracking video |
| `tracking_summary.json` | Summary of processed frames and tracking IDs |
| `ocr_results.txt` | OCR text extracted from the image and sampled video frames |

Files are generated when the corresponding notebook cells complete successfully. Actual detections and OCR results depend on the uploaded media.

## Key Features

- Image and video analysis in one notebook.
- Classical computer vision and deep-learning-based object detection.
- Face-region detection using Haar Cascade.
- Motion analysis using MOG2 and Farneback optical flow.
- Object tracking using YOLOv8 and ByteTrack.
- OCR-based text extraction from images and sampled video frames.
- Saved image, video, JSON, NumPy, and text outputs.
- Interactive Gradio dashboard for image and video analysis.

## Limitations and Responsible Use

- This is an educational computer vision project, not a certified security, identity-verification, or emergency-response system.
- Haar Cascade detects face regions; it does **not** identify who a person is.
- YOLOv8 results depend on the model's supported classes, image quality, lighting, camera angle, and confidence threshold.
- OCR accuracy depends on text size, clarity, orientation, and image quality.
- Motion detection may also respond to background changes, shadows, or camera movement.
- The notebook uses a pre-trained YOLOv8n model; it does not include custom model training.
- Use media only when you have permission to process it. Respect privacy and applicable laws.
- The dashboard launches Gradio with `share=True`, which creates a shareable link. Avoid using public sharing links with private or sensitive footage.

## Future Scope

- Add live webcam or CCTV stream input.
- Add configurable object classes and detection thresholds.
- Improve dashboard reporting and export options.
- Add more robust error handling and local file selection.
- Evaluate detection, tracking, and OCR performance on a documented test dataset.

## Author

**Yadveer Singh**

---

*Developed as an AI and Computer Vision project using Python and open-source libraries.*
