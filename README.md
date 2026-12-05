# WORKSHOP 03
## Canny-Edge-Detection

## Name :Sairam V 
## Reg. No : 212225230237

## Aim

To detect the edges of an image using the Canny edge detection technique with Python and OpenCV, after reducing the noise using a Gaussian blur.

## Software Required

1. Anaconda - Python 3.7
2. OpenCV (cv2)
3. Matplotlib

## Algorithm:

### Step1:

Import the required libraries (OpenCV and Matplotlib).

### Step2:

Read the input image using `cv2.imread()` and display the original image.

### Step3:

Apply Gaussian blur (5x5 kernel, sigma = 1.4) to reduce the noise in the image.

### Step4:

Apply the Canny edge detector on the blurred image with threshold1 = 180 and threshold2 = 200.

### Step5:

Display the Canny edge detected image.

### Step6:

Compare the original image, the Gaussian blurred image and the Canny edge detected image side by side.

## Program:

### Step 1: Import the Required Libraries

```python
import cv2
import matplotlib.pyplot as plt
```

### Step 2: Read and Display the Original Image

```python
image = cv2.imread("moto.jpeg")
```

```python
plt.imshow(image[:,:,::-1])
plt.title("Original Image")
```

**Output:**
```
Text(0.5, 1.0, 'Original Image')

```
<img width="552" height="366" alt="image" src="https://github.com/user-attachments/assets/c462512d-e655-46a1-ae24-db658e8e4fca" />


### Step 3: Apply Gaussian Blur

```python
# Apply Gaussian Blur to reduce noise
blurred = cv2.GaussianBlur(image, (5, 5), 1.4)
```

```python
plt.imshow(blurred[:,:,::-1])
plt.title("Gaussian Blurred")
```

**Output:**
```
Text(0.5, 1.0, 'Gaussian Blurred')
```
<img width="552" height="366" alt="image" src="https://github.com/user-attachments/assets/e01015ff-572b-4253-9e33-86a31d4e477b" />


### Step 4: Apply Canny Edge Detection

```python
# Apply Canny Edge Detection
#Canny edge detection
edges = cv2.Canny(blurred, threshold1 = 180, threshold2 = 200)
```

```python
plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
```

**Output:**

```
Text(0.5, 1.0, 'Canny Edge Detection')
```
<img width="552" height="366" alt="image" src="https://github.com/user-attachments/assets/77103cb7-25be-4cbd-b5c4-80e5b32dffbd" />


### Step 5: Comparison of Images

```python
#Comparision of Images.
plt.figure(figsize=(12, 4))

plt.subplot(1, 3, 1)
plt.imshow(image[:,:,::-1])
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(blurred[:,:,::-1])
plt.title("Gaussian Blurred")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
plt.axis("off")

plt.tight_layout()
plt.show()
```

**Output:**
<img width="1190" height="272" alt="image" src="https://github.com/user-attachments/assets/f3e5c767-324c-4d13-b27f-408a5214a907" />


## Output:

<img width="1190" height="272" alt="image" src="https://github.com/user-attachments/assets/4c2f5b0b-5832-4147-9743-297406d36b4a" />

## Result:

Thus, the edges of the image were successfully detected using Canny edge detection in Python and OpenCV, and the original, Gaussian blurred and edge detected images were compared.
