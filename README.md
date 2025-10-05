# FCV-Final-Project

This is the final project for the Fundamentals of Computer Vision course at Iran University of Science and Technology. The project is about reading bank card numbers and national ID numbers using computer vision.

## Description

The project is divided into two main parts:

1.  **Card Detection:** This part is about detecting the card in the image and cropping it. Two methods are implemented for this part:
    *   **Image Processing:** This method uses traditional image processing techniques like thresholding, morphological operations, and contour detection to detect the card.
    *   **Deep Learning:** This method uses a pre-trained YOLOv7 model to detect the card.

2.  **OCR:** This part is about reading the numbers from the cropped card. Two methods are implemented for this part:
    *   **Image Processing:** This method uses traditional image processing techniques like thresholding, morphological operations, and contour detection to detect the digits.
    *   **Deep Learning:** This method uses a pre-trained ResNet50 model to detect the digits.

## Members

*   Mohammad Darmanloo - 99521262
*   Seyed Mohammad Ali Fakhari - 99521496

## Dataset

The dataset used in this project is available at the following link:
[https://drive.google.com/drive/folders/1g_cGSMvIHBOb9GEFWTcwXRhgPH-vS6u9?usp=drive_link](https://drive.google.com/drive/folders/1g_cGSMvIHBOb9GEFWTcwXRhgPH-vS6u9?usp=drive_link)
