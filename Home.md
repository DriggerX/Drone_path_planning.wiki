<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Q-Learning-Based Path Planning Wiki</h1>
<hr>
<h2>🧠 Project Overview</h2>
<p>This project demonstrates how <strong>Q-learning</strong>, a reinforcement learning algorithm, can be used to teach an agent (robot/drone) to find the shortest path in both <strong>2D</strong> and <strong>3D</strong> grid environments with obstacles. The implementation includes:</p>
<ul>
<li>
<p>A grid-based 2D environment with static obstacles.</p>
</li>
<li>
<p>An extended 3D environment with multi-storey building blocks.</p>
</li>
<li>
<p>A modular Python codebase to simulate, train, and visualize the agent's learning process.</p>
</li>
</ul>
<hr>
<h2>🗺️ Problem Statement</h2>
<p>Given a start point and a goal point in a grid with obstacles, the objective is to train an agent to learn the optimal policy (shortest collision-free path) using <strong>model-free reinforcement learning (Q-learning)</strong>.</p>
<hr>
<h2>⚙️ Q-Learning Algorithm</h2>
<h3>🔢 Core Update Rule:</h3>
<pre><code>Q(s, a) = Q(s, a) + α [r + γ max Q(s', a') - Q(s, a)]
</code></pre>
<h3>Parameters:</h3>

Parameter | Description
-- | --
α (Learning rate) | How fast the Q-table updates
γ (Discount rate) | Future reward importance
ε (Exploration rate) | Trade-off between exploration and exploitation


<h3>🧭 Exploration Policy</h3>
<p>An ε-greedy strategy is used with <strong>exponential decay</strong>:</p>
<pre><code>ε = ε_{min} + (ε_{max} - ε_{min}) * exp(-decay * episode)
</code></pre>
<hr>
<h2>🧩 Environment Setup</h2>
<h3>✅ 2D Environment</h3>
<ul>
<li>
<p>Grid: 10x10</p>
</li>
<li>
<p>Obstacles: Predefined static blocks</p>
</li>
<li>
<p>Actions: [up, down, left, right]</p>
</li>
<li>
<p>State: (x, y)</p>
</li>
<li>
<p>Q-table Shape: [10, 10, 4]</p>
</li>
</ul>
<h3>✅ 3D Environment</h3>
<ul>
<li>
<p>Grid: 10x10x10</p>
</li>
<li>
<p>Obstacles: Buildings with variable heights</p>
</li>
<li>
<p>Actions: [up, down, left, right, up_z, down_z]</p>
</li>
<li>
<p>State: (x, y, z)</p>
</li>
<li>
<p>Q-table Shape: [10, 10, 10, 6]</p>
</li>
</ul>
<hr>
<h2>🔄 Workflow &amp; Flowchart</h2>
<h3><strong>Flowchart:</strong></h3>
<pre><code>   +------------------+
   | Initialize Q-Table|
   +------------------+
             |
             v
   +------------------+
   | Set environment  |
   +------------------+
             |
             v
   +--------------------------+
   | For each episode:        |
   |  - Choose action (explore/exploit) |
   |  - Move to next state    |
   |  - Get reward            |
   |  - Update Q-value        |
   |  - Decay ε              |
   +--------------------------+
             |
             v
   +------------------+
   | Use learned Q-Table |
   | for path testing   |
   +------------------+
             |
             v
   +----------------------+
   | Visualize path &amp; grid |
   +----------------------+
</code></pre>
<hr>
<h2>🐍 Code Structure</h2>
<pre><code>.
├── rl_path_optimized.py      # 2D Q-learning implementation
├── rl_3dpath.py              # 3D Q-learning implementation
├── images/
│   └── environment_diagram.jpg  # Visual map layout
├── plots/                    # Generated result plots
├── README.md                 # Project overview
└── wiki/                     # This GitHub Wiki
</code></pre>
<hr>
<h2>📊 Results</h2>
<h3>2D Environment:</h3>
<ul>
<li>
<p>Agent learns to move around complex obstacles to reach the goal.</p>
</li>
<li>
<p>Optimal path plotted using heatmap.</p>
</li>
</ul>
<h3>3D Environment:</h3>
<ul>
<li>
<p>Agent learns vertical and horizontal maneuvers.</p>
</li>
<li>
<p>3D bar plots visualize both buildings and path.</p>
</li>
</ul>
<hr>
<h2>📈 Visualization Samples</h2>
<ul>
<li>
<p><code inline="">matplotlib</code> used for 3D path and bar charts.</p>
</li>
<li>
<p><code inline="">seaborn.heatmap</code> for 2D path visualization.</p>
</li>
</ul>
<hr>
<h2>🚀 Future Work</h2>
<ul>
<li>
<p>Dynamic obstacle support.</p>
</li>
<li>
<p>Continuous space learning via Deep Q Networks (DQN).</p>
</li>
<li>
<p>Real drone integration using ROS or PX4 flight controller.</p>
</li>
</ul>
<hr>
<h2>🙌 Credits</h2>
<ul>
<li>
<p>Developed by: [Your Name]</p>
</li>
<li>
<p>Tools used: Python, NumPy, Matplotlib, Seaborn</p>
</li>
<li>
<p>Special thanks to OpenAI’s support tools for documentation.</p>
</li>
</ul>
<hr>
<h2>📎 Related Files</h2>
<ul>
<li>
<p><code inline="">rl_path_optimized.py</code></p>
</li>
<li>
<p><code inline="">rl_3dpath.py</code></p>
</li>
<li>
<p>2D grid design (image)</p>
</li>
<li>
<p>Q-table output plots</p>
</li>
</ul>
<hr>
<blockquote>
<p>For any questions, check the <a href="https://chatgpt.com/issues">Issues</a> tab or contact the repo maintainer.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Q-Learning-Based Path Planning Wiki

---

## 🧠 Project Overview

This project demonstrates how **Q-learning**, a reinforcement learning algorithm, can be used to teach an agent (robot/drone) to find the shortest path in both **2D** and **3D** grid environments with obstacles. The implementation includes:

* A grid-based 2D environment with static obstacles.
* An extended 3D environment with multi-storey building blocks.
* A modular Python codebase to simulate, train, and visualize the agent's learning process.

---

## 🗺️ Problem Statement

Given a start point and a goal point in a grid with obstacles, the objective is to train an agent to learn the optimal policy (shortest collision-free path) using **model-free reinforcement learning (Q-learning)**.

---

## ⚙️ Q-Learning Algorithm

### 🔢 Core Update Rule:

```
Q(s, a) = Q(s, a) + α [r + γ max Q(s', a') - Q(s, a)]
```

### Parameters:

| Parameter              | Description                                    |
| ---------------------- | ---------------------------------------------- |
| `α` (Learning rate)    | How fast the Q-table updates                   |
| `γ` (Discount rate)    | Future reward importance                       |
| `ε` (Exploration rate) | Trade-off between exploration and exploitation |

### 🧭 Exploration Policy

An ε-greedy strategy is used with **exponential decay**:

```
ε = ε_{min} + (ε_{max} - ε_{min}) * exp(-decay * episode)
```

---

## 🧩 Environment Setup

### ✅ 2D Environment

* Grid: 10x10
* Obstacles: Predefined static blocks
* Actions: \[up, down, left, right]
* State: (x, y)
* Q-table Shape: \[10, 10, 4]

### ✅ 3D Environment

* Grid: 10x10x10
* Obstacles: Buildings with variable heights
* Actions: \[up, down, left, right, up\_z, down\_z]
* State: (x, y, z)
* Q-table Shape: \[10, 10, 10, 6]

---

## 🔄 Workflow & Flowchart

### **Flowchart:**

```
   +------------------+
   | Initialize Q-Table|
   +------------------+
             |
             v
   +------------------+
   | Set environment  |
   +------------------+
             |
             v
   +--------------------------+
   | For each episode:        |
   |  - Choose action (explore/exploit) |
   |  - Move to next state    |
   |  - Get reward            |
   |  - Update Q-value        |
   |  - Decay ε              |
   +--------------------------+
             |
             v
   +------------------+
   | Use learned Q-Table |
   | for path testing   |
   +------------------+
             |
             v
   +----------------------+
   | Visualize path & grid |
   +----------------------+
```

---

## 🐍 Code Structure

```
.
├── rl_path_optimized.py      # 2D Q-learning implementation
├── rl_3dpath.py              # 3D Q-learning implementation
├── images/
│   └── environment_diagram.jpg  # Visual map layout
├── plots/                    # Generated result plots
├── README.md                 # Project overview
└── wiki/                     # This GitHub Wiki
```

---

## 📊 Results

### 2D Environment:

* Agent learns to move around complex obstacles to reach the goal.
* Optimal path plotted using heatmap.

### 3D Environment:

* Agent learns vertical and horizontal maneuvers.
* 3D bar plots visualize both buildings and path.

---

## 📈 Visualization Samples

* `matplotlib` used for 3D path and bar charts.
* `seaborn.heatmap` for 2D path visualization.

---

## 🚀 Future Work

* Dynamic obstacle support.
* Continuous space learning via Deep Q Networks (DQN).
* Real drone integration using ROS or PX4 flight controller.

---

## 🙌 Credits

* Developed by: \[Your Name]
* Tools used: Python, NumPy, Matplotlib, Seaborn
* Special thanks to OpenAI’s support tools for documentation.

---

## 📎 Related Files

* `rl_path_optimized.py`
* `rl_3dpath.py`
* 2D grid design (image)
* Q-table output plots

---

> For any questions, check the [[Issues](https://chatgpt.com/issues)](../issues) tab or contact the repo maintainer.