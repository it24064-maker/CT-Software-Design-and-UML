# SmartStudy Assistant (SSA) 📚

Plan smart, study right. An interactive academic companion designed to help students organize tasks, manage study materials, and visualize Java OOP runtime behavior.

SmartStudy Assistant is an object-oriented study management tool built with **Java** (paired with an interactive web-based UML & JVM memory visualizer). Developed as part of the **ICT 3107 Capstone Project**.

---

## ✨ Features

### 1. Student Profile & Dashboard
Create a personalized student profile (`User`) linked directly to a central `StudyDashboard` to track academic progress in one place:
- Student identification (`userId`, `name`)
- Centralized summary view via `dashboard.showSummary()`

### 2. Task & Deadline Manager
Keep track of assignments, lab reports, and project milestones:
- Add tasks with unique `taskId` and `dueDate`
- Track completion status (`isCompleted`: pending or done)

### 3. Study Material Organizer
Store and categorize essential course resources:
- Manage notes and references with `materialId`, `title`, and `fileType` (e.g., PDF, DOCX)
- Quick access to lecture materials like *Java OOP Lecture Notes*

### 4. Interactive UML & Runtime Visualizer
Explore the underlying software architecture and live memory state:
- **Class Diagram:** Blueprint of `User`, `StudyDashboard`, `Task`, and `StudyMaterial`
- **Deployment Diagram:** System node and environment mapping
- **Object Diagram:** Exact JVM heap snapshot during `SmartStudyAssistant.main()` execution

---

## 🧭 How the App Works

1. **Initialization:** `SmartStudyAssistant.main()` instantiates a `User` object (e.g., `student` with ID `101`).
2. **Dashboard Linking:** A `StudyDashboard` instance is created and bound to the active `student`.
3. **Resource & Task Creation:** `Task` (`task1`) and `StudyMaterial` (`doc1`) objects are instantiated in heap memory.
4. **Summary Execution:** Calling `dashboard.showSummary()` aggregates active instances and displays the student's current study overview.

---

## 🧮 Core Objects & Runtime Snapshot

| Object Instance | Class | Key Attributes (Example Snapshot) |
| :--- | :--- | :--- |
| `student` | `User` | `userId = 101`, `name = "Samiul"` |
| `dashboard` | `StudyDashboard` | Linked to `student` instance |
| `task1` | `Task` | `taskId = 1`, `dueDate = "2026-10-27"`, `isCompleted = false` |
| `doc1` | `StudyMaterial` | `materialId = 201`, `title = "Java OOP Lecture Notes"`, `fileType = "PDF"` |

---



<img width="1288" height="560" alt="AdobeExpressPhotos_75c2518a5f314aeabb56685c99f10d18_CopyEdited" src="https://github.com/user-attachments/assets/ccd50fa8-6811-4d98-82dc-a1f74ecf489c" />


## 📁 Project Structure

```text
SmartStudy-Assistant/
├── src/
│   ├── SmartStudyAssistant.java   # Main entry point & execution flow
│   ├── User.java                  # Student model class
│   ├── StudyDashboard.java        # Central controller & summary generator
│   ├── Task.java                  # Assignment & deadline tracking class
│   └── StudyMaterial.java         # Course resource & file metadata class
├── visualizer/
│   ├── index.html                 # UML & Heap Visualizer layout
│   ├── style.css                  # Styling and responsive UI
│   └── script.js                  # Interactive diagram & heap simulation logic
└── README.md# CT-Software-Design-and-UML

```

# SmartStudy Assistant (SSA) — UML Structural Visualizer 🎓

An interactive web-based UML structural & runtime modeling visualizer built for the **ICT 3107 (Software Design & UML)** coursework to represent the Java OOP architecture of **SmartStudy Assistant**.

## 🚀 Live Interactive Demo
🔗 **[Open SmartStudy Assistant UML Visualizer](https://it24064-maker.github.io/CT-Software-Design-and-UML/)**

## ✨ Key Modules & Features
- **1. UML Class Diagram:** Visualizes all 6 Java classes (`SmartStudyAssistant`, `StudyDashboard`, `User`, `Task`, `StudyMaterial`, `Quiz`), visibility modifiers (`+`/`-`), attributes, methods, and aggregation (`◇──`) / dependency (`..>`) relationships.
- **2. Interactive Class & Java Lab:** Supports live editing of class attributes/methods and generates corresponding Java class previews in real time.
- **3. UML Deployment Diagram:** Models `javac` bytecode compilation (`.class` artifacts) and execution inside the JVM 8+ runtime environment.
- **4. UML Object Diagram & Heap Simulator:** Traces runtime object instances (`student`, `dashboard`, `task1`, `doc1`) during `main()` execution.

## 🛠️ Tech Stack
- **Architecture Modeling:** Java (JDK 8+) OOP
- **Frontend & Visualization:** HTML5, CSS3, Vanilla JavaScript, Inline SVG
