# 👁️ AI-Based Employee Attendance Tracking System

### Smart Face Recognition. Automated Attendance. Zero Duplicate Entries.

An AI-powered attendance tracking system that uses **real-time facial recognition** to identify employees and automatically record their attendance through a webcam. No manual entries, no repetitive attendance marking!

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Face%20Recognition-AI-orange" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

---

## ✨ About the Project

Say goodbye to traditional attendance tracking!

This project brings automation to employee attendance management using face recognition technology. It identifies registered employees from a live webcam feed and records their attendance with the corresponding date and time.

Each employee is recognized using facial encodings generated from their registered images. The system also prevents duplicate attendance entries, ensuring that an employee is marked only once per day.

Unknown faces are identified but never added to the attendance records.

## 🚀 Key Features

- 👤 **Employee Registration** – Register employees using their images.
- 🧠 **Face Encoding** – Extract and store unique facial features.
- 📷 **Real-Time Recognition** – Identify employees through a live webcam.
- 🕒 **Automatic Attendance** – Record employee name, date, and time.
- 🔒 **Duplicate Prevention** – Mark attendance only once per employee per day.
- ❓ **Unknown Face Detection** – Ignore unregistered individuals.
- 📊 **CSV Storage** – Maintain attendance records in an easily accessible CSV file.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Image processing and webcam access |
| face_recognition | Face detection and recognition |
| NumPy | Numerical operations |
| Pandas | Attendance data management |
| Pickle | Storing and loading face encodings |


## ⚙️ How It Works

```text
Employee Images
      ↓
Face Detection & Encoding
      ↓
Save Encodings using Pickle
      ↓
Live Webcam Feed
      ↓
Face Recognition
      ↓
Is the Employee Registered?
      ↓
  ┌───────────────┐
  │               │
 YES             NO
  │               │
Record          Display
Attendance      "Unknown"
  │               │
  ↓               ↓
Check for       Ignore
Duplicates      Attendance
  │
  ↓
Save to CSV
```

## 📋 Attendance Records

The system automatically generates an `Attendance.csv` file.

| Name | Date | Time |
|---|---|---|
| Employee1 | 2026-12-19 | 09:15:30 |
| Employee2 | 2026-12-19 | 09:22:10 |

Each registered employee can have only one attendance entry per day.


**4. Add employee images**

Place registered employee images inside the `Images` folder. Use the employee's name as the image filename.

For example:
- `Taylor Swift.jpg`

**5. Run the notebook**

Open `attendance.ipynb` in Jupyter Notebook or VS Code and execute the cells in order.

Make sure your webcam is connected.

## 🔮 Future Enhancements

- Multiple reference images for each employee.
- Improved recognition under varying lighting conditions.
- Graphical user interface for employee management.
- Attendance analytics and report generation.
- Exportable daily and monthly attendance reports.

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>