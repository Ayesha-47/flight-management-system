# Flight Management System

A **C++ console-based Flight Management System** developed to apply fundamental data structures and algorithms to a practical problem. The project combines a Binary Search Tree, a Max-Heap, and a Directed Graph to manage flight records, prioritize departures, and explore airport connectivity.

## Project Overview

The Flight Management System is organized into three modules, each serving a distinct purpose:

- **Module 1 — Flight Records:** Manages flight information using a Binary Search Tree (BST).
- **Module 2 — Runway Management:** Prioritizes flights using a Max-Heap.
- **Module 3 — Airport Network:** Represents flight connections using a directed graph and applies BFS and DFS for route analysis.

The modules work together to demonstrate how different data structures can solve related problems within a single system.

## Modules and Features

### 1. Flight Records — Binary Search Tree

Manages the system's master flight records.

- Register and search for flights using unique Flight IDs.
- Insert and delete flight records.
- Display flight information.
- Update flight details and estimate arrival times.
- Search flights by route.
- Save and load flight records from a file.
- Reject duplicate Flight IDs.

### 2. Runway Management — Max-Heap

Manages the departure queue according to flight priority.

- Register flights and reject duplicate IDs.
- Prioritize emergency, delayed, and scheduled flights.
- Calculate priority scores using flight status and delay minutes.
- Declare emergency flights and report delays.
- Display the departure queue and departure board.
- Clear flights from the queue.
- Save and load heap data.
- Generate a departure board using a copy of the heap and heapsort.

### 3. Airport Network — Directed Graph

Models airports as vertices and individual flight connections as directed edges.

- Build the graph from the current heap data.
- Display airports and their outgoing flights.
- Identify reachable airports using Breadth-First Search (BFS).
- Find routes with the fewest flight legs.
- Explore all valid routes using Depth-First Search (DFS) and backtracking.
- Calculate total route fares using flight records stored in the BST.
- Identify the lowest-fare route among valid routes.
- Limit routes to four flight legs and prevent repeated airports within a route.

The graph is rebuilt from the heap, allowing route analysis to reflect the current departure queue.

## Data Structures and Algorithms

| Concept | Application |
|---|---|
| Binary Search Tree (BST) | Flight record management and searching |
| Max-Heap | Departure priority management |
| Heap Sort | Generating the departure board |
| Directed Graph | Representing airport connections |
| Adjacency Lists (array-based) | Storing outgoing flight connections |
| Breadth-First Search (BFS) | Reachability and fewest-leg routes |
| Depth-First Search (DFS) | Exploring all valid routes |
| Backtracking | Exploring alternative routes |
| File Handling | Persisting flight records and heap data |
| Arrays and Pointers | Implementing the underlying data structures |

## How the Modules Work Together - Integration and Sinkin

1. The **BST** stores complete flight records, including ticket prices and other flight details.
2. The **Max-Heap** maintains flights according to their departure priority.
3. The **Graph** uses flights in the heap to construct airport connections, storing Flight IDs on the edges.
4. During route analysis, BFS or DFS explores the graph, while the BST provides the corresponding flight details and fares.

This design demonstrates how multiple data structures can cooperate while maintaining distinct responsibilities.

## Used Knowledge and Concepts

- **Language:** C++
- **Core Concepts:** Data Structures, Algorithms, Object-Oriented Programming, Recursion, Pointers, and File Handling
- **Algorithms:** BFS, DFS, Backtracking, and Heap Sort

## Getting Started

### Prerequisites

- A C++ compiler, such as GCC or MinGW.
- A code editor or IDE, such as Visual Studio Code or Visual Studio.

### Installation and Execution

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd <repository-folder>
   ```

3. Compile the project source files together using your C++ compiler. For a project with a single `main.cpp` file:

   ```bash
   g++ main.cpp -o FlightManagementSystem
   ```

   If the project contains multiple `.cpp` files, include all required source files in the compilation command.

4. Run the executable:

   ```bash
   ./FlightManagementSystem
   ```

   On Windows, run:

   ```bash
   FlightManagementSystem.exe
   ```

*Note: Update the compilation command to match the actual source files and directory structure in the repository.*

## Data Persistence

The system uses file handling to preserve flight data between executions.

- `flights.txt` — stores the BST flight records.
- `priority_flights.txt` — stores the Max-Heap flight data.

The airport graph is reconstructed at startup from the loaded flight data rather than stored separately.

## Learning Objectives

This project provides practical experience with:

- Implementing data structures without relying entirely on built-in containers.
- Understanding how BSTs, heaps, and graphs serve different purposes.
- Applying traversal algorithms to real-world routing problems.
- Distinguishing minimum-hop routes from minimum-cost routes.
- Managing dynamically allocated data and file-based persistence.
- Integrating multiple modules into a cohesive C++ application.

## Project Context

Developed as a Data Structures project to strengthen the understanding of data organization, algorithm design, and the practical integration of fundamental computer science concepts.

---

**Built with C++ | Data Structures & Algorithms | Flight Management System**
