# AI-Based Colon Polyp Detection Using CT Colonography

## Project Description
This project focuses on detecting colon polyps from CT colonography images using deep learning techniques.

The project uses image preprocessing and a ResNet50-based deep learning approach to analyse medical images and identify suspicious regions.

## Objectives
- To preprocess CT colonography images.
- To apply deep learning techniques for medical image analysis.
- To implement ResNet50 for feature extraction.
- To visualize important regions using Grad-CAM.

## Technologies Used
- Python
- TensorFlow and Keras
- ResNet50
- Pydicom
- NumPy
- Matplotlib
- Google Colab

## Methodology
1. CT image loading
2. Image preprocessing
3. Image normalization
4. Deep learning model implementation
5. Model training and evaluation
6. Grad-CAM visualization

## Project File
- `pr_project.ipynb` – Main project implementation.

## Disclaimer
This project was developed for academic and research purposes. It is not intended for clinical diagnosis.

## Dataset Information

### Dataset Source
The CT Colonography dataset was obtained from The Cancer Imaging Archive (TCIA), specifically the National CT Colonography Trial (ACRIN 6664).

Official Dataset: https://www.cancerimagingarchive.net/collection/ct-colonography/

### Dataset Details
- Original source: TCIA
- Image format: DICOM (.dcm)
- Patient subset used: 16 patients
- Total slices: Approximately 1,295
- Polyp-positive slices: Approximately 680
- Polyp-negative slices: Approximately 615

### Dataset Labels
- Class 0: No Polyp
- Class 1: Polyp Present

### Preprocessing
The dataset was processed using:
- Hounsfield Unit windowing (-100 to 400 HU)
- Min-Max normalization
- Resizing to 128 × 128 pixels
- Grayscale-to-RGB conversion
- Data augmentation

### Dataset Availability
The original imaging data can be accessed through TCIA. The full collection is larger than the subset used in this project. Please refer to the project report for the reported subset statistics.

**Note:** The exact patient identifiers and subset manifest should be added once recovered from the original dataset files.
