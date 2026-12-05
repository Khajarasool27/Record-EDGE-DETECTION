# Experiment 6: Edge Detection
## Name : B.Khaja Rasool
## REG NO: 212224230040

## Aim
To implement different edge detection techniques using Python and OpenCV to identify the edges and boundaries of objects in an image.

## Objectives
- To read and display an input image.
- To convert a color image into a grayscale image.
- To implement Sobel Edge Detection.
- To detect horizontal and vertical edges using Sobel operators.
- To implement Laplacian Edge Detection.
- To implement Canny Edge Detection.
- To compare the results obtained using different edge detection techniques.


## Algorithm
1. Start the program.
2. Import OpenCV, NumPy, and Matplotlib libraries.
3. Read the input image using `cv2.imread()`.
4. Convert the input image into grayscale using `cv2.cvtColor()`.
5. Display the original image.
6. Apply the Sobel operator in the X direction using `cv2.Sobel()`.
7. Apply the Sobel operator in the Y direction using `cv2.Sobel()`.
8. Combine both Sobel outputs using `cv2.magnitude()`.
9. Display the Sobel edge detection result.
10. Apply Laplacian Edge Detection using `cv2.Laplacian()`.
11. Display the Laplacian edge detection result.
12. Apply Canny Edge Detection using `cv2.Canny()` with threshold values 50 and 150.
13. Display the Canny edge detection result.
14. Stop the program.

## Program

### 1. Import Libraries and Display Original Image

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('My_Image.png')  # Replace with your image path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Original Image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')
```
## OUTPUT
<img width="613" height="435" alt="image" src="https://github.com/user-attachments/assets/031bbd15-838b-4110-af46-674b3d103163" />


### 2. Sobel Edge Detection

```python
sobel_x = cv2.Sobel(gray_image, cv2.CV_64F, 1, 0, ksize=5)  # Sobel in x direction
sobel_y = cv2.Sobel(gray_image, cv2.CV_64F, 0, 1, ksize=5)  # Sobel in y direction

sobel_combined = cv2.magnitude(sobel_x, sobel_y)  # Combine both directions

plt.imshow(sobel_combined, cmap='gray')
plt.title('Sobel Edge Detection')
plt.axis('off')
```

## OUTPUT
<img width="610" height="432" alt="image" src="https://github.com/user-attachments/assets/e5da45a9-283c-4c3a-bd98-e071c60e1128" />


### 3. Laplacian Edge Detection

```python
laplacian = cv2.Laplacian(gray_image, cv2.CV_64F)

plt.imshow(laplacian, cmap='gray')
plt.title('Laplacian Edge Detection')
plt.axis('off')
```
## OUTPUT
<img width="611" height="438" alt="image" src="https://github.com/user-attachments/assets/08d80883-fb8e-49d7-abda-c4bb675ad0e9" />


### 4. Canny Edge Detection

```python
canny_edges = cv2.Canny(gray_image, 50, 150)

plt.imshow(canny_edges, cmap='gray')
plt.title('Canny Edge Detection')
plt.axis('off')
```
## OUTPUT
<img width="612" height="435" alt="image" src="https://github.com/user-attachments/assets/c152824b-be32-4d6e-a056-8ea87db1ab5f" />


## Result
Different edge detection techniques were implemented successfully using OpenCV. Sobel Edge Detection, Laplacian Edge Detection, and Canny Edge Detection were applied to the input image. The detected edges were displayed using Matplotlib for comparison.
