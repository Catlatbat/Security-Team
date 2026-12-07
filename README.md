# Security-Team

AI Vision Pan Tracker
Project Summary: 
We created a AI powered person-tracking camera system. This system was built using a Raspberry pi 5, YOlOv8, and python and lastly an arduino. 
The way this system works is that it uses a webcam to capture a live video feed and YOLOv8 detects the person in the live feed. Once the system detects someone in the feed, however if there is many people in the screen the system will lock in on the closet person, the motor will then adjust the camera direction so it keeps the person who it lock in on in the center. 

Webcam ──> Pi App.py ───── USB serial (115200) ─────> 254ProjectServo.ino ──> pan servo
           YOLOv8n ONNX      "<T:err_x,Kp,dz,step>"      smoothing + clamp       (D9)
           PyQt6 GUI


The tech used in the project: 
Arduino 
Hobby servo signal wire on D9 
USB webcam
Windows PC or Raspberry Pi 4/5

Instructions how to set it up:

1.) Open 254ProjectServo/254ProjectServo.ino
2.) This is the python enviroment
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / Raspberry Pi
source .venv/bin/activate

pip install -r requirements.txt

3.) Apply the model 
pip install ultralytics
yolo export model=yolov8n.pt format=onnx imgsz=320

4.) Run the model 
python "Pi App.py"

After you run the model you should be prompt a window 
The window will ask to scan for cameras 
click the camera you will like to use
then start the camera feed then turn on the auto tracking. 

This is the control button information with a description of what it does when you click on that button 
◀ / ▶ buttons, Left / Right arrow keys	
● Center button, Space	Recentre to 90° (1500 µs)
Step Size	Degrees per jog (1–30)
Gain (Kp)	How hard the servo corrects per pixel of error (0.02–0.40)
Max Speed	Per-update movement cap in µs — lower is smoother, higher is snappier
Deadzone	Pixel error tolerated before the servo moves at all, which stops hunting
