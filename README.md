
# 📝 To-Do List Console App

A simple **console-based To-Do list manager** using Python. This app allows users to add, view, and remove tasks with persistent storage using a text file.


## 🚀 **1. Features**

**1. Add Tasks**  
Allows users to enter a new task which is saved into a text file permanently.

**2. View Tasks**  
Displays all stored tasks in a numbered list format for easy readability.

**3. Remove Tasks**  
Enables deletion of a specific task by selecting its number from the list.

**4. Persistent Storage**  
Tasks are stored in a `tasks.txt` file, ensuring data is saved between sessions.

**5. Clean CLI Interface**  
Simple and interactive menu-driven command-line interface for user interaction.

---

## 🛠️ **2. Tech Stack**

Language: Python 3.x  
IDE/Tool: VS Code / Any terminal

---

 📁 **3. Files**

`todo.py` → Main application logic.  
`tasks.txt` → Task storage file (auto-created).  
`README.md` → Project documentation.


 📌 **4. Key Concepts Used**

File Handling: Using `open()` and `with` for reading/writing text files.  
Lists: Store and manage multiple tasks in memory.  
String Methods: `.strip()` to clean inputs and file lines.  
Error Handling: Uses try-except to handle invalid user input.  
Control Flow: Loop and conditions for menu navigation.

---

🧪 **5. Sample Output**

```

📌 To-Do List Menu

1. View Tasks
2. Add Task
3. Remove Task
4. Exit
   Choose an option (1-4): 2
   Enter the task: Finish coding assignment
   ✅ Task added!

````

---

## ▶️ **6. How to Run**

```bash
python todo.py
````

---


