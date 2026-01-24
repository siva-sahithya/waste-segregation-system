# Robotic Waste Segregator System Using AI and ESP32

## Overview
This project implements a functional prototype of an AI-powered robotic waste segregation system designed for smart city applications. The system automatically identifies waste objects using a deep learning model and physically segregates them using a robotic arm controlled by an ESP32 microcontroller.

The goal is simple: reduce human effort, improve sorting accuracy, and demonstrate a real-world integration of AI, embedded systems, and robotics in one working pipeline.

## System Architecture
The system follows a linear and reliable flow:

1. Waste object is placed on the conveyor belt
2. Ultrasonic sensor detects object presence
3. Webcam captures the object image
4. AI/ML model classifies the waste type
5. Classification result is sent to ESP32
6. Robotic arm picks and places the object into the correct bin

Categories supported:
- Hazardous
- Recyclable
- Non-recyclable

## Hardware Components
- ESP32 microcontroller
- 5 DOF robotic arm with servo motors
- Ultrasonic sensor (HC-SR04)
- USB webcam
- Conveyor belt with DC motor and speed controller
- Motor driver module
- External power supply
- Mechanical frame and base

## Software Stack

### AI and Vision
- Python
- TensorFlow / Keras
- MobileNet-based CNN model
- OpenCV for image capture

### Embedded System
- Arduino IDE
- ESP32 serial communication
- Servo motor control logic

### Model Performance
- Final test accuracy: 93.27 percent
- Final test loss: 0.4092
- Training time: approximately 4 hours

The model was trained on a custom dataset of waste images and optimized for real-time inference.

## Working Principle
The webcam continuously monitors the conveyor belt. When the ultrasonic sensor detects an object, the frame is captured and sent to the trained model. The predicted class is then transmitted to the ESP32 via serial communication. Based on the received class, the ESP32 moves the robotic arm to the correct bin location and releases the object.

This closed-loop system ensures accurate and repeatable segregation without manual intervention.

## Repository Structure
```
├── ai_model/
│   ├── training_code.py
│   ├── model.h5
│   └── dataset/
├── esp32_code/
│   └── esp32_servo_control.ino
├── hardware/
│   └── block_diagram.jpeg
├── media/
│   ├── working.mp4
│   └── prototype_images.jpeg
├── README.md
```

## Setup Instructions

### 1. Clone Repository
```
git clone https://github.com/your-username/robotic-waste-segregator.git
cd robotic-waste-segregator
```

### 2. AI Model Setup
- Install Python dependencies
```
pip install tensorflow opencv-python numpy
```
- Run the training script or load the pretrained model

### 3. ESP32 Setup
- Open Arduino IDE
- Select ESP32 board and correct COM port
- Upload the code from esp32_code folder

### 4. Hardware Setup
- Connect servos to ESP32 PWM pins
- Connect ultrasonic sensor to GPIO pins
- Power motors separately to avoid voltage drops
- Mount the webcam facing the conveyor belt

## Results
- Real-time classification and segregation achieved
- Reliable object detection using ultrasonic sensor
- Stable serial communication between AI system and ESP32
- Working prototype validated through continuous testing

## Applications
- Smart city waste management
- Recycling plants
- Industrial waste sorting
- Educational demonstration of AIoT systems

## Future Improvements
- Replace webcam with ESP32-CAM for full edge deployment
- Add IoT dashboard for monitoring statistics
- Improve model accuracy with more diverse dataset
- Increase conveyor speed with better synchronization
- Add weight sensor for multi-modal classification

## Project Status
Prototype completed and tested successfully. This project is suitable for hackathons, academic submissions, and further product-level development.
