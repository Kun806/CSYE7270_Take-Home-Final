# 🎮 Teaching Behavior Trees in Unity  
### Final Project – CSYE / AI in Game Development  
#### By Kun Hu

---

## 📘 Overview

This project is an **instruction-focused demonstration** of how **Behavior Trees (BTs)** can be applied in Unity to create modular and scalable game AI.

A simple 2D platformer prototype is used as the teaching environment.  
The project includes:

- A complete **Behavior Tree system implemented from scratch**
- An **Enemy AI** demonstrating Patrol → Detect → Chase → Return behaviors
- **Tutorial documentation** explaining Behavior Trees step-by-step
- **Exercises** for learners (Stop action, Idle node, Failure debugging)
- A **Show-and-Tell educational video** following the *Explain → Show → Try* format

This repository is designed to teach how Behavior Trees work in modern game development.

---

## 📂 Repository Structure

Assets/
│── Scripts/
│ ├── BehaviorTree/
│ │ ├── Node.cs
│ │ ├── SelectorNode.cs
│ │ ├── SequenceNode.cs
│ │ ├── PlayerInRangeNode.cs
│ │ ├── PatrolNode.cs
│ │ ├── ChaseNode.cs
│ │ ├── ReturnNode.cs
│ │ ├── WaitNode.cs (optional)
│ │ └── EnemyBehaviorTree.cs
│ ├── PlayerMovement.cs
│ └── Enemy basic setup
│
│── Scenes/
│ └── SampleScene.unity
│
Documents/
│── Tutorial.pdf
│── Pedagogical_Report.pdf
│── BehaviorTreeDiagram.png
│── Slides.pdf


---

## 🧠 Behavior Tree Architecture

The AI behavior is structured as the following Behavior Tree:
Selector
│
├── Sequence: Chase Player
│ ├── PlayerInRange?
│ └── ChaseNode
│
├── Sequence: Return Home
│ ├── PlayerOutOfRange?
│ └── ReturnNode
│
└── PatrolNode


✔ Clean  
✔ Modular  
✔ Easily extendable for learning purposes  

---

## 📸 Behavior Tree Diagram  
*(Insert your diagram image here)*


---

## 🎮 Enemy Behaviors Demonstrated

| Behavior | Description |
|---------|-------------|
| **Patrol** | Enemy moves between two points (left/right). Runs when player is not detected. |
| **Detect Player** | PlayerInRangeNode checks distance vs detection range. |
| **Chase** | Enemy moves toward the player using ChaseNode. |
| **Return** | Enemy returns to start position when player escapes. |
| **Selector Logic** | Ensures highest-priority node always runs first. |

---

## 🚀 How to Run the Project

1. Clone the repo:

2. Open in **Unity 2022.3 LTS or newer**

3. Load *SampleScene.unity*

4. Press **Play**  
   - Enemy begins patrolling  
   - When player approaches → Chase  
   - When player leaves → Return  
   - Otherwise → continue patrolling  

---

## 📘 Exercises for Students (Included in Tutorial)

### **Exercise 1**  
**Add a Stop action when player is too close.**  
_Teaches: extending BT with custom leaf nodes._

### **Exercise 2**  
**Make the enemy idle for 1 second after patrolling.**  
_Teaches: WaitNode + sequencing._

### **Exercise 3**  
**Debug: When does the tree return Failure?**  
_Teaches: understanding BT evaluation states._

---

## 🎥 Show-and-Tell Video (Explain → Show → Try)

The presentation contains:

### **Segment 1 – Explain (2–3 mins)**  
- What are Behavior Trees?  
- Why they are better than FSM for scalable AI  
- Industry examples (Halo, Assassin’s Creed)

### **Segment 2 – Show (5–7 mins)**  
- Unity demo of Patrol → Detect → Chase → Return  
- Live code walkthrough  
- Logging BT states in Console for debugging

### **Segment 3 – Try (3–5 mins)**  
- Students attempt the exercises  
- Guided troubleshooting  
- Reflection on BT strengths  

---

## 📄 Files Included (for the Instructor)

- ✔ **Complete source code (BT system + AI examples)**
- ✔ **PDF tutorial with progressive explanation**
- ✔ **Pedagogical report** (teaching philosophy, learning objectives)
- ✔ **Exercises + solutions**
- ✔ **Slide deck for presentation**
- ✔ **Behavior Tree diagram**
- ✔ **Show-and-Tell video link** (if provided)

---

## 🧩 Learning Outcomes

After completing this module, students will:

- Understand the architecture of Behavior Trees  
- Implement custom AI nodes in Unity  
- Compare Behavior Trees vs FSMs  
- Debug AI logic using evaluation states  
- Build reusable and scalable AI systems  

---

## 👤 Developer / Instructor

**Kun Hu**  
Northeastern University  
Master of Software Engineering Systems  
Specialization: AI in Game Development

---

## ⭐ Acknowledgments

This project was developed for the  
**Teaching AI in Game Development – Take-Home Final**  

Designed to maximize clarity, pedagogy, and hands-on learning.

---



