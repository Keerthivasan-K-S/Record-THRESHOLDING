# THRESHOLDING
## Aim
To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm

### Step1:
Load the necessary packages.

### Step2:
Read the Image and convert to grayscale.

### Step3:
Use Global thresholding to segment the image.

### Step4:
Use Adaptive thresholding to segment the image.

### Step5:
Use Otsu's method to segment the image and display the results.

## Program

## NAME : Keerthivasan K S
## REG NO : 212224230120

## Load the necessary packages
```py
import cv2
import matplotlib.pyplot as plt

```

## Read the Image and convert to grayscale
```py
image=cv2.imread('pic.jpeg')
gray_img=cv2.cvtColor(image,cv2.COLOR_BGR2GRAY)
```
## Original Image
```py
plt.subplot(2,2,1)
plt.imshow(cv2.cvtColor(image,cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')
```
## Use Global thresholding to segment the image
```py
_,global_thresholded = cv2.threshold(gray_img, 127, 255, cv2.THRESH_BINARY)
```

## Use Adaptive thresholding to segment the image
```py
adaptive_thresholded = cv2.adaptiveThreshold(gray_img, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)
```

## Use Otsu's method to segment the image
```py
_,otsu_thresholded = cv2.threshold(gray_img, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
```
## Global Thresholding
```py
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')
```

## Adaptive Thresholding
```py
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')
```
## Otsu's Method
```py
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')
```
## Show the plot
```py
plt.tight_layout()
plt.show()
```


## Output

### Original Image
<br>
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/c2d55e63-d965-455b-9458-973cd5e3d257" />
<br>

### Global Thresholding
<br>
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/f6263e9b-0267-4d61-9489-f36c5fbf440c" />

<br>

### Adaptive Thresholding
<br>
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/aa3ac104-d834-4d43-9368-2f91ceb75454" />

<br>

### Optimum Global Thesholding using Otsu's Method
<br>
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/5d84f447-be10-4dfd-89fc-159f719f54cc" />

<br>


## Result
Thus the images are segmented using global thresholding, adaptive thresholding and optimum global thresholding using python and OpenCV.
