# Intelligent Vacuum-Cleaning Robot

## Project Overview

The **Intelligent Vacuum-Cleaning Robot** is an Artificial Intelligence-based project that simulates an autonomous vacuum-cleaning robot operating in a grid-based environment.

The robot navigates through a grid, identifies and cleans designated dirt locations, avoids obstacles, follows a scheduled cleaning sequence, and returns to its charging station after completing all cleaning tasks.

This project combines **Graph Search Algorithms** and **Constraint Satisfaction Problems (CSP)** to demonstrate how Artificial Intelligence techniques can be integrated to solve real-world navigation and scheduling problems.

## Key Features

- Grid-based environment with configurable rows and columns.
- Autonomous robot navigation using four possible movements: UP, DOWN, LEFT, and RIGHT.
- Obstacle detection and avoidance.
- Identification and cleaning of multiple dirt locations.
- Shortest-path navigation between locations.
- Cleaning task scheduling using Constraint Satisfaction Problems.
- Integration of CSP scheduling with graph search.
- Automatic return to the charging station.
- Performance comparison between BFS and A* algorithms.
- Environment and schedule loaded dynamically from external text files.
- Success and failure scenario testing.

## AI Techniques and Algorithms

### 1. Graph Search Algorithms

Graph search algorithms are used to find valid paths between the robot's current position and its target destination.

**Breadth-First Search (BFS)**

- An uninformed search algorithm.
- Explores states level by level using a FIFO queue.
- Finds an optimal path when all movement costs are equal.
- Used as a baseline for comparing search performance.

**A* Search Algorithm**

- An informed search algorithm.
- Uses actual path cost and estimated remaining cost to guide the search.
- Uses Manhattan Distance as its heuristic because the robot moves in four directions.
- Prioritizes states with the lowest estimated total path cost.

The A* evaluation function is:

`f(n) = g(n) + h(n)`

Where:
- `g(n)` represents the actual cost from the starting position to the current position.
- `h(n)` represents the estimated cost from the current position to the goal.
- `f(n)` represents the estimated total path cost.

### 2. Constraint Satisfaction Problem (CSP)

CSP is used to schedule the robot's cleaning tasks into available time slots while satisfying predefined constraints.

The CSP implementation includes:

- **Variables:** Cleaning tasks that need to be scheduled.
- **Domains:** Available time slots for each task.
- **Constraints:** Rules that determine which task assignments are valid.
- **MRV (Minimum Remaining Values):** Selects the variable with the fewest remaining valid values.
- **Degree Heuristic:** Helps select variables that constrain the largest number of other variables.
- **LCV (Least Constraining Value):** Helps select values that leave the most options for other variables.
- **Forward Checking:** Removes inconsistent values from neighboring domains.
- **Backtracking:** Searches for a valid schedule and reverses assignments when constraints are violated.

The scheduling system supports precedence constraints and latest-slot restrictions.

### 3. CSP and Graph Search Integration

The project integrates scheduling and navigation to create a complete autonomous cleaning process.

The execution process is:

1. Load the environment and cleaning schedule.
2. Solve the CSP to generate a valid cleaning schedule.
3. Retrieve the scheduled cleaning tasks.
4. Use graph search to calculate paths between the robot's current position and the next scheduled dirt location.
5. Navigate to each dirt location while avoiding obstacles.
6. Clean the dirt locations in the scheduled order.
7. Return the robot to the charging station.
8. Calculate the overall navigation cost and report the execution result.

## Project Structure

The project consists of the following main components:

- **Graph Search:** Implements BFS and A* algorithms for robot navigation.
- **CSP Scheduling:** Assigns cleaning tasks to time slots while satisfying scheduling constraints.
- **Integration:** Connects the CSP schedule with graph search to execute the complete cleaning mission.
- **Environment Input:** Defines the grid dimensions, obstacles, dirt locations, and charging station.
- **Schedule Input:** Defines cleaning tasks, available time slots, and scheduling constraints.
- **Testing:** Evaluates normal execution, sample scenarios, and failure cases.

## Input Files

The project uses external text files to configure the environment and cleaning schedule.

### Environment.txt

Contains:
- Grid dimensions (number of rows and columns).
- Number and coordinates of obstacles.
- Number and coordinates of dirt locations.
- Coordinates of the charging station.

### Schedule.txt

Contains:
- Cleaning task definitions.
- Available time slots.
- Precedence constraints.
- Latest-slot restrictions.

The environment and schedule are loaded dynamically, allowing different scenarios to be tested without modifying the source code.

## Testing

The project includes multiple test scenarios to verify the correctness and reliability of the implementation.

Testing covers:

- Starting position equal to the goal position.
- Unreachable or blocked destinations.
- Successful execution using the custom environment and schedule.
- Successful execution using sample input files.
- Inconsistent scheduling constraints.
- Navigation failure when a required dirt location cannot be reached.

These scenarios help evaluate both successful and unsuccessful execution conditions.

## Performance Evaluation

BFS and A* are evaluated using the same environment and cleaning schedule.

The comparison considers:

- Total navigation path cost.
- Number of expanded nodes.
- Path validity.
- Overall search efficiency.

BFS provides an uninformed search baseline, while A* uses Manhattan Distance to guide its exploration toward the goal.

Both algorithms can find optimal paths in this project's four-direction, unit-cost grid environment, assuming a correct implementation.

## Requirements

- Python 3.x
- Jupyter Notebook
- Python standard libraries used by the implementation, including:
  - `collections`
  - `heapq`
  - `itertools`
  - `re`

No additional third-party packages are required if the notebook uses only these standard libraries.

## How to Run

1. Clone or download this repository:

   ```bash
   git clone <YOUR_REPOSITORY_URL>
   ```

2. Open the project folder.

3. Make sure the notebook and required input text files are available in the appropriate locations.

4. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `CS24132.ipynb` (or the notebook filename included in this repository).

6. Execute the notebook cells in order.

7. Review the generated cleaning schedule, robot navigation paths, execution results, and BFS versus A* performance comparison.

## Expected Outcome

After successful execution, the system should:

- Generate a valid cleaning schedule using CSP.
- Find valid paths to scheduled dirt locations using graph search.
- Avoid obstacles during navigation.
- Clean all reachable scheduled dirt locations.
- Return to the charging station.
- Display the overall navigation cost and execution status.
- Compare BFS and A* search performance.

## Conclusion

The Intelligent Vacuum-Cleaning Robot demonstrates the practical application of Artificial Intelligence in autonomous navigation and task scheduling.

By combining uninformed search, informed search, and Constraint Satisfaction Problems, the project provides an integrated solution for planning and executing cleaning tasks in a dynamic grid-based environment.

It also demonstrates how different AI techniques can work together to improve decision-making, navigation efficiency, and automated task execution.

---

**Project Type:** Artificial Intelligence  
**Technologies:** Python, Jupyter Notebook  
**Algorithms:** BFS, A*, CSP  
**Domain:** Autonomous Robotics and Intelligent Path Planning