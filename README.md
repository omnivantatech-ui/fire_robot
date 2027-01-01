# fire_robot
An intelligent fire-fighting robot simulator using Machine Learning and A* pathfinding to predict fire severity, prioritize emergencies, and optimize autonomous firefighting routes.
# Smart Fire-Fighting Robot Simulator

An intelligent fire-fighting robot simulation that combines **Machine Learning (ML)** and **A* pathfinding algorithms** to improve emergency response and fire management.

The simulator uses a predictive severity model based on simulated fuel, heat, and smoke readings to identify high-priority fires. It dynamically calculates and replans routes to help the robot reach critical fire locations efficiently.

## Key Features

- **Machine Learning:** Predicts fire severity using Linear Regression.
- **A* Pathfinding:** Calculates optimal routes around obstacles.
- **Intelligent Fire Prioritization:** Selects fires based on predicted severity and travel distance.
- **Dynamic Route Planning:** Recalculates routes at every simulation step.
- **Interactive Simulation:** Add fires and obstacles during runtime.
- **Performance Comparison:** Compares ML-based prioritization against nearest-fire-first navigation across 100 scenarios.
- **Visualization:** Displays robot movement, fire locations, routes, and simulation performance.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Linear Regression
- A* Search Algorithm

## Project Objective

To explore how artificial intelligence, predictive modeling, and intelligent pathfinding can improve autonomous firefighting decision-making and emergency response efficiency.

**Note:** This is a simulation prototype using synthetic training data and simulated sensor readings. It is not a real-world firefighting control system.
