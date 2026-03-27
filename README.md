# Ai-algorithm-

# 🧩 Sliding Puzzle Game with AI Replay

A sleek, modern, web-based Sliding Puzzle game built with HTML, CSS, and Vanilla JavaScript. It features multiple grid sizes (3x3 to 6x6), smooth animations, a move counter, and an "AI Replay" feature that visually solves the puzzle for you!

## ✨ Features
* **Multiple Difficulties:** Play on 3x3, 4x4, 5x5, or 6x6 grids.
* **Modern UI/UX:** Responsive design, beautiful gradients, and smooth tile-sliding animations.
* **Move Tracking:** Keeps track of your moves in real-time.
* **Watch AI Solve:** An automated replay feature that shows how to solve the current board step-by-step.

## 🛠️ The Challenge: Help Improve the "AI" Algorithm!
Currently, the "AI" feature in this game is more of a **"Reverse-Shuffle Memorizer"** rather than a true pathfinding AI. Here is how it currently works:

1. **Generation:** The game starts with a solved board and performs a random walk (randomly sliding tiles) for a set number of steps.
2. **Loop Cutting:** It tracks the board states during the shuffle. If a state repeats, it cuts out the loop to make the shuffle somewhat cleaner.
3. **The "Solve":** The AI simply memorizes this exact shuffle path and reverses the moves to get back to the solved state.

**🚨 The Problem:** This means the AI is not actually *thinking* or calculating the optimal path from any given random state. If a player moves the tiles around and gets stuck, the current AI cannot calculate a new solution from that completely random state. It only knows how to undo the initial shuffle.

## 🤝 Call for Contributors!
I am looking for help to replace this reverse-shuffle method with a **True Solving Algorithm**! 

If you have experience with pathfinding algorithms, I would love your pull requests. Specifically, we need:
* Implementation of the **A* Search Algorithm** or **IDA* (Iterative Deepening A*)**.
* Use of **Manhattan Distance** or **Linear Conflict** heuristics to find the shortest possible path to the solution.
* A Web Worker implementation (if necessary) so the UI doesn't freeze while the AI calculates the solution for larger grids like 5x5 and 6x6.

### How to Contribute:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature/true-ai-solver`).
3. Replace the `generateSolvableBoardAndAI()` logic with a real solving algorithm.
4. Commit your changes and open a Pull Request!

Let's build the smartest Sliding Puzzle on GitHub together! 🚀
