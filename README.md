# UW Campus Shortest Path Route Planner

A backend routing engine and native web interface engineered from scratch to calculate the shortest walking paths between any two landmarks on the University of Wisconsin-Madison campus. This application represents a comprehensive systems integration project developed during my Computer Science curriculum at UW-Madison learning about Data Structures and Algorithms.

---

### Academic Integrity Compliance Note
**Notice:** In compliance with the University of Wisconsin-Madison's academic integrity policies, the source code for this project is hosted in a private repository to prevent plagiarism. Full access to the codebase can be granted to hiring managers, recruiters, etc. upon request. Please contact me directly at **crunnheim@wisc.edu** to view the implementation.

---

## Technical Architecture

### Overview
Instead of utilizing external web frameworks, this system was engineered from scratch using native Java packages and fundamental computer science principles. The system separates the frontend visualization layer from backend data structures, then integrating these software modules into a unified final result.

### Core Backend & Algorithms
The heavy lifting of the application focuses on creating a **HashMap** of campus locations, utilizing them to create a graph that is then iterated over to find the shortest path using Dijkstra's Shortest Path Algorithm.
* **Spatial Graph Structure:** Campus landmarks (nodes) and adjacent locations (edges) are represented in Java using an adjacency list graph model.
* **Constant-Time Destination Lookup:** Leverages Java Hashtable Maps to map human-readable locations (ex. "Bascom Hall") to graph nodes in constant `$O(1)$` time.
* **Optimized Shortest Path Routing:** Implements **Dijkstra's Algorithm** to calculate a singular shortest path across campus locations given a start and end location, returning a list of nodes on the path and the total cost. The traversal is optimized using a **Priority Queue (Min-Heap)** as an additional data structure, allowing the engine to extract the next closest unvisited intersection node in `$O(\log n)$` time.

### Frontend & Environment
During development, testing, and evaluation, the application utilized a client-to-server web architecture hosted temporarily within the University of Wisconsin-Madison infrastructure.
* **UI Visualization:** Built using JavaFX to search and select a starting location, and then print an ordered list of locations (nodes) to move to while reaching the destination.
* **Dynamic Remote Hosting:** When ran, the compiled Java backend launched its web server within the private UW Computer Sciences Lab network. 
* **Network Communication:** The backend server captured the incoming HTTP requests from the web browser session, executed the underlying graph-routing loop, and passed the shortest-path string sequence and cost back to the browser window for display.
