# 🤖 Robot Path Planning using A* Search Algorithm

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Algorithm](https://img.shields.io/badge/Algorithm-A*%20Search-green)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-orange)
![NumPy](https://img.shields.io/badge/Library-NumPy-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📌 Overview

This project demonstrates **robot path planning** using the **A* (A-Star) Search Algorithm**, one of the most widely used algorithms in robotics, autonomous navigation, and game AI.

The robot navigates through a 2D grid environment while avoiding obstacles and computing the shortest path from the start location to the goal.

This project was developed entirely in **Python** using **NumPy** and **Matplotlib**.

---

# 🚀 Features

- ✅ A* Search Algorithm
- ✅ Shortest Path Planning
- ✅ Grid-Based Environment
- ✅ Static Obstacles
- ✅ Robot Path Visualization
- ✅ Robot Movement Animation
- ✅ JSON Report Generation
- ✅ Performance Statistics
- ✅ High-Resolution Map Export

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core Programming |
| NumPy | Grid Representation |
| Matplotlib | Visualization |
| Heapq | Priority Queue for A* |
| JSON | Export Robot Report |
| Google Colab | Development Environment |
| Git & GitHub | Version Control |

---

# 📂 Project Structure

```
robot-path-planning/
│
├── notebook/
│   └── Robot_Path_Planning.ipynb
├── outputs/
│   ├── robot_map.png
│   └── robot_report.json
├── README.md
├── LICENSE
└── requirements.txt
```

---

# ⚙️ Algorithm Workflow

1. Create a grid environment
2. Place obstacles
3. Define start position
4. Define goal position
5. Calculate heuristic (Manhattan Distance)
6. Explore neighboring cells
7. Find shortest collision-free path
8. Visualize robot navigation
9. Export results

---


# 📊 Sample Robot Report

```json
{
    "Algorithm": "A*",
    "Grid Size": 10,
    "Obstacles": 8,
    "Path Length": 18,
    "Execution Time": 0.00018,
    "Start": [0,0],
    "Goal": [9,9],
    "Success": true
}
```

---

# ▶️ How to Run

Clone the repository

```bash
git clone https://github.com/Harsha1501/robot-path-planning.git
```

Install dependencies

```bash
pip install numpy matplotlib
```

Run the notebook

```
Robot_Path_Planning.ipynb
```

---

# 📈 Results

The robot successfully:

- Planned the shortest path
- Avoided all obstacles
- Reached the destination
- Generated a JSON report
- Produced a visualization of the computed route

---

# 💡 Future Improvements

- Dynamic obstacle avoidance
- Dijkstra Algorithm comparison
- RRT Path Planning
- RRT* Algorithm
- A* with Diagonal Movement
- Interactive obstacle placement
- ROS2 Navigation Stack
- SLAM Integration
- Gazebo Simulation
- Real Robot Deployment

---

# 🎯 Applications

- Mobile Robots
- Warehouse Automation
- Autonomous Vehicles
- Drone Navigation
- Indoor Mapping
- Delivery Robots
- Search and Rescue Robots
- Game AI

---

# 👨‍💻 Author

**Harsha**

Aspiring AI & Robotics Engineer

- Python
- Computer Vision
- Machine Learning
- Robotics
- Path Planning

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!