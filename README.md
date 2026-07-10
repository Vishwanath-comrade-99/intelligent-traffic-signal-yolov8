# 🚦 Intelligent Traffic Signal Optimization Using YOLOv8-Based Vehicle Detection and Density Estimation

![Research](https://img.shields.io/badge/Domain-Computer%20Vision-blue)
![YOLOv8](https://img.shields.io/badge/YOLO-v8-success)
![Python](https://img.shields.io/badge/Python-3.10-yellow)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green)
![Deep Learning](https://img.shields.io/badge/AI-Deep%20Learning-red)
![License](https://img.shields.io/badge/License-MIT-brightgreen)

---

## 📌 Project Overview

Urban traffic congestion has become one of the major challenges in modern transportation systems. Conventional traffic lights operate using fixed signal timings, resulting in inefficient traffic flow, increased vehicle waiting time, fuel wastage, and higher emissions.

This project presents an intelligent traffic signal optimization framework that utilizes **YOLOv8** for real-time vehicle detection and lane-wise traffic density estimation. Based on the detected traffic density, the system dynamically allocates green signal durations to each lane, improving traffic flow while minimizing congestion and unnecessary delays.

The proposed approach combines **computer vision**, **deep learning**, and **adaptive traffic control** to create a scalable solution suitable for intelligent transportation systems and smart city applications.

---

# 🎯 Problem Statement

Traditional traffic signal controllers suffer from several limitations:

- Fixed signal timings regardless of traffic density
- Increased vehicle waiting time
- Traffic congestion during peak hours
- Poor utilization of available road capacity
- Higher fuel consumption
- Increased carbon emissions
- Inability to respond to real-time traffic conditions

An intelligent traffic management system capable of adapting to changing traffic conditions is essential for improving transportation efficiency.

---

# 💡 Proposed Solution

The proposed system performs real-time traffic analysis using the YOLOv8 object detection model.

The complete workflow consists of:

1. Capturing live traffic video
2. Extracting video frames
3. Detecting vehicles using YOLOv8
4. Generating vehicle bounding boxes
5. Performing lane-wise vehicle counting
6. Estimating traffic density
7. Computing adaptive green signal duration
8. Dynamically controlling traffic signals
9. Evaluating waiting time reduction

The adaptive control strategy ensures that lanes with higher traffic density receive proportionally longer green signal durations.

---

# ⚙️ System Workflow

```
Traffic Video
      │
      ▼
Frame Extraction
      │
      ▼
YOLOv8 Vehicle Detection
      │
      ▼
Bounding Box Generation
      │
      ▼
Lane-wise Vehicle Counting
      │
      ▼
Traffic Density Estimation
      │
      ▼
Adaptive Signal Timing
      │
      ▼
Green Signal Allocation
      │
      ▼
Performance Evaluation
```

---

# 🚀 Key Features

- Real-time vehicle detection
- Lane-wise vehicle counting
- Traffic density estimation
- Adaptive signal timing
- Dynamic green signal allocation
- Waiting time reduction
- Improved traffic flow
- Intelligent congestion management
- Scalable system architecture
- Smart city compatible

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | System Development |
| YOLOv8 | Vehicle Detection |
| OpenCV | Image Processing |
| Deep Learning | Object Detection |
| Computer Vision | Traffic Monitoring |
| Intelligent Transportation Systems | Adaptive Traffic Control |

---

# 🧠 Core Algorithms

- YOLOv8 Object Detection
- Lane-wise Vehicle Counting
- Traffic Density Estimation
- Adaptive Signal Timing Algorithm
- Dynamic Green Signal Allocation

---

# 📂 Repository Structure

```
intelligent-traffic-signal-yolov8/
│
├── README.md
├── LICENSE
│
├── docs/
│   └── Project Documentation
│
├── images/
│   ├── Workflow Diagram
│   ├── System Architecture
│   ├── Vehicle Detection Output
│   ├── Traffic Density Graph
│   ├── Signal Timing Graph
│   └── Waiting Time Comparison
│
├── python/
│   ├── main.py
│   ├── vehicle_detection.py
│   ├── density_estimation.py
│   ├── traffic_controller.py
│   └── utils.py
│
└── results/
    ├── Performance Analysis
    ├── Graphs
    └── Evaluation Metrics
```

---

# 📈 Performance Highlights

The proposed adaptive traffic control system demonstrates significant improvements over conventional fixed-time traffic signals.

### Achievements

- Intelligent lane-wise signal allocation
- Dynamic traffic density estimation
- Improved traffic flow efficiency
- Reduced average vehicle waiting time
- Better utilization of green signal duration
- Adaptive response to varying traffic conditions
- Efficient congestion management

---

# 🌍 Applications

- Smart Cities
- Intelligent Transportation Systems
- Urban Traffic Management
- Smart Traffic Signals
- AI-based Road Infrastructure
- Adaptive Signal Controllers
- Real-Time Traffic Monitoring

---

# 🔮 Future Enhancements

- Multi-intersection traffic optimization
- Emergency vehicle prioritization
- Pedestrian-aware signal control
- Reinforcement Learning based optimization
- IoT-enabled smart traffic infrastructure
- Cloud-based traffic analytics
- Edge AI deployment
- Real-time hardware implementation

---

# 🤝 Contributing

Contributions are welcome.

If you would like to improve this project:

1. Fork the repository
2. Create a new feature branch
3. Commit your changes
4. Submit a Pull Request

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

It helps others discover the project and encourages future development.

---

# 📜 License

This project is licensed under the **MIT License**.
