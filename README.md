# TrailHunt

**TrailHunt** is a C++ desktop application for hiking route planning and equipment management. It allows users to explore hiking trails, calculate routes between selected waypoints, and manage hiking equipment.

## Features

- **Route Planning** — select starting points, destinations, and intermediate waypoints to build hiking routes.
- **Interactive Map** — display OpenStreetMap tiles, graph vertices, edges, and calculated routes.
- **Pathfinding Algorithms** — calculate routes using Dijkstra's or A* algorithm.
- **Route Optimization** — choose between distance-based, time-based, and balanced route calculation modes.
- **Route Statistics** — calculate total distance, elevation gain, elevation loss, and estimated hiking time.
- **Equipment Management** — manage hiking equipment and store equipment data locally.
- **Data Persistence** — store application data using SQLite.

## Screenshots

<!-- Add a screenshot of the application here -->

![TrailHunt application](docs/screenshots/main.png)

## Technologies

- **C++17** — application logic and algorithms.
- **Qt Widgets** — desktop graphical user interface.
- **Qt Network** — asynchronous network requests for map tiles.
- **SQLite** — local database.
- **CMake** — project configuration and build system.
- **GoogleTest** — unit testing.

## Algorithms

### Graph Representation

The hiking network is represented as a weighted graph using an adjacency list.

- **Vertices** represent geographical locations with coordinates and elevation data.
- **Edges** represent connections between locations and store distance, elevation gain, elevation loss, and estimated travel time.
- **Haversine Formula** is used to calculate geographical distances between coordinates.

### Pathfinding

The application implements two pathfinding strategies:

- **Dijkstra's Algorithm** — finds the shortest path in a weighted graph with non-negative edge weights.
- **A* (A-Star) Algorithm** — uses a heuristic to guide the search toward the destination, potentially reducing the number of explored vertices.

Both algorithms support different route calculation modes:

- `Distance` — prioritize route distance.
- `Time` — prioritize estimated travel time.
- `Balanced` — use a combined edge-weight calculation.

The `Navigator` class uses the Strategy design pattern to switch between pathfinding algorithms without changing the route planning interface.

### Route Calculation

Users specify the order of intermediate waypoints. The application calculates paths between consecutive points and combines them into a complete route.

Route statistics include:
- Total distance.
- Total elevation gain and loss.
- Estimated travel time.

## Project Structure

```text
TrailHunt/
├── database/       # Database implementation
├── repositories/   # Data access layer
├── services/       # Application business logic
├── src/
│   ├── algorithm/  # Graph and pathfinding algorithms
│   ├── common/     # Shared data structures
│   ├── ui/         # UI resources
│   ├── main.cpp
│   ├── MainWindow.cpp
│   ├── MapWidget.cpp
│   ├── EquipmentPage.cpp
│   └── HikesPage.cpp
├── tests/          # GoogleTest unit tests
├── CMakeLists.txt
├── requirements.md
└── trailhunt.db
```

## Getting Started

### Prerequisites

- C++17 compatible compiler.
- CMake 3.16 or newer.
- Qt 5 or Qt 6 (Widgets and Network modules).
- SQLite3 development library.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/volodymyr-tyrskyi/TrailHunt.git
cd TrailHunt
```

### 2. Configure the Project

```bash
cmake -S . -B build
```

CMake automatically configures the project, detects the required dependencies, and downloads GoogleTest using FetchContent.

### 3. Build the Application and Tests

```bash
cmake --build build
```

### 4. Run the Application

On Linux:

```bash
./build/APP
```

### 5. Run Tests

```bash
ctest --test-dir build --output-on-failure
```

## Testing

The project uses GoogleTest for unit testing.

The test suite covers:
- Graph operations and pathfinding.
- Equipment management.
- Database and repository operations.
- Route calculation.

## Project Status

**Completed.**
