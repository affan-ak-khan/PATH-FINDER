# PATH-FINDER 🗺️

> An interactive, visually rich **Pathfinding Algorithm Visualizer** built with **React**, **TypeScript**, and **Tailwind CSS**. Watch classic graph-traversal and maze-generation algorithms come to life on an animated grid — in real time.

---

## 🚀 Live Demo

[▶ Open App](https://pathfinding-visualizer-nu.vercel.app/)

![app-demo](./src/assets/pathfinding-visualizer.gif)

---

## 📌 Project Description

**PATH-FINDER** is a browser-based tool that lets you visualise how popular pathfinding algorithms explore a grid and find the shortest (or any) path between a **Start** tile and an **End** tile.

You can also generate complex mazes procedurally and watch the algorithm solve them step by step.

### Why this project?
Understanding pathfinding algorithms is fundamental in computer science — from GPS navigation to game AI. This visualizer makes the abstract concrete: every node visit, every wall, every backtrack is animated so you can build real intuition.

---

## ✨ Features

| Feature | Details |
|---|---|
| 🔍 **4 Pathfinding Algorithms** | Dijkstra, A\*, BFS, DFS |
| 🌀 **2 Maze Generators** | Binary Tree, Recursive Division |
| 🎛️ **3 Speed Controls** | Slow, Medium, Fast |
| 🖱️ **Interactive Grid** | Click & drag to draw/erase walls |
| 🟢 **Draggable Start/End tiles** | Reposition start and end freely |
| 📱 **Responsive Design** | Works on desktop and mobile |
| 🌑 **Dark Theme** | Easy on the eyes |

---

## 🧠 Algorithms Explained

### Pathfinding

| Algorithm | Guarantees Shortest Path | Weighted | Notes |
|---|---|---|---|
| **Dijkstra** | ✅ Yes | ✅ Yes | Explores all directions uniformly; gold standard for weighted graphs |
| **A\*** | ✅ Yes | ✅ Yes | Uses a heuristic (Manhattan distance) to guide search — faster than Dijkstra in practice |
| **BFS** (Breadth-First Search) | ✅ Yes | ❌ No | Explores layer by layer; shortest path in unweighted graphs |
| **DFS** (Depth-First Search) | ❌ No | ❌ No | Explores deep before wide; does NOT guarantee shortest path |

### Maze Generation

| Algorithm | Description |
|---|---|
| **Binary Tree** | Randomly biases each cell to carve either north or east — fast and simple |
| **Recursive Division** | Recursively divides the grid with walls and adds passages — creates corridor-heavy mazes |

---

## 🛠️ Tech Stack

- **React 18** — UI framework
- **TypeScript** — Type-safe codebase
- **Tailwind CSS 3** — Utility-first styling
- **Vite 5** — Lightning-fast dev server & bundler
- **React Icons** — Icon library

---

## 📁 Project Structure

```
src/
├── components/          # UI components (Grid, Nav, Tile, etc.)
├── context/             # React Context providers (Pathfinding, Speed, Tile)
├── hooks/               # Custom hooks (usePathfinding, useSpeed, useTile)
├── lib/
│   └── algorithms/
│       ├── pathfinding/ # aStar.ts · bfs.ts · dfs.ts · dijkstra.ts
│       └── maze/        # binaryTree.ts · recursiveDivision.ts · etc.
└── utils/               # Helpers, constants, types, animation utilities
```

---

## ⚙️ Installation & Local Setup

### Prerequisites

- [Node.js](https://nodejs.org/) **v18 or higher**
- [npm](https://www.npmjs.com/) **v9 or higher** (comes with Node)
- [Git](https://git-scm.com/)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/affan-ak-khan/PATH-FINDER.git

# 2. Navigate into the project folder
cd PATH-FINDER

# 3. Install all dependencies
npm install

# 4. Start the development server
npm run dev
```

The app will be available at **http://localhost:5173**

### Other commands

```bash
# Type-check + build for production
npm run build

# Preview the production build locally
npm run preview

# Lint the codebase
npm run lint
```

---

## 🎮 How to Use

1. **Select an Algorithm** from the top-left dropdown.
2. *(Optional)* **Select a Maze** to auto-generate walls.
3. *(Optional)* **Select Speed** — Slow / Medium / Fast.
4. **Draw walls** by clicking or dragging on any empty grid tile.
5. **Move the Start (🟢) or End (🔴) tile** by clicking them first, then clicking the destination.
6. Press **▶ Run** to start the visualisation.
7. Press **Reset** to clear the board and start fresh.

---

## 🖥️ Grid Details

- Grid size: **39 rows × 49 columns** (1,911 tiles)
- Tile states: `start` · `end` · `wall` · `traversed` · `path` · `unvisited`

---

## 🤝 Contributing

Pull requests are welcome! For major changes please open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See [LICENSE](./LICENSE) for more information.

---

## 👨‍💻 Author

**Affan AK Khan**  
GitHub: [@affan-ak-khan](https://github.com/affan-ak-khan)

---

> Made with ❤️ using React + TypeScript + Tailwind CSS
