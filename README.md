# SmartStudy Assistant (SSA) — UML Structural Visualizer 📚

Plan smart, study right. An interactive academic companion and web-based UML structural & runtime modeling visualizer built for the **ICT 3107 (Software Design & UML)** coursework to represent the Java OOP architecture of **SmartStudy Assistant**.

## 🚀 Live Interactive Demo
🔗 **[Open SmartStudy Assistant UML Visualizer](https://it24064-maker.github.io/CT-Software-Design-and-UML/)**

---

## ✨ Key Modules & Features

### 1. Interactive UML & Runtime Visualizer
- **UML Class Diagram:** Visualizes all 6 Java classes (`SmartStudyAssistant`, `StudyDashboard`, `User`, `Task`, `StudyMaterial`, `Quiz`), visibility modifiers (`+`/`-`), attributes, methods, and aggregation (`◇──`) / dependency (`..>`) relationships.
- **Interactive Class & Java Lab:** Supports live editing of class attributes/methods and generates corresponding Java class previews in real time.
- **UML Deployment Diagram:** Models `javac` bytecode compilation (`.class` artifacts) and execution inside the JVM 8+ runtime environment.
- **UML Object Diagram & Heap Simulator:** Traces runtime object instances (`student`, `dashboard`, `task1`, `doc1`) during `main()` execution.

### 2. Core Java OOP Domain Features
- **Student Profile & Dashboard:** Personalized `User` profile (`userId`, `name`) linked to a central `StudyDashboard` via `dashboard.showSummary()`.
- **Task & Deadline Manager:** Tracks assignments and lab milestones using unique `taskId`, `dueDate`, and completion status (`isCompleted`).
- **Study Material Organizer:** Categorizes course resources with `materialId`, `title`, and `fileType` (e.g., PDF, DOCX).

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

## 🖼️ Architecture Overview

<img width="1288" height="560" alt="SmartStudy Assistant Architecture" src="https://github.com/user-attachments/assets/ccd50fa8-6811-4d98-82dc-a1f74ecf489c" />

---

## 📁 Repository Structure

```text
CT-Software-Design-and-UML/
├── index.html      # Interactive UML Class, Deployment & Object Visualizer
└── README.md       # Project documentation & runtime architecture overview
