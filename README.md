# Gun-Detection-Using-OpenCV
This project is a real-time gun detection application built using OpenCV and a Haar Cascade classifier that works with a live webcam feed. The program continuously captures video frames from the system camera, resizes them to improve performance, and converts them to grayscale, which is required for Haar-based object detection. A pre-trained cascade model (`cascade.xml`) is then applied to each frame to identify gun-like objects based on learned visual features. When a gun is detected, the system marks the detected region by drawing a bounding box around it and sets a flag to indicate the presence of a weapon. The video feed also displays the current date and time for monitoring and logging purposes. The application keeps running in a loop, showing the live security feed, until a gun is detected or the user manually exits by pressing the **`q`** key, after which the program properly releases the camera resources and closes all OpenCV windows.

**Libraries Used**
NumPy for numerical operations
OpenCV (cv2) for image processing and computer vision
imutils for easy image resizing
datetime to display date and time on the video feed
