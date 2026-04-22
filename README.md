An advanced, production-grade Object Detection and Tracking system engineered with Python. This project transitions beyond standard frame-differencing by integrating **Deep Learning (YOLOv8)** for robust classification and persistent Multi-Object Tracking (ByteTrack).
Perfect for monitoring systems, traffic analysis, or any application requiring continuous tracking and structured event auditing.
## 🚀 Key Features
* **Deep Learning Integration**: Replaced standard MOG2 algorithms with Ultralytics YOLOv8 for precise classification (distinguishing between humans, cars, trucks, etc. instead of just "moving pixels").
* **Persistent Object Tracking**: Incorporates `ByteTrack` to assign persistent tracking IDs across sequential frames, intelligently maintaining links even during temporary occlusions.
* **Modular OOP Architecture**: Designed with decoupled modules (`src/detector.py`, `src/event_logger.py`, `config/`), reflecting standard software engineering practices over monolithic scripts.
* **Automated Auditing**: Automatically logs specific crossing events to a CSV database and captures timestamped visual screenshots to an asynchronous `output/` directory.
* **Configuration Management**: Fully decoupled configuration via `config.yaml`, enabling threshold tuning without modifying source code.
## 🧠 System Architecture
```mermaid
graph TD
    A[Webcam / Video Source] -->|Raw Frames| B(Object Detector - YOLOv8)
    B -->|Bounding Boxes, Confidence, Classes| C{ByteTrack Multi-Object Tracker}
    C -->|Persistent Track IDs| D(Main Orchestrator)
    
    D -->|Annotated Frame Display| E[OpenCV User Interface]
    D -->|New Event Trigger| F[Event Logger Module]
    
    F -->|Log Event| G[(CSV Database)]
    F -->|Capture Screenshot| H[output/ Directory]
    
    I[config.yaml] -.->|Injects settings into| D
