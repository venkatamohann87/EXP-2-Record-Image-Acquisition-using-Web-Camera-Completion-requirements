# Image Capture and Video Processing Using OpenCV

---

## Aim

To write a Python program using OpenCV to capture an image from the webcam and perform the following operations:

1. Write the frame as a JPG file  
2. Display the video  
3. Display the video by resizing the window  
4. Rotate and display the video  

---

## 🛠️ Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  

---

## ⚙️ Algorithm

### Step 1:
Import the required libraries and initialize the webcam using `cv2.VideoCapture()`.

### Step 2:
Capture frames continuously from the webcam.

### Step 3:
Save a frame as a JPG image using `cv2.imwrite()`.

### Step 4:
Display the live video stream using `cv2.imshow()`.

### Step 5:
Resize the frame and rotate it using OpenCV functions, then display the processed frames.



## 💻 Program

### Developed By:
**Name:** VENKATA MOHAN N

### Register No: 212224230298
```
import cv2
import matplotlib.pyplot as plt
from IPython.display import clear_output
import time

cap = cv2.VideoCapture(0)
ret, frame = cap.read()
if ret:
    cv2.imwrite("cap.jpeg", frame)
cap.release()    

captured_image = cv2.imread("cap.jpeg")

plt.imshow(captured_image[:,:,::-1])
plt.title('Captured Frame')
plt.axis('off')
plt.show()

cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    resized_frame = cv2.resize(frame, (10, 15))  # Resize to 320x240
    frame_rgb = cv2.cvtColor(resized_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()

cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    rotated_frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    frame_rgb = cv2.cvtColor(rotated_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.03)

cap.release()

```



## Output

### i) Write the frame as JPG image
Captured image is saved as `captured_image.jpg`
<img width="465" height="358" alt="image" src="https://github.com/user-attachments/assets/3320a67d-1c88-400a-b7de-6f1fb977c722" />


### ii) Display the video
Live webcam video is displayed


<img width="489" height="366" alt="image" src="https://github.com/user-attachments/assets/b822ae9d-cbe6-4606-b08f-2db517b3b28f" />

### iii) Display the video by resizing the window
Video is shown in resized resolution (640 × 480)

<img width="309" height="385" alt="image" src="https://github.com/user-attachments/assets/1ab78fc9-ab1a-4fe1-85b9-450f2e2151b2" />

### iv) Rotate and display the video
Video is displayed after rotation (90° clockwise)

<img width="326" height="383" alt="image" src="https://github.com/user-attachments/assets/e1c33ae1-dfa4-4d0e-b216-14d0075528a8" />



## Result

Thus, the image is successfully captured from the webcam and various video processing operations such as saving, displaying, resizing, and rotating are performed using OpenCV.
