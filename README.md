# Dijkstra's Algorithm Visualizer

An interactive web-based visualization of **Dijkstra's Shortest Path Algorithm**.

This project was developed as part of my learning and exploration of Data Structures and Algorithms (DAA). It allows users to create graphs, select a source and destination, and visualize how Dijkstra's algorithm explores nodes to find the shortest path.

## Live Demo

[Try the Interactive Visualizer](https://g-reenmamba.github.io/daaminiproject/)

## Preview

![Dijkstra's Algorithm Visualizer](djikstra.png)

## Features

- **Add Nodes:** Create nodes on the graph canvas.
- **Add Edges:** Connect nodes to build a graph.
- **Set Start Node:** Choose the starting point for the algorithm.
- **Set End Node:** Select the destination node.
- **Run Dijkstra:** Execute the shortest-path algorithm and visualize its progress.
- **Adjust Speed:** Control the visualization speed.
- **Clear All:** Reset the graph and start a new experiment.

## Visualization

The visualizer uses different colors to represent the state of each node during execution:

- **Unvisited:** Nodes that have not yet been explored.
- **Start Node:** The selected source node.
- **End Node:** The destination node.
- **Current:** The node currently being processed.
- **Visited:** Nodes that have already been explored.

## Example Result

For the sample graph shown in the preview:

- **Start Node:** A
- **End Node:** F
- **Shortest Path:** A → C → F
- **Total Distance:** 13

## About the Algorithm

Dijkstra's algorithm is a greedy graph algorithm used to find the shortest paths from a single source node to other nodes in a weighted graph with non-negative edge weights.

It works by repeatedly selecting the unvisited node with the smallest known distance and updating the distances of its neighbouring nodes whenever a shorter route is found.

### Complexity

For a standard implementation using a priority queue:

- **Time Complexity:** `O((V + E) log V)`
- **Space Complexity:** `O(V + E)`

Where:
- `V` = Number of vertices (nodes)
- `E` = Number of edges

*Actual complexity depends on the implementation and data structures used.*

## How to Use

1. Open the live visualizer.
2. Click **Add Node** and click on the canvas to create nodes.
3. Use **Add Edge** to connect the nodes.
4. Select the start and end nodes.
5. Click **Run Dijkstra** to begin the visualization.
6. Adjust the speed to observe the algorithm's execution.
7. Use **Clear All** to reset the graph.

## Technologies

The project is deployed as a static website using GitHub Pages.

## Learning Outcomes

Through this project, I explored:

- Graph representation and traversal.
- Greedy algorithms.
- Shortest-path problem solving.
- Visual representation of algorithm execution.
- Interactive web development.

---

*Built as a learning project while exploring Data Structures and Algorithms.*
