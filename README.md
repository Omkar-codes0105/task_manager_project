# 📝 Task Manager

A simple command-line Task Manager built with Python that lets you add, view, complete, and delete tasks — all persisted locally in a text file.

## Features

- ➕ **Add Tasks** — Create new tasks with a custom title
- 📋 **View Tasks** — List all tasks with their ID and status (`incomplete` / `complete`)
- ✅ **Mark as Complete** — Update any task's status to complete by its ID
- 🗑️ **Delete Tasks** — Remove a task permanently by its ID
- 💾 **Persistent Storage** — Tasks are saved to `tasks.txt` and reloaded on every run

## Project Structure

```
task_manager/
├── task_manager.py   # Main application file
├── tasks.txt         # Auto-generated file to store tasks (created on first run)
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.x installed on your system

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/task_manager.git
   cd task_manager
   ```

2. Run the application:
   ```bash
   python task_manager.py
   ```

## Usage

Once the program starts, you'll see the following menu:

```
Task Manager Menu:
1. Add Task
2. View Tasks
3. Mark Task as Complete
4. Delete Task
5. Exit
```

Enter the number corresponding to the action you want to perform and follow the prompts.

### Example

```
Task Manager Menu:
1. Add Task
Enter task title: Buy groceries
Task 'Buy groceries' added.

[1] Buy groceries - incomplete

Enter task ID to mark as complete: 1
Task 'Buy groceries' marked as complete.

[1] Buy groceries - complete
```

## How Data is Stored

Tasks are saved in `tasks.txt` in a pipe-delimited format:

```
1 | Buy groceries | complete
2 | Read a book | incomplete
```

This file is automatically created and updated when you exit the program (option 5).

## License

This project is open source and available under the [MIT License](LICENSE).
