# **Computer Vision Practical – Quick Function Cheat Sheet**

**Python + OpenCV (**`cv2`**) + NumPy** — Keep this open during your practical. These are the important functions, their syntax, and what they do.

## **0. Common setup (use in almost every program)**

```
import cv2import numpy as npimport matplotlib.pyplot as pltimg = cv2.imread("image.jpg")gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)cv2.imshow("Image", img)cv2.imshow("Gray", gray)cv2.waitKey(0)cv2.destroyAllWindows()
```

For Jupyter/Colab:

```
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))plt.axis("off")plt.show()
```

## **1. Smart Surveillance – Motion Detection**

| Function                        | Purpose                |
| ------------------------------- | ---------------------- |
| `cv2.VideoCapture(0)`           | Access webcam          |
| `cv2.VideoCapture("video.mp4")` | Read video             |
| `cap.read()`                    | Read frame             |
| `cv2.absdiff(frame1, frame2)`   | Find frame differences |
| `cv2.GaussianBlur()`            | Reduce noise           |
| `cv2.threshold()`               | Binary thresholding    |
| `cv2.findContours()`            | Detect moving regions  |
| `cv2.boundingRect()`            | Draw bounding box      |
| `cv2.rectangle()`               | Draw rectangle         |

```
diff = cv2.absdiff(frame1, frame2)blur = cv2.GaussianBlur(diff, (5,5), 0)_, thresh = cv2.threshold(blur, 25, 255, cv2.THRESH_BINARY)contours, _ = cv2.findContours(    thresh, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)for cnt in contours:    x, y, w, h = cv2.boundingRect(cnt)    cv2.rectangle(frame, (x,y), (x+w,y+h), (0,255,0), 2)
```

## **2. Medical Image Analysis – MRI / X-ray**

| Function             | Purpose                         |
| -------------------- | ------------------------------- |
| `cv2.imread()`       | Load medical image              |
| `cv2.cvtColor()`     | Convert to grayscale            |
| `cv2.equalizeHist()` | Histogram equalization          |
| `cv2.createCLAHE()`  | Adaptive histogram equalization |
| `cv2.threshold()`    | Image segmentation              |
| `cv2.medianBlur()`   | Remove noise                    |
| `cv2.GaussianBlur()` | Smooth image                    |
| `cv2.morphologyEx()` | Morphological processing        |

```
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)equalized = cv2.equalizeHist(gray)clahe = cv2.createCLAHE(    clipLimit=2.0, tileGridSize=(8,8))enhanced = clahe.apply(gray)_, segmented = cv2.threshold(    enhanced, 127, 255, cv2.THRESH_BINARY)
```

## **3. Document Processing – Adaptive Thresholding**

| Function                  | Purpose              |
| ------------------------- | -------------------- |
| `cv2.cvtColor()`          | Grayscale conversion |
| `cv2.GaussianBlur()`      | Noise reduction      |
| `cv2.adaptiveThreshold()` | Local thresholding   |
| `cv2.threshold()`         | Global thresholding  |
| `cv2.bitwise_not()`       | Invert image         |

```
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)binary = cv2.adaptiveThreshold(    gray, 255,    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,    cv2.THRESH_BINARY,    11, 2)
```

Remember: `11` = block size (must be odd), `2` = constant C.

## **4. Autonomous Driving – Lane Detection**

| Function             | Purpose                   |
| -------------------- | ------------------------- |
| `cv2.GaussianBlur()` | Smooth image              |
| `cv2.Canny()`        | Edge detection            |
| `cv2.cvtColor()`     | Color conversion          |
| `cv2.line()`         | Draw detected lines       |
| `cv2.HoughLinesP()`  | Detect lines              |
| `cv2.bitwise_and()`  | Apply mask                |
| `np.array()`         | Define region of interest |

```
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)blur = cv2.GaussianBlur(gray, (5,5), 0)edges = cv2.Canny(blur, 50, 150)mask = np.zeros_like(edges)roi = np.array([[(100,500), (400,300), (600,300), (900,500)]])cv2.fillPoly(mask, roi, 255)masked = cv2.bitwise_and(edges, mask)lines = cv2.HoughLinesP(    masked, 1, np.pi/180, 50,    minLineLength=50, maxLineGap=10)
```

## **5. Noise Removal – Median & Gaussian Filters**

| Function                          | Purpose                       |
| --------------------------------- | ----------------------------- |
| `cv2.medianBlur(img, 5)`          | Remove salt-and-pepper noise  |
| `cv2.GaussianBlur(img, (5,5), 0)` | Gaussian smoothing            |
| `cv2.blur(img, (5,5))`            | Average filtering             |
| `cv2.bilateralFilter()`           | Smooth while preserving edges |

```
median = cv2.medianBlur(img, 5)gaussian = cv2.GaussianBlur(    img, (5,5), 0)average = cv2.blur(img, (5,5))bilateral = cv2.bilateralFilter(    img, 9, 75, 75)
```

## **6. Thresholding – Simple, Otsu, Adaptive**

Very important practical

```
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)# Simple threshold_, simple = cv2.threshold(    gray, 127, 255, cv2.THRESH_BINARY)# Otsu threshold_, otsu = cv2.threshold(    gray, 0, 255,    cv2.THRESH_BINARY + cv2.THRESH_OTSU)# Adaptive thresholdadaptive = cv2.adaptiveThreshold(    gray, 255,    cv2.ADAPTIVE_THRESH_MEAN_C,    cv2.THRESH_BINARY,    11, 2)
```

| Type     | Key concept                               |
| -------- | ----------------------------------------- |
| Simple   | Fixed threshold                           |
| Otsu     | Automatically calculates threshold        |
| Adaptive | Different threshold for different regions |

## **7. K-Means Image Segmentation**

| Function        | Purpose                        |
| --------------- | ------------------------------ |
| `img.reshape()` | Convert image into pixel array |
| `np.float32()`  | Convert datatype               |
| `cv2.kmeans()`  | Cluster pixels                 |
| `np.uint8()`    | Convert back to image datatype |
| `reshape()`     | Reconstruct image              |

```
Z = img.reshape((-1, 3))Z = np.float32(Z)criteria = (    cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER,    10, 1.0)K = 3_, labels, centers = cv2.kmeans(    Z, K, None, criteria, 10,    cv2.KMEANS_RANDOM_CENTERS)centers = np.uint8(centers)segmented = centers[labels.flatten()]segmented = segmented.reshape(img.shape)
```

## **8. Morphological Operations**

Very important practical

| Function                             | Operation           |
| ------------------------------------ | ------------------- |
| `cv2.erode()`                        | Shrinks foreground  |
| `cv2.dilate()`                       | Expands foreground  |
| `cv2.morphologyEx(..., MORPH_OPEN)`  | Removes small noise |
| `cv2.morphologyEx(..., MORPH_CLOSE)` | Fills small holes   |
| `cv2.getStructuringElement()`        | Creates kernel      |

```
kernel = np.ones((5,5), np.uint8)erosion = cv2.erode(binary, kernel, iterations=1)dilation = cv2.dilate(binary, kernel, iterations=1)opening = cv2.morphologyEx(    binary, cv2.MORPH_OPEN, kernel)closing = cv2.morphologyEx(    binary, cv2.MORPH_CLOSE, kernel)
```

[PPT - Mathematical Morphology PowerPoint Presentation, free download - ID:5634753](https://images.openai.com/static-rsc-4/OiPli47UauGIgKwZpV6V_ZUUvN5XtKusp6o_TlfeM7R3HS5QoySPJIkExyYSVNuHglnOlEyY6I1JJitnYpQEc1txNnUFDFZOB74nlVDdKB5V-kVxFiX3E68gDoscNEzIElKdI31HR37gJA3EUSeQLTG8yPYH1RBqQzahJTi7Kj4?purpose=inline)

[Binary images and Morphology - Computer Vision | PDF](https://images.openai.com/static-rsc-4/17hx6SdQnvba8_JlMN61wL381W2eTY7492iXynOlvdOA6UI1V9aHqZXsYroAh-lVXD40bGuzCzAqgLZemPS7Zjm2tMWi7WufwJ3dBJ-ggiCDw3Evyx3r31Qd-1Fp2LnQYVYkr-ikKHyEwnFGRTjxmxgm14zWHyfmfB8J_KXtBkk?purpose=inline)

[PPT - Binary Image Analysis Techniques in Computer Vision PowerPoint Presentation - ID:6184972](https://images.openai.com/static-rsc-4/vAmcXFXJ_JmVWlD5NimlRwwEP_mpmr9-MzF6Yk_7hJlUqCrcPIiAG4DXB38tIr7fiUStR7A2L5oLow2RAqTIIcTsXIJLDOZfMEM6tZjlcXS1JSe2YVKqFmrhJG4k6o-Q9W4CbYnY6eTJ0OPxVkldebGDmJcw75Wrjo73i4OQXkM?purpose=inline)

10

## **9. Video Processing – Extract Frames**

```
cap = cv2.VideoCapture("video.mp4")while cap.isOpened():    ret, frame = cap.read()    if not ret:        break    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)    cv2.imshow("Video", gray)    if cv2.waitKey(25) & 0xFF == ord('q'):        breakcap.release()cv2.destroyAllWindows()
```

Important functions:

| Function             | Purpose              |
| -------------------- | -------------------- |
| `cv2.VideoCapture()` | Open video           |
| `cap.read()`         | Read frame           |
| `cap.isOpened()`     | Check video          |
| `cap.get()`          | Get video properties |
| `cap.release()`      | Release video        |
| `cv2.waitKey()`      | Control playback     |
| `cv2.imwrite()`      | Save frame           |

## **10. Image Transformations**

### **Translation**

```
rows, cols = img.shape[:2]M = np.float32([    [1, 0, 100],    [0, 1, 50]])translated = cv2.warpAffine(    img, M, (cols, rows))
```

### **Rotation**

```
rows, cols = img.shape[:2]M = cv2.getRotationMatrix2D(    (cols/2, rows/2), 45, 1)rotated = cv2.warpAffine(    img, M, (cols, rows))
```

### **Scaling**

```
scaled = cv2.resize(    img, None, fx=0.5, fy=0.5)
```

### **Resizing to fixed dimensions**

```
resized = cv2.resize(img, (500, 500))
```

## **Last-minute revision: Functions you must remember**

| Function                    | Remember this          |
| --------------------------- | ---------------------- |
| `cv2.imread()`              | Read image             |
| `cv2.imwrite()`             | Save image             |
| `cv2.imshow()`              | Display image          |
| `cv2.cvtColor()`            | Color conversion       |
| `cv2.resize()`              | Resize                 |
| `cv2.threshold()`           | Thresholding           |
| `cv2.adaptiveThreshold()`   | Adaptive threshold     |
| `cv2.equalizeHist()`        | Histogram equalization |
| `cv2.createCLAHE()`         | CLAHE                  |
| `cv2.GaussianBlur()`        | Gaussian filter        |
| `cv2.medianBlur()`          | Median filter          |
| `cv2.Canny()`               | Edge detection         |
| `cv2.HoughLinesP()`         | Line detection         |
| `cv2.findContours()`        | Contour detection      |
| `cv2.boundingRect()`        | Bounding box           |
| `cv2.erode()`               | Erosion                |
| `cv2.dilate()`              | Dilation               |
| `cv2.morphologyEx()`        | Opening/Closing        |
| `cv2.kmeans()`              | K-Means                |
| `cv2.absdiff()`             | Frame difference       |
| `cv2.warpAffine()`          | Translation/Rotation   |
| `cv2.getRotationMatrix2D()` | Rotation matrix        |
| `cv2.VideoCapture()`        | Video input            |

## **No video available? Use these alternatives.**

You don't need an actual CCTV or driving dataset to revise the functions. Generate a sample video yourself:

```
# Generate a simple video with a moving rectangleout = cv2.VideoWriter(    "sample.mp4",    cv2.VideoWriter_fourcc(*'mp4v'),    10,    (400, 300))for i in range(50):    frame = np.zeros((300, 400, 3), dtype=np.uint8)    cv2.rectangle(        frame, (i*5, 100), (i*5+50, 150),        (255, 255, 255), -1    )    out.write(frame)out.release()
```

**My recommendation for your practical:** Prioritize thresholding, morphological operations, noise removal, transformations, K-Means, and image enhancement. These can all be demonstrated with a single ordinary image. For video processing and surveillance, the generated sample video is enough to test the basic code.

One final tip: Remember the difference between `img.shape` (height, width, channels) and `cv2.resize(img, (width, height))`. This is a common practical mistake.

| Order | Topic                      | Important concepts                         |
| ----- | -------------------------- | ------------------------------------------ |
| 1     | Histogram Processing       | Image histogram, histogram plotting        |
| 2     | Histogram Equalization     | Manual equalization, OpenCV equalizeHist() |
| 3     | Convolution                | Kernel, filter, convolution operation      |
| 4     | Smoothing Filters          | Average, Gaussian, Median, Max, Min        |
| 5     | Sharpening                 | Laplacian, sharpening kernels              |
| 6     | Edge Detection             | Sobel X/Y, Gradient, Laplacian, Canny      |
| 7     | Image Transformations      | Translation, Rotation, Scaling             |
| 8     | Morphological Operations   | Erosion, Dilation, Opening, Closing        |
| --    | --                         | --                                         |
| 9     | Feature Detection          | SIFT, SURF                                 |
| 10    | Image Classification       | KNN, SVM, CNN                              |
| 11    | Image Segmentation         | Thresholding, K-Means, Watershed           |
| 12    | Deep Learning Segmentation | U-Net                                      |
