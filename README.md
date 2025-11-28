# Smart Task Manager (Java)

## Overview
A simple offline Java-based task manager demonstrating OOP, file persistence, and basic analytics.
This project fits the VIT 'Build Your Own Project' guidelines: modular design, multiple functional modules, documentation, and a Git-ready structure.

## Features
- Add, edit, delete tasks
- Mark tasks completed
- Save & load tasks to local file (serialization)
- Simple CLI interface
- Analytics: completed count and priority distribution

## Technologies
- Java (no external libraries, uses Java Serializable)
- File I/O for persistence

## Project Structure
```
src/
 ├── model/ (Task, User)
 ├── service/ (TaskManager, AnalyticsEngine)
 ├── data/ (FileManager)
 └── Main.java
docs/
tests/
```

## How to compile & run
1. Open terminal in project `src` directory.
2. Compile: `javac model/*.java service/*.java data/*.java Main.java`
3. Run: `java Main`

## Notes
- The FileManager saves to `tasks.dat` in the working directory.
- For more features, you can add JSON persistence (Gson) or a GUI (JavaFX/Swing).
