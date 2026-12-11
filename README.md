# DIPTS__WS3
# Experiment: Gaussian Blur and Canny Edge Detection Using OpenCV

## Student Details

**Name:** chevuru koushik

**Registration Number:** 212225240028

**Date:** 05-12-2026

## 1. Aim

To apply Gaussian Blur to an input image to reduce noise and perform Canny Edge Detection to identify the edges and boundaries of objects in the image.

## 2. Software Requirements

- Python
- OpenCV (`cv2`)
- Matplotlib
- NumPy (optional for this implementation)

## 3. Libraries Used

```python
import cv2
import matplotlib.pyplot as plt
```

## 4. Theory

### Gaussian Blur

Gaussian Blur is an image-smoothing technique used to reduce noise and unnecessary details in an image. It applies a Gaussian filter to the image using a kernel.

In this experiment, a 5 × 5 Gaussian kernel with a standard deviation of 1.4 is used.

**Function:**

```python
cv2.GaussianBlur(image, (5, 5), 1.4)
```

### Canny Edge Detection

Canny Edge Detection is an image-processing algorithm used to identify edges and boundaries in an image.

It uses gradient information and two threshold values to identify strong and weak edges.

In this experiment:
- Lower threshold = 180
- Upper threshold = 200

**Function:**

```python
cv2.Canny(blurred, 180, 200)
```

## 5. Procedure

1. Import the required libraries, OpenCV and Matplotlib.
2. Read the input image using `cv2.imread()`.
3. Display the original image using Matplotlib.
4. Apply Gaussian Blur to reduce image noise.
5. Display the Gaussian-blurred image.
6. Apply Canny Edge Detection to identify image boundaries.
7. Display the detected edges in grayscale.
8. Compare the original image, blurred image, and edge-detected image using subplots.

## 6. Algorithm

1. Start.
2. Read the input image.
3. Display the original image.
4. Apply Gaussian Blur with a 5 × 5 kernel and sigma value of 1.4.
5. Apply Canny Edge Detection with thresholds 180 and 200.
6. Display the edge-detected image.
7. Compare all three images.
8. Stop.

## PYTHON PROGRAM:
## Code:
~~~
import cv2
import matplotlib.pyplot as plt
~~~

## Code:
~~~
image = cv2.imread(r"C:\Users\acer\Downloads\dog.jpeg")
~~~
## Code:
~~~
plt.imshow(image[:,:,::-1])
plt.title("Original Image")
~~~
## Output:
<img width="812" height="528" alt="image" src="https://github.com/user-attachments/assets/96262472-824b-4592-9e28-8eb7de63a69d" />

## Code:
~~~
# Apply Gaussian Blur to reduce noise
blurred = cv2.GaussianBlur(image, (5, 5), 1.4)
plt.imshow(blurred[:,:,::-1])
plt.title("Gaussian Blurred")
~~~
## Output:
<img width="732" height="487" alt="image" src="https://github.com/user-attachments/assets/57f8e0d4-8df7-410f-a1e5-1dcc03ce94e6" />

## Code:
~~~
# Apply Canny Edge Detection
#Canny edge detection
edges = cv2.Canny(blurred, threshold1 = 180, threshold2 = 200)

plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
~~~
## Output:
<img width="742" height="478" alt="image" src="https://github.com/user-attachments/assets/81f2d168-b1f9-476e-9405-4741185e28ce" />

## Code:
~~~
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
~~~
## Output:
<img width="1265" height="258" alt="image" src="https://github.com/user-attachments/assets/b10c35c5-c893-44f8-862f-7667c82f6659" />

## 7. Output

The experiment produces three results:

- **Original Image:** Displays the input image.
- **Gaussian Blurred Image:** Displays the smoothed image after noise reduction.
- **Canny Edge Detection:** Displays the detected edges and boundaries.

## 8. Result

Thus, Gaussian Blur was successfully applied to the input image to reduce noise, and Canny Edge Detection was performed to identify the edges and boundaries of objects. The original, blurred, and edge-detected images were successfully displayed and compared.

## 9. Conclusion

This experiment demonstrates how Gaussian smoothing improves image quality for edge detection and how the Canny algorithm extracts important structural information from an image.

---

**Submitted by:** chevuru koushik

**Registration Number:** 212225240028

**Date:** 05-12-2026
